# Phase 06 — Wiring + Resilience: main.py, notify.py, Graceful Shutdown, End-to-End Flow

## Context links
- Parent plan: [plan.md](plan.md)
- Depends on: [phase-02-auth-bootstrap-scripts.md](phase-02-auth-bootstrap-scripts.md) (session must already exist), [phase-03-listener-source-capture-dedupe.md](phase-03-listener-source-capture-dedupe.md), [phase-04-translator-gemini-entity-codec.md](phase-04-translator-gemini-entity-codec.md), [phase-05-publisher-reconstruct-send.md](phase-05-publisher-reconstruct-send.md), [phase-01-scaffold-config-session-state.md](phase-01-scaffold-config-session-state.md)
- Used by: [phase-07-deployment-pm2-readme-runbook.md](phase-07-deployment-pm2-readme-runbook.md) (pm2 runs `python -m bot_trans.main`)
- Research: [reports/researcher-01-telethon-userbot.md](reports/researcher-01-telethon-userbot.md) (§5/§6/§7)

## Overview
- Date: 2026-05-11
- Description: The entrypoint that ties everything together — on startup: configure logging, decrypt+load the session (if missing/invalid → log clear "run scripts/login.py" instructions and exit non-zero so pm2 shows it down), build & connect the `TelegramClient`, resolve the source channel, and register the listener with an `on_post` callback that runs `translator.translate_all(post)` then `publisher.publish_all(client, translations, post.media)`, advancing dedup state appropriately. Add `notify.py` to DM `ADMIN_NOTIFY_TARGET` (default `me` = Saved Messages) on unhandled per-post errors and on session loss. Catch & log per-post errors so one bad post never kills the process. Graceful shutdown on SIGINT/SIGTERM (disconnect cleanly, flush state).
- Priority: P1
- Implementation status: pending
- Review status: not started

## Key insights
- One asyncio loop; `client.run_until_disconnected()` (or `loop.run_forever()` with the client started). Per spec there is exactly one Telethon client (the userbot) — no second bot-mode client.
- Process-as-health: if the session is missing/invalid, **exit non-zero** rather than retrying — pm2 will display the app as errored, and the operator knows to run the login script. (spec §7)
- Per-post resilience: wrap the whole translate→publish pipeline for one post in `try/except Exception` → log full traceback + `notify.send_admin_dm(client, summary)` + continue listening. Never let it propagate to the event loop.
- State advancement policy (resolving the phase-05 cross-phase note): advance `state.set_last_msg_id` / `mark_group` **only if** `publish_all` succeeded for at least a threshold of channels (e.g. all 9, or ≥ `MIN_SUCCESS=7` — pick all-9 for KISS, configurable constant). If below threshold: do NOT advance state (so a restart re-attempts), log a warning, DM admin. (Accept the small risk of double-posting to the channels that did succeed — documented.)
- `ADMIN_NOTIFY_TARGET`: `'me'` → Telethon resolves to Saved Messages; otherwise a username/id of a user the account can DM.
- Graceful shutdown: register signal handlers (`loop.add_signal_handler`) → set a stop event → `await client.disconnect()`; ensure no send is mid-flight is impossible to guarantee, but FloodWait/retry loops should check the stop event between iterations.

## Requirements
**Functional**
- `bot_trans/notify.py`:
  - `async def send_admin_dm(client, text: str) -> None` — resolve `config.settings.ADMIN_NOTIFY_TARGET` (`'me'` → `'me'`), `client.send_message(target, text)`; swallow + log any error (notification must never crash the bot).
  - Helper `format_error_report(post, exc, partial_result=None) -> str` — concise message: source msg id, grouped id, exception class+message, first ~5 traceback lines, and (if publish ran) the `{locale: ok}` map.
- `bot_trans/main.py`:
  - `async def main()`:
    1. `config` import (raises `ConfigError` → print + `sys.exit(2)`).
    2. `log.configure(config.settings.LOG_LEVEL)`.
    3. `session = session_store.load_session()`; if `None` → log "No session — run `python scripts/login.py`" + `sys.exit(3)`. If `SessionDecryptError` → log "Session decrypt failed — check SESSION_ENCRYPTION_KEY or re-run login" + `sys.exit(4)`.
    4. `client = session_client.build_client()`; `await client.connect()`; if not `await client.is_user_authorized()` → log "Session invalid/expired — re-run login" + (best-effort DM admin) + `sys.exit(5)`.
    5. `source_entity = await listener.resolve_source(client)`.
    6. Define `async def on_post(post)`: `try:` `translations = await translator.translate_all(post)`; `result = await publisher.publish_all(client, translations, post.media)`; if `all(result.values())` → state advance + log success; else → log warning + `notify.send_admin_dm(client, format_error_report(post, None, result))` (no state advance). `except Exception as e:` → log traceback + `notify.send_admin_dm(client, format_error_report(post, e))` (no state advance); never re-raise.
    7. `await listener.start_listening(client, source_entity, on_post)`.
    8. Install signal handlers → stop event; `await client.run_until_disconnected()` (or wait on stop event then `await client.disconnect()`).
  - `if __name__ == '__main__': asyncio.run(main())` — also runnable as `python -m bot_trans.main`.

