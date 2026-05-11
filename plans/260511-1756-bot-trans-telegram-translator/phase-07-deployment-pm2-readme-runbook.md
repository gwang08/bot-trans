# Phase 07 — Deployment & Docs: pm2 ecosystem, README, Ops Runbook, .gitignore

## Context links
- Parent plan: [plan.md](plan.md)
- Depends on: [phase-06-main-wiring-resilience.md](phase-06-main-wiring-resilience.md) (entrypoint `python -m bot_trans.main` must exist), and references all prior phases for setup steps.
- Research: [reports/researcher-01-telethon-userbot.md](reports/researcher-01-telethon-userbot.md) (account-safety notes for the README risk section)

## Overview
- Date: 2026-05-11
- Description: Make the project deployable and operable. `ecosystem.config.js` for pm2 (single process running `python -m bot_trans.main`, restart policy, log files), a `README.md` covering the full first-time setup (create a Telegram app for `api_id`/`api_hash`, `pip install -r requirements.txt`, generate `SESSION_ENCRYPTION_KEY`, run `scripts/login.py`, run `scripts/list_channels.py`, fill `config/channels.json`, `pm2 start`), a short ops runbook (re-login, rotate session/key, check logs, what the non-zero exit codes mean), and a `.gitignore` that excludes `data/` and `.env`. Deploy conventions mirror VortexBot: SSH + pm2 on `bore.mated.dev`, but bot-trans runs as its own pm2 app.
- Priority: P2
- Implementation status: pending
- Review status: not started

