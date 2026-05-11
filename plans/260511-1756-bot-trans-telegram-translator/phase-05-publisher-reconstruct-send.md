# Phase 05 — Publisher: Reconstruct Entities, Send Text+Media Per Locale, Delay, FloodWait, Link Remap

## Context links
- Parent plan: [plan.md](plan.md)
- Depends on: [phase-03-listener-source-capture-dedupe.md](phase-03-listener-source-capture-dedupe.md) (`SourcePost.media`), [phase-04-translator-gemini-entity-codec.md](phase-04-translator-gemini-entity-codec.md) (`Translation.text`/`.entities`), [phase-01-scaffold-config-session-state.md](phase-01-scaffold-config-session-state.md) (`config`, `log`)
- Used by: [phase-06-main-wiring-resilience.md](phase-06-main-wiring-resilience.md)
- Research: [reports/researcher-01-telethon-userbot.md](reports/researcher-01-telethon-userbot.md) (§3 send custom emoji, §6 multi-channel delay, §7 FloodWait/account safety)

## Overview
- Date: 2026-05-11
- Description: The publisher half of the userbot — take the 9 `Translation`s for one source post plus the original media list, and send each translation to its locale's target channel: text with reconstructed `formatting_entities` (including original premium custom-emoji `document_id`s — works because the account is Premium), media re-sent as a single photo or as an album, posting to channels **sequentially with a configurable delay** between each (default `POST_DELAY_SECONDS=45`, range 30-60s). Handle `FloodWaitError` (sleep the requested seconds + retry). Provide an optional per-locale internal-link remapping hook (config table `internal_link_map` per channel; default = passthrough).
- Priority: P1
- Implementation status: pending
- Review status: not started

