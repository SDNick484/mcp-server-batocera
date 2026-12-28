# Changelog

## [Unreleased]

### Changed

- The minimum `mcp` is now 2.4 (was 2.3), the release the tests run on, so an upgrade of an existing install moves to it. The minimum PyJWT is now 2.15 (was 2.10): older versions can raise a `RecursionError` in the key lookup of the Cloudflare Access check (GHSA-42vr-xj54-vc7v).

## [0.2.0] - 2026-12-22

### Added

- Continuous deployment with [ha-deploy](https://github.com/SDNick484/ha-deploy)'s release mode: `deploy/app.toml` (the manifest), `deploy/release/build.sh` (an unprivileged build of one release), and a CI `release` job that rehearses an adopt, a deploy, and a rollback (`deploy/release/rehearse.sh`)
- CI `audit` job: pip-audit scans the runtime dependencies for known vulnerabilities on every push, PR, and weekly run.
- `deploy/docker/Dockerfile` now uses the `ENTRYPOINT` plus `CMD ["serve", "--http"]` form (so `--version` and `doctor` run in the container), keeps `config.json` in a `/data` volume, and has a health check; new `.dockerignore`, and a CI `docker` job that builds it and checks it serves (`smoke-test.sh`).
- `batocera_find_games` explains an empty page in a `note` field (what was searched, what to try next) instead of returning a bare empty list.
- `GET /batocera/mcp/healthz`, the health check under the MCP path (the only one a tunnel routing `batocera/*` reaches), and both health routes report the installed `commit` and `repo` from `/opt/mcp-server-batocera/COMMIT`, which `deploy/alpine/install.sh` now writes (pinning the default source to `main`'s current commit first). `remote.py` and the new `deploy/alpine/commit.sh` synced from mcp-server-shared a48209b.
- Every tool now has an authorization tier (`read`, `power-off`, `everyday` or `costly`), from the shared `remote.py`. The costly tools, `batocera_quit_game`, `batocera_load_state` and `batocera_reset_game`, ask the person to confirm before they run, and refuse where the app can't show the prompt or the answer isn't an explicit yes. `mcp-server-batocera call` asks on the terminal.
- `MCP_ALLOWED_SERVICE_TOKENS` and `MCP_AUTOMATION_TIERS` settings (README, `deploy/alpine/env.example`).

### Changed

- playtracker no longer drops a game launched through the server while a screensaver video is showing, on EmulationStation versions whose `/launch` fires `game-selected` for the launched game (expected in Batocera 45; Batocera 43 and 44 don't). A `game-selected` less than 1 second old at `game-start` (`SCREENSAVER_MIN_SHOWN_S`) no longer counts as the screensaver's game, so START pressed in a video's first second is now logged as a normal session. The new assumption `B-PT-API-SELECTED` is simulator-only until HARDWARE_VALIDATION.md step 9.4 runs. Copy the new `playtracker.py` to the cabinet to get it.
- The Alpine service and the command on `PATH` start the server with `python -m batocera_mcp` from the venv beside `run.sh`, and use `/opt/mcp-server-batocera/current` when it exists (release mode). A plain `install.sh` install behaves as before, and `setup-arcade.sh` is unchanged.
- A Cloudflare Access service token now gets 403 unless its client ID is in `MCP_ALLOWED_SERVICE_TOKENS`, and an automated caller may use only the tiers in `MCP_AUTOMATION_TIERS` (default `read,power-off`; never `costly`). Deployments that use a service token must set the variable.
- `tools/list` is about 20% smaller: input schemas lose generated titles, and descriptions lose their wrapper tags and hard line wraps. The arguments each tool accepts are unchanged.

### Fixed

- `python -m batocera_mcp.probe` could report too large a thread pool when its connections overflowed the server's listen backlog; it now spaces them out.
- Log redaction takes linear time on hostile input, and a log entry is cut at 8192 characters without leaving part of a secret at the cut (`logsafe.py`, synced from mcp-server-shared).

## [0.1.0]

First release on PyPI.

### Added

- MCP server for a Batocera cabinet through EmulationStation's web API and RetroArch network commands: status, systems, game search and launch, quit, pause, save and load state, screenshots, on-screen messages, volume and save slots.
- CLI: `serve` (stdio, or `--http` behind Cloudflare Access), `doctor`, `call` and `simulate` (a wire-level fake cabinet, no hardware needed).
- `deploy/alpine/`: OpenRC service, install script and `setup-arcade.sh`.
- `playtracker/` (in the repository, not the package): a hook script for the cabinet that publishes play sessions to Home Assistant over MQTT.
