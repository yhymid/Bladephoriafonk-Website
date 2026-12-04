# CLAUDE.md (Bladephoriafonk website)

## Project
Website of the Bladephoriafonk community: one Rust (axum) program in `backend/` (crate `bladephoria-web`, Rust 2024, MSRV 1.88) serves the static pages, profiles, media and the `/auth/*` API (Discord login, changelog, profiles). Frontend is plain HTML/CSS/JS in the repo root. PUBLIC repo yhymid/Bladephoriafonk-Website.

## Build, test, lint (run from `backend/`)
- `cargo fmt --all --check`
- `cargo clippy --locked --all-targets -- -D warnings`
- `cargo test --locked` (unit tests + `tests/e2e.rs` against a mock Discord). Refresh fixtures: `BLADEPHORIA_UPDATE_SNAPSHOTS=1 cargo test`
- `python3 ../scripts/check-links.py` (links between Markdown files)
- CI (`.github/workflows/ci.yml`) runs fmt, clippy, tests, MSRV check, link check and builds the release artifact `bladephoria-web-linux`. Keep it green.
- Local build dir: set `CARGO_TARGET_DIR` outside the repo (e.g. a cache dir). A binary built on a rolling distro will NOT run on the server (glibc); production uses the CI artifact.

## Run locally
- `cp oauth/.env.example oauth/.env` (fill in locally; never commit it). The template holds PRODUCTION values (secure cookie, production OAuth callback, data files under /var/lib), and env vars override the file, so always run locally with overrides, from `backend/`:
  `SITE_ROOT=.. PORT=8080 BASE_URL=http://127.0.0.1:8080 COOKIE_SECURE=false DISCORD_REDIRECT_URI=http://127.0.0.1:8080/auth/discord/callback PROFILE_ROOT=<local dir> PROFILE_SOURCE_ROOT=<local dir> PROFILE_TEMPLATE_FILE=<local file> PROFILE_DB_FILE=<local file> CHANGELOG_DB_FILE=<local file> cargo run --release -- --env-file ../oauth/.env`
- Config check without starting: same env overrides + `--check-config`.
- Real Discord login locally needs `http://127.0.0.1:8080/auth/discord/callback` registered in the Discord Developer Portal.

## Branches and flow
- Work on `rust-rewrite`. ONE COMMIT PER CHANGE, pushed right away. `main` is only fast-forwarded when the owner says so; no tags or releases unless told.
- Push: `git -c credential.helper= -c credential.helper='!gh auth git-credential' push`. Never push to any other remote.

## Deploy
- Only on the owner's explicit "wdrażaj". Command: `deploy/deploy.sh` (waits for CI of HEAD, uses the CI binary, checks config with the new binary, backs up, allow-list upload, restart only if the binary changed, `/health` check with rollback). `BPF_BUILD=vps` builds on the server instead. Details: `deploy/DEPLOY.md`.
- The commit must be pushed and CI green before deploying. Test deploy-script changes on a fake site dir first, never straight on production.
- Take a backup before any production swap (the script does this); ask before deleting any user data or backups.
- Server access, paths and unit names are in `CLAUDE.local.md` (private).

## Rules
- Reply to the owner in Polish; code, commits and repo docs in English. Docs are EN+PL pairs (`README.md`/`README.pl.md`, `deploy/DEPLOY.md`/`DEPLOY.pl.md`): change both.
- Verify, do not guess; state verified vs unverified. Never print or commit secrets (`oauth/.env`, tokens, client secret).
- Do not touch the Minecraft server or other bots/services on the same host; this project is the website only.
- Commit/merge only the user's noreply identity; trailer per the session attribution reminder. Older commits are authored "OpenAI Codex".
- Plain JS frontend stays (no WASM). No Open Graph. `assets/` (modpack uploads) is git-ignored and never in the repo.
- Any new writable path for the service needs a systemd drop-in update (service is hardened).

## Gotchas
- `pkill -f`/`pgrep -f` with a pattern from your own command matches your own shell.
- Static musl binary was rejected (1.5-2.8x slower per request); CI builds glibc on Ubuntu 24.04.
- Real Discord login on production is not verified end-to-end by Claude; the owner confirms.
- Diagnostics (daily summaries on the server) are the first place to look when slowness/errors are reported.

## Pointers
Docs: README.md, deploy/DEPLOY.md, CHANGELOG.md, oauth/.env.example, scripts/admin-tunnel.sh (read-only admin panel over SSH tunnel).
Claude memory: bladephoria-website-project, vps-minecraft-servers (context only), feedback-working-style.