## Key insights
- VortexBot deploy pattern (mirror, don't share infra): SSH to `bore.mated.dev`, `git pull`, `pip install -r requirements.txt` (or venv), `pm2 start ecosystem.config.js` / `pm2 restart`. bot-trans = a separate pm2 app name (`bot-trans`).
- `.env` changes on a pm2 app may not take effect with `pm2 reload` alone — note in the runbook to `pm2 delete bot-trans && pm2 start ecosystem.config.js` after editing `.env` (matches the VortexBot operational gotcha). [Operator note — confirm host pm2 behavior.]
- pm2 sees the process as down when `main.py` exits non-zero (session missing/invalid) — that IS the health signal; the runbook maps each exit code (2 config, 3 no session, 4 decrypt fail, 5 unauthorized) to an action.
- `data/session.enc` and `data/state.json` are runtime state — never committed; `data/.gitkeep` keeps the dir.
- Account-ban risk is real: README must state the recommendation to use a dedicated Premium clone account (not a personal account), keep `POST_DELAY_SECONDS` in 30-60s, and that source text is sent to Google's Gemini API.

## Requirements
**Functional**
- `ecosystem.config.js`: one app, `name: 'bot-trans'`, `script: 'python'` (or `python3`), `args: '-m bot_trans.main'`, `cwd: <repo path>`, `interpreter: 'none'`, `autorestart: true`, `max_restarts` + `restart_delay` (so a missing-session crash-loop backs off, e.g. `restart_delay: 30000`), `out_file`/`error_file` under `logs/`, `env: { PYTHONUNBUFFERED: '1' }`. Recommend a venv path for `script` if used on the host.
- `README.md` sections: (1) What it does (1 paragraph) + the ban/data-disclosure warnings; (2) Prerequisites (Python 3.11+, a Telegram app at my.telegram.org for `api_id`/`api_hash`, a Gemini API key, a dedicated Premium clone account); (3) Install (`python -m venv`, `pip install -r requirements.txt`); (4) Configure (`cp .env.example .env`; generate `SESSION_ENCRYPTION_KEY` via the documented one-liner; fill the env); (5) Login (`python scripts/login.py` → phone/OTP/2FA → `data/session.enc`); (6) Discover channels (`python scripts/list_channels.py` → copy ids); (7) Fill `config/channels.json` (9 entries, replace the `REPLACE_ME_*` placeholders with target channel ids; optional `internal_link_map`); (8) Run (`pm2 start ecosystem.config.js`; `pm2 logs bot-trans`); (9) Update/redeploy (SSH, `git pull`, `pip install -r requirements.txt`, `pm2 restart bot-trans`); (10) Architecture diagram (copy the one from `plan.md`); (11) Config reference (table of all 8 `.env` keys + defaults).
- `docs/ops-runbook.md` (the repo's `docs/` dir): (a) Re-login / rotate session — `python scripts/logout.py` then `python scripts/login.py`; (b) Rotate `SESSION_ENCRYPTION_KEY` — generate new key, you must re-login (old `session.enc` is unreadable), update `.env`, restart; (c) After editing `.env` — `pm2 delete bot-trans && pm2 start ecosystem.config.js` (reload alone may keep stale env); (d) Check status/logs — `pm2 status bot-trans`, `pm2 logs bot-trans --lines 200`, `logs/error.log`; (e) Exit-code table (2 → fix `.env`/missing key; 3 → run `scripts/login.py`; 4 → wrong `SESSION_ENCRYPTION_KEY` or corrupt `session.enc`, re-login; 5 → session expired/revoked, re-login); (f) "It's posting duplicates after a restart" → expected after a partial publish failure; check `data/state.json` and the prior error DM; (g) Pause posting — `pm2 stop bot-trans`; (h) Where things live — `data/session.enc`, `data/state.json`, `config/channels.json`, `logs/`.
- `.gitignore`: `.env`, `data/` (but keep `data/.gitkeep`), `logs/`, `__pycache__/`, `*.pyc`, `.venv/`, `*.session` (stray Telethon files).

**Non-functional**
- Markdown/JS config files — no 200-line limit, but keep README focused.
- No code changes to `bot_trans/` here (docs + config only); if `logs/` dir is referenced, add `logs/.gitkeep`.

## Architecture
```
host (bore.mated.dev), via SSH:
  ~/bot-trans/                 (git clone)
    .venv/                     (python -m venv; pip install -r requirements.txt)
    .env                       (secrets — NOT in git)
    config/channels.json       (9 target channel ids — committed with placeholders, filled on host)
    data/session.enc           (created by scripts/login.py — NOT in git)
    data/state.json            (runtime dedup — NOT in git)
    logs/{out,error}.log       (pm2 — NOT in git)
    ecosystem.config.js  ──►  pm2 start  ──►  app "bot-trans": python -m bot_trans.main
```

## Related code files
**Create**
- `ecosystem.config.js`
- `README.md`
- `docs/ops-runbook.md`
- `.gitignore`
- `logs/.gitkeep`, `data/.gitkeep` (if not already added in phase 01)

**Modify** — none.

## Implementation steps
1. `.gitignore` with the entries above; ensure `data/.gitkeep` and `logs/.gitkeep` exist and are force-added.
2. `ecosystem.config.js` — single `bot-trans` app, `interpreter: 'none'`, `script: 'python'` (or `.venv/bin/python`), `args: '-m bot_trans.main'`, `cwd`, `autorestart`, `restart_delay: 30000`, `max_restarts`, `out_file: './logs/out.log'`, `error_file: './logs/error.log'`, `env: { PYTHONUNBUFFERED: '1' }`.
3. `README.md` — write the 11 sections; reuse the architecture diagram from `plan.md`; include the `SESSION_ENCRYPTION_KEY` generation one-liner; include the config-key table.
4. `docs/ops-runbook.md` — write sections (a)–(h), especially the exit-code table and the `.env`-change pm2 procedure.
5. Verify: `pm2 start ecosystem.config.js` locally (or describe the host steps), `pm2 logs bot-trans` shows the startup sequence; with no session it crash-loops with `restart_delay` backoff and the right error line.
6. Final repo hygiene: `git status` shows `.env`/`data/`/`logs/` ignored; `config/channels.json` committed with placeholders only.

## Todo list
- [ ] `.gitignore` (.env, data/, logs/, __pycache__, *.session, .venv)
- [ ] `data/.gitkeep` + `logs/.gitkeep`
- [ ] `ecosystem.config.js` (single `bot-trans` pm2 app, restart backoff, log files)
- [ ] `README.md` (setup → login → list_channels → fill channels.json → pm2 start → redeploy + config table + diagram + warnings)
- [ ] `docs/ops-runbook.md` (re-login, key rotation, .env-change procedure, exit codes, logs, dup-after-restart)
- [ ] Verify `pm2 start` / `pm2 logs` work and crash-loop backs off when no session

## Success criteria
- A fresh operator can follow `README.md` end-to-end and get a running `bot-trans` pm2 app that reposts translations.
- `pm2 start ecosystem.config.js` launches `python -m bot_trans.main`; logs go to `logs/`; a missing session causes a backed-off crash-loop (not a tight loop) with a clear log line.
- `git status` confirms `.env`, `data/`, `logs/` are ignored; `config/channels.json` is committed with placeholder ids.
- The ops runbook lets the operator re-login, rotate the key, safely apply `.env` changes, interpret exit codes, and read logs without guessing.

## Risk assessment
- **Operator commits `.env` or `data/session.enc`** → `.gitignore` prevents it; README warns explicitly; if it ever happens → rotate API hash + `SESSION_ENCRYPTION_KEY` + re-login.
- **Stale `.env` after `pm2 reload`** → runbook prescribes `pm2 delete && pm2 start` (mirrors known VortexBot gotcha) — confirm on the actual host.
- **Crash-loop on the host hammering Telegram** → `restart_delay: 30000` + `max_restarts` cap; missing-session exit is intentional and benign (no Telegram calls before the auth check).
- **Wrong Python on host** → README specifies 3.11+ and a venv; `ecosystem.config.js` can point at `.venv/bin/python`.

## Security considerations
- `.gitignore` is the primary guard for secrets; README reiterates "never commit `.env` or `data/`".
- Runbook documents key/session rotation procedure.
- README discloses: source post text is sent to Google's Gemini API; Telegram-ban risk; use a dedicated Premium clone account, not a personal one.

## Next steps
- Project complete after this phase. Follow-ups (out of scope, YAGNI): per-locale `internal_link_map` population once real link mappings are known; per-(msg,locale) sent-set to fully eliminate restart duplicates; optional parallel Gemini calls; metrics/healthcheck endpoint.
