<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/logo-transparent-dark.svg">
    <img src="docs/brand/logo-transparent-light.svg" alt="ProfScope" width="220">
  </picture>
</p>

<h3 align="center">Honest, anonymous professor reviews, written by students and checked by a local AI</h3>

<p align="center">
  <a href="https://github.com/m1ser1ti/profscope/actions/workflows/ci.yml"><img src="https://github.com/m1ser1ti/profscope/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/tests-258%20passing-2ea44f" alt="258 tests passing">
  <img src="https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white" alt="Python 3.12">
  <img src="https://img.shields.io/badge/flask-3.1-000000?logo=flask&logoColor=white" alt="Flask 3.1">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Ollama-local%20AI-000000?logo=ollama&logoColor=white" alt="Ollama">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#how-a-review-travels">How a review travels</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#ai-moderation">AI moderation</a> ·
  <a href="#deployment">Deployment</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/home-desktop-dark.jpg">
    <img src="docs/screenshots/home-desktop-light.jpg" alt="ProfScope home page" width="900">
  </picture>
</p>

> [!NOTE]
> The public site, www.profscope.com, is paused for now. ProfScope is an independent student project and is not affiliated with any university.

## Features

**Find a professor fast.** 202 professors in 9 schools and programs, search as you type, and school pages you can filter and sort.

**Rate in under a minute.** A 1–10 rating, plus an optional course code, difficulty, "would take again" and tags. A written review is optional and has to be in English.

**Numbers you can trust.** A professor's average appears only after 5 ratings, and the rating spread only from then on, so one student cannot define anyone.

**Moderation in layers.**
- A swear-word filter for English, Russian and Azerbaijani, written in Cyrillic or Latin letters, including stretched letters and digits.
- Every written review waits until a local AI model has checked it against the [review rules](public/rules.html).
- Reports from three different networks take a review down for another check.
- A private admin queue, with undo.
- Professors can ask for their profile to be removed.

**Abuse protection.**
- An anonymous cookie that is signed, so it cannot be forged.
- Separate limits per browser, per network and per professor, shared through Redis.
- A flag in the admin queue when ratings arrive in a burst.

**Private by design.**
- No accounts, no names, no third-party trackers.
- Browser and network codes are kept only as keyed hashes.
- Review text never leaves the site except to the moderator's own Mac.

**Feels native everywhere.**
- On phones: a bottom tab bar, a full-screen search and the review form in a bottom sheet.
- Tablet layouts, and light and dark themes.

**Built to last.**
- 258 tests and a strict Content Security Policy, with no front-end build step.
- A health check endpoint.
- Nightly dated backups with a one-command restore.

## Screenshots

<p align="center">
  <img src="docs/screenshots/phone-trio.png" alt="Home, professor page and review sheet on a phone" width="820">
</p>

<p align="center">
  <img src="docs/screenshots/professor-desktop.png" alt="A professor page on desktop" width="900">
</p>

<p align="center"><sub>Screenshots use demo data with fictional names.</sub></p>

## How a review travels

```mermaid
flowchart TD
    A["Student submits a review"] --> B{"Server checks:<br/>rate limits, swear words,<br/>English only"}
    B -->|refused| X["Clear message to the student"]
    B -->|rating only| P["Published"]
    B -->|with text| W["Awaiting moderation"]
    W --> M["AI moderator<br/>local Ollama model on a Mac"]
    M -->|ok| P
    M -->|remove| H["Hidden"]
    M -->|remove + ban| H
    P -->|"3 reports from different networks"| M
    H -.->|"a moderator restores it"| P
```

The page tells the author where their review stands: waiting, published, or not published.

## Architecture

```mermaid
flowchart LR
    U["Browser<br/>phone · tablet · desktop"] -->|HTTPS| APP["Flask app<br/>gunicorn on Railway"]
    APP --> PG[("PostgreSQL")]
    APP --> RD[("Redis<br/>rate limits")]
    MAC["Mac with Ollama<br/>moderator/ai_moderator.py"] -->|"polls the queue, sends verdicts"| APP
    CRON["Nightly job<br/>db-backup"] --> PG
    CRON --> BK[("Backup PostgreSQL<br/>7 dated snapshots")]
```

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Python 3.12, Flask, Flask-SQLAlchemy, Flask-Limiter, Flask-Compress, gunicorn |
| Data | PostgreSQL, Redis for rate limits |
| Frontend | HTML, CSS and vanilla JavaScript (ES modules), self-hosted fonts |
| Moderation | Ollama with `qwen3:14b`, a moderator script that uses only the Python standard library |
| Hosting | Railway (EU West), GitHub Actions for tests |

## Project structure