**Non-functional**
- `main.py` < 200 lines (delegate; it's mostly orchestration). `notify.py` < 200 lines.
- Structured logging everywhere; one INFO line per post (`captured → translating → publishing → done/partial/failed`), traceback at ERROR.
- No mocks; real E2E.

## Architecture
```
pm2 ──► python -m bot_trans.main
            │
            ├─ config (ConfigError → exit 2)
            ├─ log.configure(LOG_LEVEL)
            ├─ session_store.load_session()  ── None → exit 3 ; decrypt fail → exit 4
            ├─ session_client.build_client() → client.connect()
            │       └─ not authorized → DM admin (best-effort) → exit 5
            ├─ listener.resolve_source(client)
            ├─ listener.start_listening(client, source, on_post):
            │        on new post → on_post(post):
            │            try:
            │                translations = translator.translate_all(post)        # phase 04 (9 locales, cache, retry)
            │                result        = publisher.publish_all(client, ...)    # phase 05 (sequential, delay, FloodWait)
            │                if all ok: state.set_last_msg_id / mark_group ; log "done"
            │                else:      log warn ; notify.send_admin_dm(report) ; (no state advance)
            │            except Exception as e:
            │                log traceback ; notify.send_admin_dm(report) ; continue
            └─ signals SIGINT/SIGTERM → stop event → client.disconnect()  (graceful)
```

## Related code files
**Create**
- `bot_trans/notify.py`
- `bot_trans/main.py`

**Modify**
- `bot_trans/listener.py` — only if `start_listening`'s `on_post` signature needs a tweak discovered here (keep changes minimal).

## Implementation steps
1. `notify.py`: `send_admin_dm` (resolve target, send, swallow errors) + `format_error_report`.
2. `main.py`: implement the startup sequence with the documented exit codes (2 config / 3 no-session / 4 decrypt / 5 unauthorized).
3. Implement `on_post` with the try/except + state-advance-on-full-success policy + admin DM on partial/failed.
4. Wire `listener.start_listening(client, source_entity, on_post)`.
5. Signal handlers + graceful disconnect; make FloodWait/retry loops in publisher check a shared stop flag (pass it down or use an `asyncio.Event` in a small `runtime.py` if cleaner — only if it doesn't bloat).
6. `python -m bot_trans.main` entry; verify it runs, logs startup, and (with a real source post) does capture → translate → publish to (test) targets → "done"; then kill with Ctrl-C → clean shutdown log.
7. Negative tests: delete `data/session.enc` → start → exits 3 with the right message; wrong `SESSION_ENCRYPTION_KEY` → exits 4; force an exception inside translate → bot logs + DMs Saved Messages + keeps running.

## Todo list
- [ ] `bot_trans/notify.py` — `send_admin_dm` + `format_error_report`
- [ ] `bot_trans/main.py` — startup sequence + exit codes (2/3/4/5)
- [ ] `on_post`: translate_all → publish_all → state advance only on full success; DM admin on partial/error
- [ ] Wire listener with `on_post`
- [ ] Signal handlers + graceful disconnect
- [ ] `python -m bot_trans.main` runs end-to-end against test channels
- [ ] Negative tests (no session / bad key / forced exception) behave as specified

## Success criteria
- `python -m bot_trans.main` with a valid session + filled `channels.json`: a new source post results in 9 translated posts across the 9 targets with a delay between each, then an INFO "done" line; dedup state advanced.
- Missing/invalid/undecryptable session → process exits with a distinct non-zero code and a log line telling the operator to run `scripts/login.py` (pm2 shows it errored).
- An exception while processing one post → traceback logged, a DM lands in Saved Messages (`ADMIN_NOTIFY_TARGET=me`), the process keeps running and handles the next post; dedup state NOT advanced for the failed post.
- Partial publish (some channels fail) → warning logged, admin DM with the `{locale: ok}` map, state NOT advanced.
- SIGINT/SIGTERM → clean disconnect, no traceback spam.

## Risk assessment
- **Re-post on restart after a partial failure** → channels that already got the post may get it again. Mitigation: documented; could later add per-(source_msg_id, locale) sent-set in `state.json` — out of scope for v1 (YAGNI).
- **Admin DM also fails** (e.g. flood) → swallowed + logged; operator still has pm2 logs.
- **Long translate+publish pipeline blocks new events** → events queue up in Telethon; sequential processing is intentional backpressure; note as future concern (a bounded work queue).
- **Signal handling on the deploy host** — pm2 sends SIGINT then SIGKILL; ensure shutdown is fast (< pm2 kill timeout) or it'll be killed hard (acceptable).

## Security considerations
- Best-effort admin DM on session loss must not leak the session string or key — only status text.
- Exit-code messages reference the login script path, never secrets.
- All secrets via env/`session.enc`; no new surfaces.

## Next steps
→ Phase 07 packages this entrypoint for pm2 and writes the operator README + ops runbook (including the documented exit codes and the partial-failure behavior).
