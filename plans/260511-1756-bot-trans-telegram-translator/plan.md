---
title: "bot-trans — Telegram channel translation-repost userbot"
description: "Telethon Premium userbot: watches a source channel, translates each post into 9 languages via Gemini (formatting + premium emoji preserved), reposts to per-language target channels with a delay. One-off local scripts for login / logout / channel listing."
status: pending
priority: P2
effort: ~26h
branch: main
tags: [telegram, userbot, translation, gemini]
created: 2026-05-11
---

# bot-trans — Telegram Channel Translation-Repost Userbot

Standalone project at `/Users/gwang/Desktop/bot-trans/`. A single Python process (Telethon
USERBOT logged in as the operator's own Premium clone account) listens to source channel
`t.me/BMRCopy`, translates each new post into 9 languages with Gemini (`gemini-2.5-flash`,
`google-genai`), and reposts each translation — formatting entities + premium custom emoji
preserved — to that locale's target channel, sequentially with a configurable delay. Login is a
one-off local interactive script using Telethon `StringSession`, encrypted at rest with Fernet.
Deploy via pm2 on `bore.mated.dev`, mirroring VortexBot conventions but as its own pm2 app.

## Architecture (high level)

```
source channel (BMRCopy)
   │  events.NewMessage (userbot, Premium)
   ▼
listener ──► dedupe (data/state.json: last_msg_id per source; grouped_id once) ──┐
                                                                                 ▼
                       translator (9 locales): entity→placeholder ─► Gemini ─► placeholder→entity
                       (UTF-16 offset recompute; FSI/PDI bidi for Farsi; cache by src hash; backoff)
                                                                                 │
                                                                                 ▼
                       publisher: rebuild formatting_entities (incl. premium emoji doc_ids) + media
                                  ─► 9 target channels sequentially (POST_DELAY_SECONDS; FloodWait)
                                  ─► optional per-locale internal-link remap (default passthrough)

one-off scripts: scripts/login.py (phone→OTP→2FA → StringSession → Fernet → data/session.enc)
                 scripts/logout.py (client.log_out() + rm data/session.enc)
                 scripts/list_channels.py (iterate dialogs, print admin/creator channels + ids)

resilience: structured logging; missing/invalid session → log "run scripts/login.py" + exit !=0;
            per-post errors caught + DM'd to ADMIN_NOTIFY_TARGET (Saved Messages); graceful shutdown
```

## Phases

| # | Phase | File | Status |
|---|-------|------|--------|
| 1 | Project scaffold: dirs, requirements, .env.example, config.py, channels.json template, session_store (Fernet), state.py, logging | [phase-01-scaffold-config-session-state.md](phase-01-scaffold-config-session-state.md) | pending |
| 2 | Auth bootstrap scripts: login.py (phone/OTP/2FA → encrypted StringSession), logout.py, list_channels.py | [phase-02-auth-bootstrap-scripts.md](phase-02-auth-bootstrap-scripts.md) | pending |
| 3 | Listener: connect userbot w/ stored session, subscribe source, capture text+entities+media, album/grouped, dedupe | [phase-03-listener-source-capture-dedupe.md](phase-03-listener-source-capture-dedupe.md) | pending |
| 4 | Translator core: gemini_client (retry/backoff/cache), entity_codec (placeholder ↔ entity, UTF-16 math, bidi), translator (9 locales), prompt | [phase-04-translator-gemini-entity-codec.md](phase-04-translator-gemini-entity-codec.md) | pending |
| 5 | Publisher: rebuild formatting_entities, send text+media per locale, sequential delay, FloodWait, internal-link remap hook | [phase-05-publisher-reconstruct-send.md](phase-05-publisher-reconstruct-send.md) | pending |
| 6 | Wiring + resilience: main.py (load session → listener → translate all → publish all), notify.py, graceful shutdown, E2E flow | [phase-06-main-wiring-resilience.md](phase-06-main-wiring-resilience.md) | pending |
| 7 | Deployment & docs: ecosystem.config.js (pm2), README, ops runbook, .gitignore | [phase-07-deployment-pm2-readme-runbook.md](phase-07-deployment-pm2-readme-runbook.md) | pending |

## Key dependencies

- Phases 2, 3, 4 depend on 1 (config + session_store + state + logging).
- Phase 5 depends on 3 (message capture shape) + 4 (translation output shape).
- Phase 6 depends on 2, 3, 4, 5 (wires everything; uses session_store from 1).
- Phase 7 depends on 6 (entrypoint must exist).

## Tech stack

Python 3.11+ · telethon · google-genai · cryptography (Fernet) · python-dotenv · pm2.
Constraints: every code file < 200 lines (modularize); KISS / YAGNI / DRY; real implementation, no mocks.
Account safety: conservative delays (30-60s), FloodWait handling; use a dedicated Premium clone account, not a personal one.

## Research

- [reports/researcher-01-telethon-userbot.md](reports/researcher-01-telethon-userbot.md)
- [research/researcher-02-gemini-translation.md](research/researcher-02-gemini-translation.md)