```
app.py              Flask app: pages, JSON API, security headers, rate limits, CLI commands
models.py           Database models: School, Professor, Review, Report, Ban, ProfileRequest
textcheck.py        Swear words in any alphabet and the English-only check
faculty.py          Keeps professors in line with data/faculty.json
backup.py           Dated snapshots into a backup database, and restore
seed.py             Schools and professors for an empty database
moved.html          "We moved" notice shown on old domains
moderator/          The local AI moderator and its macOS installer
public/             Static site: pages, style.css, css/, js/, img/, fonts/
tests/              pytest suite
docs/               Logos and screenshots
```

## Configuration

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Database URL. Defaults to a local SQLite file. |
| `RATELIMIT_STORAGE_URI` | Where rate limits live, for example a Redis URL. Defaults to in-process memory, which resets on restart. |
| `SECRET_KEY` | Signs the anonymous browser cookie and keys the stored browser and network codes. Set a long random value so they stay valid across restarts. |
| `ADMIN_TOKEN` | Turns on the moderation queue at `/admin.html`. Required for every admin action. |
| `MODERATOR_TOKEN` | Token for the AI moderator. It only works on the `/api/moderation/*` endpoints. |
| `SITE_URL` | Public origin for canonical links, link previews and the sitemap. |
| `REDIRECT_HOSTS` | Old domains, comma separated. Their pages show a "we moved" notice and forward to the same page on `SITE_URL`. |
| `TRUST_PROXY` | Set to `1` behind exactly one hosting proxy so the real client address is used. |
| `BACKUP_DATABASE_URL` | A second PostgreSQL for the nightly snapshots. |

## Deployment

- **Railway:** set the service's *Custom Start Command* to `gunicorn app:app --preload --workers 2 --threads 4 --bind 0.0.0.0:$PORT`. Railpack ignores the Procfile, and on its own it would start a dev server.
  - Add `TRUST_PROXY=1` as a service variable.
  - Link `DATABASE_URL` to a PostgreSQL service and `RATELIMIT_STORAGE_URI` to a Redis service.
  - Use `/healthz` as the healthcheck path.
- **Limits:**
  - **Per browser:** 40 reviews an hour and 100 a day, enough to review a whole semester in one sitting.
  - **Per network:** looser ceilings, because a campus shares one address.
  - **Per professor:** 20 reviews an hour stops a pile-on, and each browser can review a professor once a day.
- **Cookies:** `profscope_client` is signed, HttpOnly and anonymous, and is used for rate limits. `profscope_rules` remembers that the rules were accepted.
- **Maintenance:**
  - `flask --app app purge-personal-data` clears the email on a removal request once it is resolved, and the message 30 days later. The nightly job runs it too.
  - `flask --app app init-db` creates and seeds an empty database. The app also does this on start.

## Backups

A second PostgreSQL keeps a copy of the live data, refreshed every night.

1. In Railway, add a PostgreSQL service named `Postgres-backup`.
2. Add a service from this repository named `db-backup`:
   - *Custom Start Command*: `flask --app app backup-db`
   - *Cron Schedule*: `0 0 * * *`, restart policy *Never*
   - Variables: `DATABASE_URL=${{Postgres.DATABASE_URL}}` and `BACKUP_DATABASE_URL=${{Postgres-backup.DATABASE_URL}}`
3. Each run writes a dated snapshot and reads the source in one consistent transaction. The newest 7 complete snapshots are kept.

To restore, run `flask --app app restore-from-backup --yes` with the same variables. It upgrades the target schema first, then copies the newest complete snapshot.

## AI moderation

Written reviews are checked by an AI model that runs **on a Mac, not in the cloud**.

1. `moderator/ai_moderator.py` asks the site for reviews that are waiting (`GET /api/moderation/queue`).
2. A local [Ollama](https://ollama.com) model judges each review against the review rules.
3. The script sends back the verdict (`POST /api/moderation/reviews/<id>`).

Review text goes only from the site to that Mac.

- **ok:** the review is published. Harsh but honest criticism of the teaching stays.
- **remove:** the review is hidden, not deleted, and a moderator can restore it.
- **remove + ban:** the author's browser is also blocked. This is only for threats, hate, sexual harassment, personal data or obscene insults.

```bash
ollama pull qwen3:14b                       # once; Ollama must be running
bash moderator/install-macos.sh             # LaunchAgent: starts at login and keeps the Mac awake
nano ~/.config/ada-ratings/moderator.env    # paste MODERATOR_TOKEN= (the file is chmod 600)
python3 moderator/ai_moderator.py --status  # last successful poll and reviews waiting
bash moderator/uninstall-macos.sh           # stop and remove the agent
```

## Operations

Set up outside the code:

- **Uptime:** an uptime monitor on `/healthz`.
- **Errors:** error tracking.
- **Backups:** an occasional backup copy kept outside the hosting account.

## Security

Please report vulnerabilities privately; see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
