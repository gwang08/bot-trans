# Phase 03 — Listener: Source Subscribe, Message Capture, Album Handling, Dedupe

## Context links
- Parent plan: [plan.md](plan.md)
- Depends on: [phase-01-scaffold-config-session-state.md](phase-01-scaffold-config-session-state.md) (`config`, `session_store`, `state`, `log`)
- Used by: [phase-05-publisher-reconstruct-send.md](phase-05-publisher-reconstruct-send.md), [phase-06-main-wiring-resilience.md](phase-06-main-wiring-resilience.md)
- Research: [reports/researcher-01-telethon-userbot.md](reports/researcher-01-telethon-userbot.md) (§3 custom emoji, §5 channel posts / media groups, §7 caching channel entity)

## Overview
- Date: 2026-05-11
- Description: The listener half of the userbot — connect a `TelegramClient` from the stored encrypted session, resolve & subscribe to the source channel (`SOURCE_CHANNEL`, default `BMRCopy`), register an `events.NewMessage` handler that captures each new post's text + entities + media (plain text, photo, photo+caption, and grouped media albums), dedupes against `data/state.json` so a restart doesn't re-post old messages, and yields a normalized `SourcePost` object to the rest of the pipeline (translator/publisher are wired in phase 06).
- Priority: P1
- Implementation status: pending
- Review status: not started

