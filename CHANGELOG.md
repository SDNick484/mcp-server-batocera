# Changelog

## [Unreleased]

### Added

- CI `audit` job: pip-audit scans the runtime dependencies for known vulnerabilities on every push, PR, and weekly run.
- `deploy/docker/Dockerfile` now uses the `ENTRYPOINT` plus `CMD ["serve", "--http"]` form (so `--version` and `doctor` run in the container), keeps `config.json` in a `/data` volume, and has a health check; new `.dockerignore`, and a CI `docker` job that builds it and checks it serves (`smoke-test.sh`).
- `batocera_find_games` explains an empty page in a `note` field (what was searched, what to try next) instead of returning a bare empty list.
- `GET /batocera/mcp/healthz`, the health check under the MCP path (the only one a tunnel routing `batocera/*` reaches), and both health routes report the installed `commit` and `repo` from `/opt/mcp-server-batocera/COMMIT`, which `deploy/alpine/install.sh` now writes (pinning the default source to `main`'s current commit first). `remote.py` and the new `deploy/alpine/commit.sh` synced from mcp-server-shared a48209b.
- Every tool now has an authorization tier (`read`, `power-off`, `everyday` or `costly`), from the shared `remote.py`. The costly tools, `batocera_quit_game`, `batocera_load_state` and `batocera_reset_game`, ask the person to confirm before they run, and refuse where the app can't show the prompt or the answer isn't an explicit yes. `mcp-server-batocera call` asks on the terminal.
- `MCP_ALLOWED_SERVICE_TOKENS` and `MCP_AUTOMATION_TIERS` settings (README, `deploy/alpine/env.example`).

### Changed

- A Cloudflare Access service token now gets 403 unless its client ID is in `MCP_ALLOWED_SERVICE_TOKENS`, and an automated caller may use only the tiers in `MCP_AUTOMATION_TIERS` (default `read,power-off`; never `costly`). Deployments that use a service token must set the variable.

## [0.1.0]

First release on PyPI.

### Added

- MCP server for a Batocera cabinet through EmulationStation's web API and RetroArch network commands: status, systems, game search and launch, quit, pause, save and load state, screenshots, on-screen messages, volume and save slots.
- CLI: `serve` (stdio, or `--http` behind Cloudflare Access), `doctor`, `call` and `simulate` (a wire-level fake cabinet, no hardware needed).
- `deploy/alpine/`: OpenRC service, install script and `setup-arcade.sh`.
- `playtracker/` (in the repository, not the package): a hook script for the cabinet that publishes play sessions to Home Assistant over MQTT.
