# Phase 01 — Project Scaffold, Config, Session Store, State, Logging

## Context links
- Parent plan: [plan.md](plan.md)
- Research: [reports/researcher-01-telethon-userbot.md](reports/researcher-01-telethon-userbot.md) (§2 StringSession + Fernet), [research/researcher-02-gemini-translation.md](research/researcher-02-gemini-translation.md)
- Blocks: phase-02, phase-03, phase-04 (all import config / session_store / state / logging).

## Overview
- Date: 2026-05-11
- Description: Lay down the project skeleton — directory layout, `requirements.txt`, `.env.example`, `config/channels.json` template, and the foundational modules every later phase imports: `config.py` (env loading + validation), `session_store.py` (Fernet encrypt/decrypt of the Telethon `StringSession`), `state.py` (dedup state persistence), and a shared logging setup.
- Priority: P1 (everything depends on it)
- Implementation status: pending
- Review status: not started

## Key insights
- Telethon `StringSession.save(client.session)` → string; reload via `StringSession(str)`. Never persist plaintext — encrypt at rest. (research-01 §2)
- Fernet: `key = Fernet.generate_key()` (urlsafe base64, 32 bytes) stored in env `SESSION_ENCRYPTION_KEY`; `Fernet(key).encrypt(b...)` / `.decrypt(b...)`. (research-01 §2)
- Telegram entity offsets are UTF-16 code units — relevant to later phases but `state.py` only stores ints/strings here.
- Keep every code file < 200 lines; one concern per module.

