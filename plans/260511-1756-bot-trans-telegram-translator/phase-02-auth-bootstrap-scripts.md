# Phase 02 — Auth Bootstrap Scripts (login / logout / list_channels)

## Context links
- Parent plan: [plan.md](plan.md)
- Depends on: [phase-01-scaffold-config-session-state.md](phase-01-scaffold-config-session-state.md) (`config`, `session_store`)
- Research: [reports/researcher-01-telethon-userbot.md](reports/researcher-01-telethon-userbot.md) (§1 2FA, §2 StringSession/logout, §8 list admin channels)

## Overview
- Date: 2026-05-11
- Description: Three one-off CLI scripts the operator runs locally on their machine: `scripts/login.py` (interactive phone → OTP → 2FA password, produces an encrypted `data/session.enc`), `scripts/logout.py` (server-side logout + delete the session file), and `scripts/list_channels.py` (loads the session, lists every channel where the account is admin/creator with numeric IDs + titles so the operator can fill `config/channels.json`).
- Priority: P1
- Implementation status: pending
- Review status: not started

## Key insights
- Telethon interactive sign-in: `client.start()` does phone/OTP prompts, but for explicit control use `client.send_code_request(phone)` then `client.sign_in(phone, code)`, catching `SessionPasswordNeededError` → `client.sign_in(password=...)`. (research-01 §1)
- `StringSession.save(client.session)` after a successful sign-in → the portable session string. (research-01 §2)
- `await client.log_out()` invalidates the session server-side; then delete the local file. (research-01 §2)
- Admin/creator channels: iterate `client.iter_dialogs()`, keep `d.is_channel` entities, check `entity.creator` or `entity.admin_rights is not None`. (research-01 §8 — the bare `creator_id` check in research is incomplete; use `creator` / `admin_rights`.)
- These scripts run with a **temporary in-memory** `StringSession()` during login (so nothing touches disk until success), then we encrypt and persist via `session_store.save_session`.

## Requirements
**Functional**
- `scripts/login.py`:
  1. `getpass`/`input` prompt for phone number (E.164).
  2. `TelegramClient(StringSession(), API_ID, API_HASH)`; `connect()`; `send_code_request(phone)`.
  3. `input("OTP code: ")`; `sign_in(phone, code)`.
  4. On `SessionPasswordNeededError`: `getpass("2FA password: ")` (hidden), `sign_in(password=pw)`; `pw` lives only in that local variable, never logged.
  5. On success: `s = StringSession.save(client.session)`; `session_store.save_session(s)`; print "Saved data/session.enc" + reminder to keep `SESSION_ENCRYPTION_KEY` safe; `disconnect()`.
  6. Friendly errors for `PhoneCodeInvalidError`, `PhoneCodeExpiredError`, `PasswordHashInvalidError`.
- `scripts/logout.py`:
  1. `s = session_store.load_session()`; if None → print "no session" + exit 0.
  2. `client = TelegramClient(StringSession(s), ...)`; `connect()`; `await client.log_out()`.
  3. `session_store.delete_session()`; print confirmation.
- `scripts/list_channels.py`:
  1. Load session (error + exit non-zero if missing → "run scripts/login.py first").
  2. `connect()`; `async for d in client.iter_dialogs(): if d.is_channel and (getattr(d.entity, 'creator', False) or getattr(d.entity, 'admin_rights', None))` → collect `(d.id, d.title, 'creator' if d.entity.creator else 'admin')`.
  3. Print a table: `id  | role    | title`. Hint: paste the ids into `config/channels.json`. `disconnect()`.

**Non-functional**
- Each script `< 200` lines (they're small). Use `asyncio.run(main())`.
- Run from repo root: `python -m scripts.login` (add `scripts/__init__.py`) or `python scripts/login.py` — pick one and document it consistently.
- No secrets printed; OTP/2FA never echoed where avoidable (`getpass` for password).

## Architecture
```
operator's laptop
  scripts/login.py ── Telethon (StringSession in RAM) ── Telegram MTProto
       │ on success
       ▼
  session_store.save_session()  ──►  data/session.enc  (Fernet, 0600)

  scripts/logout.py ── load_session → log_out() → delete_session()
  scripts/list_channels.py ── load_session → iter_dialogs → print admin/creator channels
```

## Related code files
**Create**
- `scripts/__init__.py`
- `scripts/login.py`
- `scripts/logout.py`
- `scripts/list_channels.py`

**Modify** — none.

## Implementation steps
1. `scripts/__init__.py` (empty) so `python -m scripts.x` works.
2. `scripts/login.py`: implement the 6-step interactive flow above; wrap in `try/except` for the named Telethon errors; `asyncio.run`.
3. `scripts/logout.py`: implement load → log_out → delete.
4. `scripts/list_channels.py`: implement dialog iteration + pretty print; exit non-zero with guidance if no session.
5. Manual test (operator, real account): run `login.py` → confirm `data/session.enc` appears; run `list_channels.py` → see channel ids; (optionally) `logout.py` then re-`login.py`.
6. Sanity: import each script module → no syntax errors (`python -c "import scripts.login"`).

## Todo list
- [ ] `scripts/__init__.py`
- [ ] `scripts/login.py` (phone → OTP → 2FA → encrypted StringSession)
- [ ] `scripts/logout.py` (log_out + delete session.enc)
- [ ] `scripts/list_channels.py` (list admin/creator channels + ids)
- [ ] Manual run on real account produces `data/session.enc`
- [ ] Syntax/import check passes

## Success criteria
- Running `login.py` with valid phone/OTP(/2FA) creates a working encrypted `data/session.enc`.
- A subsequent `list_channels.py` connects using that session and prints the operator's admin channels with numeric ids.
- `logout.py` invalidates the session server-side and removes the local file.
- 2FA password never appears in logs/stdout; not persisted.

## Risk assessment
- **OTP rate-limit / FloodWait on repeated login attempts** → advise operator to wait; surface the FloodWait seconds in the error message.
- **VoIP / fresh number flagged** → research-01 §7: avoid VoIP numbers; document using an aged Premium clone account.
- **Wrong `SESSION_ENCRYPTION_KEY` later** → session won't decrypt; documented.

## Security considerations
- 2FA password: `getpass`, in-memory only, never logged, never written.
- Session string only persisted via Fernet-encrypted `data/session.enc` (0600).
- Scripts are local-operator tools — not exposed over network; no remote/self-service onboarding surface (per spec).

## Next steps
→ Phase 03 (listener) consumes `session_store.load_session()` to start the userbot. Operator workflow: `login.py` → `list_channels.py` → fill `config/channels.json` → pm2 start (phase 07).