## Key insights
- Premium userbot CAN send `MessageEntityCustomEmoji` via `formatting_entities=[...]`; Bot API cannot. Pass the entity objects produced by `entity_codec.from_placeholders` straight through. (research-01 §3)
- Text + single media: `client.send_file(target, file=media, caption=text, formatting_entities=entities)`. Text-only: `client.send_message(target, text, formatting_entities=entities)`. Album: `client.send_file(target, file=[m1,m2,...], caption=text, formatting_entities=entities)` — caption on the album. Telethon accepts a list of media for albums. (research-01 §5/§6)
- Delay between channels prevents flood; spec wants 30-60s (much more conservative than research-01's 2-3s example) — use `config.settings.POST_DELAY_SECONDS`. Sleep BEFORE each send except the first. (research-01 §6/§7)
- `FloodWaitError.seconds` → `await asyncio.sleep(e.seconds + small_buffer)` then retry that one send (bounded retries, e.g. 3). Telethon also auto-sleeps for waits under `flood_sleep_threshold` — keep that default but handle long waits explicitly. (research-01 §7)
- Re-sending `message.media` re-uploads the file (no shared file_id across the same account chats for media in all cases) — acceptable; for albums keep order.
- Internal-link remap: posts contain `t.me/BMRGoldScalper/1511`-style links inside `text_url` entities or as plain text/`url` entities. Hook: `remap_links(text, entities, link_map) -> (text, entities)`. Default `link_map == {}` → return inputs unchanged (passthrough). When non-empty, do literal substring replacement of mapped channel paths, adjusting affected entity offsets (UTF-16).

## Requirements
**Functional**
- `bot_trans/publisher.py`:
  - `async def publish_translation(client, target: LocaleTarget, text: str, entities: list, media: list) -> None` — applies `remap_links` (if `target.internal_link_map`), then sends: media-list → album; single media → `send_file`; no media → `send_message`. Wrapped in `_send_with_floodwait` (bounded retries on `FloodWaitError`). Logs target channel id + locale + message length on success.
  - `async def publish_all(client, translations: list[Translation], media: list) -> dict[str, bool]` — iterate `config.channels` order; for i>0 `await asyncio.sleep(config.settings.POST_DELAY_SECONDS)`; call `publish_translation`; collect per-locale success/failure; on a per-channel exception → log + record False + continue (don't abort the rest). Return the result map (used by main for the admin notify summary).
  - `_send_with_floodwait(coro_factory, max_retries=3)` — call; on `FloodWaitError` sleep `e.seconds + 2` and retry up to `max_retries`; on exhaustion re-raise.
  - Channel-id resolution: `target.channel_id` may be an int id or a username; resolve via `client.get_input_entity` once per channel and cache (module dict) — but error clearly if it's still a placeholder string like `REPLACE_ME_*` (skip that locale + log + record False).
- `bot_trans/link_remap.py` (small): `remap_links(text, entities, link_map) -> (text, entities)` — passthrough when `link_map` empty; otherwise UTF-16-aware substring replace + offset fixups.

**Non-functional**
- `publisher.py` and `link_remap.py` each < 200 lines.
- No mocks — real Telethon sends (testing phase will use a throwaway test channel or skip-if-no-session).
- Idempotency is NOT required (each source post sent once; dedupe is upstream in the listener) — but if `publish_all` partially fails, main decides whether to advance state (see phase 06: advance state only if a configurable threshold of channels succeeded, else retry once / notify).

## Architecture
```
[Translation x9] (from translator)        original media list (from listener SourcePost)
        │                                          │
        └──────────────┬───────────────────────────┘
                       ▼  publish_all(client, translations, media)
        for i, (translation, target) in enumerate(zip(translations, config.channels)):
            if i > 0: await asyncio.sleep(POST_DELAY_SECONDS)        # 30-60s
            remap_links(text, entities, target.internal_link_map)    # passthrough by default
            ┌─ media list  → client.send_file(target, file=[...], caption=text, formatting_entities=entities)   # album
            ├─ 1 media     → client.send_file(target, file=m, caption=text, formatting_entities=entities)
            └─ no media    → client.send_message(target, text, formatting_entities=entities)
            wrapped in _send_with_floodwait (FloodWaitError → sleep e.seconds+2, retry x3)
            on per-channel error → log + result[locale]=False + continue
        return {locale: ok_bool}
```

## Related code files
**Create**
- `bot_trans/publisher.py`
- `bot_trans/link_remap.py`

**Modify** — none.

## Implementation steps
1. `link_remap.py`: implement `remap_links` — early-return on empty map; else literal replace each `old_path→new_path` in `text`, and for each replacement adjust the UTF-16 offsets of entities that start after the replacement point (and lengths of entities spanning it). Keep it minimal.
2. `publisher.py`: `_resolve_target(client, target)` — placeholder guard → raise `PlaceholderChannelError`; else `get_input_entity`, cache.
3. `_send_with_floodwait(coro_factory, max_retries)` helper.
4. `publish_translation`: resolve target; `remap_links`; branch on `len(media)` (0 / 1 / >1); build the right Telethon call inside `_send_with_floodwait`; log success.
5. `publish_all`: loop `config.channels`; inter-channel `asyncio.sleep(POST_DELAY_SECONDS)` (skip before first); try/except per channel → record bool, log, continue; return result map.
6. Manual test: with a test source post + 1-2 throwaway target channels filled into `channels.json`, run `publish_all` → confirm formatting/emoji render, delay observed, FloodWait (if triggered) handled.

## Todo list
- [ ] `link_remap.py` — `remap_links` (passthrough default + UTF-16 offset fixup)
- [ ] `publisher.py` — `_resolve_target` + placeholder guard + cache
- [ ] `_send_with_floodwait` (FloodWaitError sleep+retry x3)
- [ ] `publish_translation` (album / single-media / text-only branches, `formatting_entities`)
- [ ] `publish_all` (sequential, `POST_DELAY_SECONDS`, per-channel error isolation, result map)
- [ ] Manual send test against throwaway target channel(s)
- [ ] Files < 200 lines

## Success criteria
- A translated post lands in the target channel with bold/links rendered and premium custom emoji visible (entity `document_id` honored).
- A photo+caption source post → target gets the photo with the translated caption + entities; an album → target gets an album in original order with the caption on it.
- Channels are posted to one after another with ≈`POST_DELAY_SECONDS` between them (verified via timestamps/logs).
- A `FloodWaitError` causes a sleep of the requested duration then a successful retry (no crash).
- One channel failing (e.g. left a placeholder id, or no admin rights) does not stop the other 8; `publish_all` returns `{locale: bool}` reflecting it.
- With a non-empty `internal_link_map`, mapped links are rewritten and their entities still align; with empty map, links are byte-identical.

## Risk assessment
- **Account flood/ban from too-fast posting** → conservative `POST_DELAY_SECONDS` default 45 (30-60 range), FloodWait handling, single source channel, ≤9 posts per source post. Documented in README as a real ban risk; recommend dedicated Premium clone account.
- **Premium expires** → custom-emoji sends start failing → catch, log, DM admin; continue (emoji entity will error — consider stripping custom-emoji entities and retrying once as a degradation path).
- **Placeholder channel ids never filled** → `PlaceholderChannelError` → that locale recorded False, loud log; bot keeps running for the rest.
- **Media re-upload bandwidth** → acceptable; note as future optimization (cache uploaded file handles per run).
- **Partial publish then crash** → state-advance policy lives in phase 06 (advance only if ≥ threshold succeeded; else retry/notify) — flagged here as a cross-phase concern.

## Security considerations
- Sends only to channels listed in `config/channels.json` (operator-controlled).
- No secrets in this layer; reuses the existing client.
- Don't log full post text at INFO (length + ids only); DEBUG may include text.

## Next steps
→ Phase 06 wires `publish_all` after `translate_all` inside the listener's `on_post`, adds the admin-notify summary on partial failure, and decides state advancement.