## Requirements
**Functional**
- `config.py`: load `.env` via `python-dotenv`; expose typed accessors: `TELEGRAM_API_ID:int`, `TELEGRAM_API_HASH:str`, `GEMINI_API_KEY:str`, `SESSION_ENCRYPTION_KEY:str`, `SOURCE_CHANNEL:str` (default `BMRCopy`), `POST_DELAY_SECONDS:int` (default 45), `ADMIN_NOTIFY_TARGET:str` (default `me`), `LOG_LEVEL:str` (default `INFO`). Raise a clear `ConfigError` listing all missing required keys on import-time validation.
- `config.py` also loads `config/channels.json` → list of `LocaleTarget` dataclasses `{locale, lang_name, channel_id, internal_link_map: dict[str,str] = {}}`. Validate exactly 9 entries; tolerate placeholder `channel_id` values (don't connect here).
- `session_store.py`: `save_session(session_str: str) -> None` (Fernet-encrypt, write `data/session.enc`, 0600 perms), `load_session() -> str | None` (read + decrypt; return None if file missing; raise `SessionDecryptError` on bad key/corrupt), `delete_session() -> None`.
- `state.py`: JSON-backed at `data/state.json`. `get_last_msg_id(source: str) -> int`, `set_last_msg_id(source: str, msg_id: int)`, `seen_group(group_id: int) -> bool`, `mark_group(group_id: int)` (keep a bounded list, e.g. last 200 grouped_ids). Atomic write (temp file + `os.replace`).
- `logging_setup.py` (or `log.py`): `configure(level: str)` → root logger with timestamped structured-ish format `%(asctime)s %(levelname)s %(name)s %(message)s`; module-level `get_logger(name)` helper.

**Non-functional**
- Python 3.11+. No network calls in this phase. Each file < 200 lines.
- `data/` is created on demand (`Path.mkdir(parents=True, exist_ok=True)`), git-ignored (gitignore in phase 07).

## Architecture
```
bot_trans/
  __init__.py
  config.py          # env + channels.json → typed config singletons
  session_store.py   # Fernet encrypt/decrypt of StringSession ↔ data/session.enc
  state.py           # data/state.json: last_msg_id per source, seen grouped_ids
  log.py             # logging configuration + get_logger
config/
  channels.json      # 9-entry template, channel_id = placeholders
data/                # runtime (gitignored): session.enc, state.json
scripts/             # (filled in phase 02)
requirements.txt
.env.example
```
Data flow: `config` is the single source of truth; `session_store` and `state` are pure I/O helpers consumed by listener/main/scripts.

## Related code files
**Create**
- `bot_trans/__init__.py`
- `bot_trans/config.py`
- `bot_trans/session_store.py`
- `bot_trans/state.py`
- `bot_trans/log.py`
- `config/channels.json`
- `requirements.txt`
- `.env.example`

**Modify** — none (new project).

## Implementation steps
1. Create dir tree `bot_trans/`, `config/`, `scripts/`, `data/` (add `data/.gitkeep` so dir exists; real data git-ignored later).
2. `requirements.txt`: `telethon`, `google-genai`, `cryptography`, `python-dotenv`. Pin major versions loosely (e.g. `telethon>=1.36`).
3. `.env.example`: all 8 keys above with comments + defaults; note that `SESSION_ENCRYPTION_KEY` is generated via `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`.
4. `bot_trans/log.py`: implement `configure(level)` and `get_logger(name)`.
5. `bot_trans/config.py`: `load_dotenv()`; define `ConfigError`; read + coerce env; define `LocaleTarget` dataclass; load + validate `config/channels.json`; expose module-level `settings` object and `channels: list[LocaleTarget]`.
6. `bot_trans/session_store.py`: implement `save_session` / `load_session` / `delete_session` with Fernet; chmod 0600 on write; custom `SessionDecryptError`.
7. `bot_trans/state.py`: implement getters/setters with atomic JSON write; bounded `seen_groups` list (deque-like, cap 200).
8. `config/channels.json`: 9 entries — locales `zh-CN/pt-BR/ko/id/fr/ru/fa/es/vi`, `lang_name` = "Simplified Chinese / Brazilian Portuguese / Korean / Indonesian / French / Russian / Persian (Farsi) / Spanish / Vietnamese", `channel_id` = placeholder string `"REPLACE_ME_zh_CN"` etc., `internal_link_map: {}`.
9. Smoke-test: `python -c "from bot_trans import config; print(config.channels)"` with a dummy `.env` → no syntax errors, clear error if env missing.

## Todo list
- [ ] Create directory tree + `data/.gitkeep`
- [ ] `requirements.txt`
- [ ] `.env.example` with all 8 keys + key-gen note
- [ ] `bot_trans/log.py`
- [ ] `bot_trans/config.py` (env + channels.json + validation)
- [ ] `bot_trans/session_store.py` (Fernet)
- [ ] `bot_trans/state.py` (atomic JSON dedup state)
- [ ] `config/channels.json` 9-entry template
- [ ] Import smoke test passes

## Success criteria
- `from bot_trans import config` works with a valid `.env`; raises `ConfigError` enumerating missing keys otherwise.
- `session_store.save_session("x"); load_session() == "x"`; wrong key → `SessionDecryptError`; file perms 0600.
- `state.set_last_msg_id("BMRCopy", 10); get_last_msg_id("BMRCopy") == 10`; `mark_group/seen_group` work; `data/state.json` is valid JSON after concurrent-ish writes.
- All new files < 200 lines.

## Risk assessment
- **Lost `SESSION_ENCRYPTION_KEY`** → session unrecoverable, must re-login. Mitigation: documented in README (phase 07); `load_session` error message says so.
- **Corrupt `state.json`** (crash mid-write) → re-process old posts. Mitigation: atomic temp-file write; on parse failure, log + start fresh (treat as empty state).
- **`channels.json` schema drift** → validate on load with explicit error.

## Security considerations
- `SESSION_ENCRYPTION_KEY` and all secrets only in `.env` (git-ignored, phase 07). `.env.example` ships placeholders only.
- `data/session.enc` written 0600. Never log session string or key.
- No 2FA handling here (that's phase 02) — but reaffirm: 2FA password is in-memory only, never persisted.

## Next steps
→ Phase 02 (auth bootstrap scripts) uses `session_store` + `config`. → Phase 03 uses `state` + `config`.