## Key insights
- `@client.on(events.NewMessage(chats=source))` — `chats` accepts username/id; resolve the entity once at startup and cache it (avoid repeated resolves → flood). (research-01 §5, §7)
- Albums: each message has a `grouped_id`; Telethon fires the handler per-message. Use `events.Album` if available, OR collect by `grouped_id` with a short debounce, OR on first message of a group fetch the rest via `client.get_messages(chat, ids=range)`. Process each `grouped_id` exactly once → `state.seen_group`. (research-01 §5)
- Entities to capture from `message.entities`: `MessageEntityBold`, `MessageEntityItalic`, `MessageEntityTextUrl`/`MessageEntityUrl`, `MessageEntityCode`/`Pre`, `MessageEntityMentionName`/`Mention`, and crucially `MessageEntityCustomEmoji` (premium emoji, has `.document_id`). Offsets are UTF-16 code units. (research-01 §3, §4)
- Dedupe on startup: read `state.get_last_msg_id(source)`; ignore any event whose `message.id <= last_id`; after successful handling, `set_last_msg_id`. (Per spec — on restart, don't re-post.)
- Media: keep the Telethon `Message`/media object reference; re-sending via `client.send_file(target, message.media)` re-uploads — acceptable. For albums, keep the ordered list of media.

## Requirements
**Functional**
- `bot_trans/session_client.py` (small helper): `build_client() -> TelegramClient` — `load_session()`; if None → raise `NoSessionError` (caller in main logs "run scripts/login.py" + exits non-zero); else `TelegramClient(StringSession(s), API_ID, API_HASH)`.
- `bot_trans/listener.py`:
  - `class SourcePost`: `source: str`, `message_id: int`, `grouped_id: int | None`, `text: str`, `entities: list` (raw Telethon entity objects), `media: list` (0..n media objects, ordered), `is_album: bool`.
  - `async def resolve_source(client) -> Entity` — resolve + return the source channel entity once.
  - `async def start_listening(client, source_entity, on_post: Callable[[SourcePost], Awaitable])` — register the `NewMessage` (and album) handler; dedupe via `state`; build `SourcePost`; `await on_post(post)`; on success `state.set_last_msg_id(source, max_id)` and `state.mark_group(grouped_id)`.
  - Album collection: implement via `events.Album` if the installed Telethon supports it; otherwise a `grouped_id → asyncio.Task` debounce (e.g. 1.5s) that gathers buffered messages.
- Logging: log every captured post id (and grouped_id), text length, #entities, #media at INFO; skipped-as-stale at DEBUG.

**Non-functional**
- `listener.py` and `session_client.py` each < 200 lines.
- No translation/publishing here — `on_post` callback is injected by phase 06; phase 03 may ship a no-op/logging callback for standalone testing.
- Don't crash on a malformed message — catch per-post, log, continue (full resilience policy in phase 06).

## Architecture
```
session_store.load_session() ─► session_client.build_client() ─► TelegramClient
                                                                      │ .connect() / start()
                                            resolve_source(client) ───┘
                                                      │
                events.NewMessage(chats=source) ──────┤
                events.Album (or grouped_id debounce) ─┘
                                                      ▼
                          dedupe (state.last_msg_id / seen_group)
                                                      ▼
                          build SourcePost(text, entities[], media[], grouped_id)
                                                      ▼
                                          await on_post(post)   ← injected by main.py
                                                      ▼
                          on success: state.set_last_msg_id / mark_group
```

## Related code files
**Create**
- `bot_trans/session_client.py`
- `bot_trans/listener.py`

**Modify** — none (consumes phase-01 modules as-is).

## Implementation steps
1. `session_client.py`: `build_client()` + `NoSessionError`.
2. `listener.py`: define `SourcePost` dataclass.
3. Implement `resolve_source(client)` (resolve `config.settings.SOURCE_CHANNEL`, log title + id, return entity).
4. Implement `start_listening`: register handler(s); on event → if `message.id <= state.get_last_msg_id(source)` skip; if `grouped_id` and `state.seen_group(grouped_id)` skip.
5. Album handling: prefer `from telethon import events; @client.on(events.Album(chats=...))`; fallback debounce path if not available — implement whichever Telethon version supports cleanly, document the choice in a code comment.
6. Build `SourcePost` from the (single or grouped) messages: concatenate caption text (album caption usually on first item), collect entities (with their UTF-16 offsets intact), collect media list in order.
7. `await on_post(post)`; on no exception → update state.
8. Standalone test harness (not committed or under `if __name__ == '__main__'`): build client, resolve source, `start_listening(... on_post=log_it)`, `client.run_until_disconnected()` — verify real posts are captured with correct text/entities/media counts.

## Todo list
- [ ] `bot_trans/session_client.py` (`build_client`, `NoSessionError`)
- [ ] `bot_trans/listener.py` — `SourcePost` dataclass
- [ ] `resolve_source` (resolve + cache + log)
- [ ] `start_listening` with `NewMessage` handler + dedupe
- [ ] Album / grouped_id handling (process once per group)
- [ ] Capture text + entities (incl. `MessageEntityCustomEmoji`) + ordered media
- [ ] State update on successful handling
- [ ] Manual capture test against real source channel

## Success criteria
- A new plain-text post in `BMRCopy` fires the handler, `SourcePost.text`/`entities` populated, `media == []`.
- A photo+caption post → `media` has 1 item, caption text + entities captured.
- An album → handler runs once for the group, `is_album == True`, `media` ordered, `grouped_id` recorded; a duplicate event for the same `grouped_id` is ignored.
- Restarting the listener does NOT re-fire for messages with id ≤ stored `last_msg_id`.
- Custom (premium) emoji in a post → captured as `MessageEntityCustomEmoji` with `.document_id` preserved.

## Risk assessment
- **Album event support varies by Telethon version** → pick a version that has `events.Album`; pin it in `requirements.txt`; document fallback.
- **Partial album delivery / race** → debounce window before building the group; if a late item arrives after processing, the `seen_group` guard prevents a second post (that late item is dropped — accepted, log a warning).
- **Source channel not joined / no access** → `resolve_source` raises; main logs and exits non-zero.
- **High post volume** → sequential processing in main (phase 06) naturally backpressures; note in risks.

## Security considerations
- Reuses the encrypted session only; never re-exports or logs it.
- No new secrets. Don't log full message text at INFO if it could be sensitive — log length + ids; full text only at DEBUG.

## Next steps
→ Phase 04 builds the translator that consumes `SourcePost.text` + `entities`. → Phase 06 injects the real `on_post` (translate → publish).
