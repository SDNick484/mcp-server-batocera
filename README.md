# mcp-server-batocera

An [MCP](https://modelcontextprotocol.io) server for a **[Batocera](https://batocera.org)** retro-gaming
cabinet. It lets an MCP client such as Claude browse the game library, see what's playing, launch and
quit games, put messages on screen, and, while a RetroArch game runs, pause, save or load state, take
screenshots and reset.

The repo also includes **playtracker**, a small hook script for the cabinet that publishes what's being
played to MQTT with Home Assistant discovery, plus what the cabinet is doing (screensaver, menu, playing,
off) for automations. It doesn't log screensaver activity.

> **Status: early, partly tested on hardware.** Built from Batocera's EmulationStation and RetroArch sources
> and tested against a wire-level simulator; playtracker is also tested against a real Mosquitto broker.
> On a real cabinet (Batocera 43), every MCP tool has been checked: `doctor`, the library, launching and
> quitting, messages, RetroArch and dry run, and playtracker with Home Assistant (sessions, the short-session
> filter, broker outages, and ignoring the screensaver). playtracker's cabinet events (Screensaver, Activity,
> session start, Cabinet) aren't checked on hardware yet. See [HARDWARE_VALIDATION.md](https://github.com/SDNick484/mcp-server-batocera/blob/main/HARDWARE_VALIDATION.md) and the
> [verification table](#verification-status).

This is not an official Batocera project.

## How it works

```
MCP client ──stdio──▶ mcp-server-batocera ──HTTP :1234──▶ EmulationStation web API ─┐
                                          └──UDP :55355──▶ RetroArch (while a game runs) ├─ Batocera cabinet
Home Assistant ◀──MQTT :1883── playtracker.py ◀── EmulationStation event scripts ──────┘
```

- **EmulationStation web API** (TCP 1234) runs inside the frontend, so it keeps answering during a game.
  It covers the game library, the running game, launching, quitting and on-screen notifications.
- **RetroArch network commands** (UDP 55355) work only while a libretro core is running. They cover
  pause, save/load state, screenshots, reset and in-game messages.
- **playtracker** runs on the cabinet on every EmulationStation event and publishes to Home Assistant's
  Mosquitto broker. Nothing extra has to run on Batocera; it uses only Python's standard library.

## Remote access: stdio, or HTTP behind Cloudflare Access

There are two ways to run it:

- **stdio**: Claude Code or Claude Desktop launches it on a machine on the cabinet's LAN.
- **`serve --http`**: Streamable HTTP on `127.0.0.1:8717/batocera/mcp`, as a long-lived service (see
  [Service and Cloudflare](#service-and-cloudflare)). Published through a Cloudflare Tunnel with Cloudflare
  Access in front, it's one URL you add as a connector in Claude Code, Claude Desktop and the mobile app.

The HTTP transport is `remote.py`, shared byte for byte with the AV siblings (Onkyo, Shield TV, Harmony,
Sofabaton, webOS) through [mcp-server-shared](https://github.com/SDNick484/mcp-server-shared). The cabinet's
own APIs have **no authentication**: EmulationStation's web API and RetroArch's network commands trust
anything that can reach them. So the server is the gate, and it doesn't rely on Cloudflare's edge alone:

- **With Access configured, every request needs a valid Access assertion**, checked here: signature
  (Access's published keys), the application's audience tag, issuer, expiry, and `MCP_ALLOWED_EMAILS` if
  set. Anything else gets a plain 403, so a request that reaches the port from the LAN, around the tunnel,
  is refused too.
- **Without Access, it serves only the machine it runs on.** It won't listen on anything but loopback,
  won't start with a `--public-host`, and answers 403 to anything a tunnel or proxy forwarded.
  `--insecure-no-auth` turns that off for a short trusted-LAN test; don't run the service with it.
- **Never expose ports 1234 or 55355 themselves.** Only this server's port goes through the tunnel.

## Cabinet setup

1. **Turn on public web access.** By default the API only answers the cabinet itself. Go to *Main Menu >
   System Settings > Developer > Enable public web access*, then reboot.
2. **Optional, for the RetroArch tools:** SSH in (`root` / `linux`) and add this line to
   `/userdata/system/batocera.conf`. It takes effect on the next game launch.
   ```
   global.retroarch.network_cmd_enable=true
   ```
3. Give the cabinet a fixed IP (a DHCP reservation) and use the IP rather than `batocera.local`.

Neither the API nor RetroArch's port has authentication; anything on the LAN can already use them. Keep
them off the internet.

## Install the MCP server

```sh
python -m venv ~/.venvs/batocera && . ~/.venvs/batocera/bin/activate
pip install mcp-server-batocera
BATOCERA_URL=192.168.1.20 mcp-server-batocera doctor
```

From source instead (for the newest code, or to run the tests):

```sh
git clone https://github.com/SDNick484/mcp-server-batocera.git && cd mcp-server-batocera
python -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]" && pytest
```

`doctor` checks each layer between this machine and the cabinet (TCP, the API, the library, the
running game, RetroArch), and when one fails, says what it means and which
[HARDWARE_VALIDATION.md](https://github.com/SDNick484/mcp-server-batocera/blob/main/HARDWARE_VALIDATION.md) step covers it. It changes nothing. It ends with the
[assumptions](#verification-status) that hardware contradicted (listed; the code no longer relies on them) and a
count of those not yet confirmed; `doctor --verbose` lists those too, and `doctor --json` always includes
both lists.

```json
{ "mcpServers": { "batocera": {
    "command": "/path/to/mcp-server-batocera/.venv/bin/mcp-server-batocera",
    "env": { "BATOCERA_URL": "192.168.1.20" } } } }
```

For Claude Code: `claude mcp add batocera -e BATOCERA_URL=192.168.1.20 -- /path/to/.venv/bin/mcp-server-batocera`.

| Setting                   | Default                                | What it does                                   |
| ------------------------- | -------------------------------------- | ---------------------------------------------- |
| `BATOCERA_URL`            | `http://batocera.local:1234`           | EmulationStation's API; a bare host gets `:1234` |
| `BATOCERA_RETROARCH_PORT` | `55355`                                | RetroArch's network command port               |
| `BATOCERA_TIMEOUT`        | `10`                                   | Seconds to wait for the API (1-60)             |
| `BATOCERA_CONFIG_DIR`     | `$XDG_CONFIG_HOME/mcp-server-batocera` | Where an optional `config.json` lives (`url`, `retroarch_port`, `timeout_s`) |
| `BATOCERA_NAME`          | the cabinet's address                  | How results name the cabinet                   |
| `BATOCERA_DRY_RUN`        | off                                    | Read the cabinet, change nothing (`serve --dry-run`) |
| `BATOCERA_LOG_UNREDACTED` | off                                    | Show LAN addresses in logs (`--no-redact`); secrets stay hidden |
| `BATOCERA_DEBUG`          | off                                    | Debug logging (`--debug`)                       |

`config.json` takes `url`, `retroarch_port`, `timeout_s`, `name` and `dry_run`; environment variables win.

### Trying it without the cabinet

```sh
mcp-server-batocera simulate --write-config /tmp/sim     # a fake cabinet: EmulationStation over HTTP, RetroArch over UDP
export BATOCERA_CONFIG_DIR=/tmp/sim                      # in another terminal
mcp-server-batocera doctor
mcp-server-batocera call find_games query=mario          # one tool call, exactly as the model makes it
mcp-server-batocera call launch_game system=snes game_id=<id from the result above>
mcp-server-batocera call --dry-run quit_game             # reports what it would send
```

The simulator has a small library across a RetroArch system and a standalone one (GameCube), so both
paths are there to try. The tests use the same simulator.

### On Alpine (e.g. a Proxmox LXC)

`deploy/alpine/` installs it on an always-on Alpine machine on the cabinet's LAN, in the sibling
servers' `deploy/alpine/` layout so they can share an LXC: a venv in `/opt/mcp-server-batocera`, a
`mcp-batocera` system user, every setting in `/etc/mcp-server-batocera/env`, an OpenRC service
(`/etc/init.d/mcp-server-batocera`), and `mcp-server-batocera` on `PATH`, which runs as that user with
those settings, for `doctor` and `call` from a shell.

```sh
git clone https://github.com/SDNick484/mcp-server-batocera.git && cd mcp-server-batocera
sh deploy/alpine/install.sh                                # as root; re-run to upgrade
vim /etc/mcp-server-batocera/env                           # BATOCERA_URL=<the cabinet's IP>
mcp-server-batocera doctor
mcp-server-batocera call find_games query=mario
rc-update add mcp-server-batocera default && rc-service mcp-server-batocera start
```

A variable set in your shell beats the env file, so one-off overrides work as usual
(`BATOCERA_DRY_RUN=1 mcp-server-batocera call ...`).

**Both arcade servers at once.** `deploy/alpine/setup-arcade.sh` installs this server and
[mcp-server-pixelcade](https://github.com/SDNick484/mcp-server-pixelcade) from GitHub into
`/srv/src/`, points both at the cabinet, runs both doctors, then enables both services at boot and
restarts them (so a re-run's new code is the code that runs). Run it as root on the Alpine machine, or
from elsewhere through the Proxmox host:

```sh
ssh root@<proxmox host> "pct exec <container id> -- env ARCADE_HOST=<cabinet IP> sh -s" < deploy/alpine/setup-arcade.sh
```

`ARCADE_REF` picks a branch, tag or commit (default `main`), and `ARCADE_REF_BATOCERA` or
`ARCADE_REF_PIXELCADE` one server's ref instead; re-running updates the code and keeps the settings. CI runs `deploy/alpine/smoke-test.sh` in a stock `python:3.12-alpine` container: install,
upgrade, the test suite on musl, `doctor` and `call` through the command on `PATH` against the
simulator, the OpenRC service (as its user, an MCP call over HTTP, Access settings from the env file),
and `setup-arcade.sh` itself.

#### Deployed on every merge (optional)

`deploy/app.toml` is the manifest for [ha-deploy](https://github.com/SDNick484/ha-deploy)'s release
mode, which deploys every merge to `main` whose checks passed and puts the previous release back if
the new one does not come up reporting its commit on `/healthz`. It builds each commit as an
unprivileged user with `deploy/release/build.sh` (a venv and `run.sh`, nothing else), installs it as
`/opt/mcp-server-batocera/releases/<sha>`, and points `/opt/mcp-server-batocera/current` at it. The
OpenRC script and the command on `PATH` use `current` when it exists and the plain install otherwise,
so one host can move from `install.sh` to release mode without a reinstall: the settings in
`/etc/mcp-server-batocera/env` are never touched. On the deploy host, once:

```sh
# as root, after `sh deploy/alpine/install.sh` has been run at some point (user, settings, service)
vim /etc/ha-deploy/projects.conf      # this server's line: mode=release repo=... user=mcp-batocera health=...
rc-service ha-deploy reload
su -s /bin/sh deploy -c 'git -C /srv/mcp/mcp-server-batocera pull --ff-only'
su -s /bin/sh deploy -c 'ha-deploy adopt mcp-batocera --sha "$(git -C /srv/mcp/mcp-server-batocera rev-parse HEAD)"'
install -m 0755 /srv/mcp/mcp-server-batocera/deploy/alpine/mcp-server-batocera /usr/local/bin/   # the command on PATH
rc-update add mcp-server-batocera default
```

The CI `release` job (`deploy/release/rehearse.sh`) runs that adoption with the real deployer in an
`alpine:3.24` container, then a deploy of a second commit, and a deploy of a commit that cannot start,
which must end with the previous release running again.

### In a container (optional)

`deploy/docker/Dockerfile` builds a non-root image (user 10001) with an optional `config.json` in the `/data` volume:

```sh
docker build -f deploy/docker/Dockerfile -t mcp-server-batocera .
docker run -d --name batocera -p 127.0.0.1:8717:8717 -v batocera-data:/data \
  -e BATOCERA_URL=http://<cabinet ip>:1234 \
  -e MCP_HTTP_BIND=0.0.0.0 -e CF_ACCESS_TEAM_DOMAIN=<team>.cloudflareaccess.com -e CF_ACCESS_AUD=<aud tag> \
  mcp-server-batocera
docker run --rm -e BATOCERA_URL=http://<cabinet ip>:1234 mcp-server-batocera doctor
```

Inside the container the server has to listen on `0.0.0.0`, which it refuses without the Access settings.
The container needs TCP 1234 (EmulationStation) and UDP 55355 (RetroArch) to the cabinet, which must have
public web access on; nothing is discovered, so no `--network host`. `deploy/docker/docker-compose.yml` is the
same thing with host networking. CI builds the image and checks that it runs as non-root and that
`serve --http` answers `/healthz` (`deploy/docker/smoke-test.sh`).

### Service and Cloudflare

The service runs `/opt/mcp-server-batocera/run.sh serve --http` under `supervise-daemon` (restarted if it
exits) as `mcp-batocera`, logging to `/var/log/mcp-server-batocera/server.log`. Its settings are the
`MCP_HTTP_*`, `MCP_PUBLIC_HOSTS` and `CF_ACCESS_*` lines in `/etc/mcp-server-batocera/env`:

| Flag | Variable | Default |
| --- | --- | --- |
| `--bind` | `MCP_HTTP_BIND` | `127.0.0.1` |
| `--port` | `MCP_HTTP_PORT` | `8717` (the siblings use 8711 to 8716, Pixelcade 8718) |
| `--path` | `MCP_HTTP_PATH` | `/batocera/mcp` |
| `--public-host` | `MCP_PUBLIC_HOSTS` | none: only loopback Host headers pass |
| | `CF_ACCESS_TEAM_DOMAIN`, `CF_ACCESS_AUD` | none: serves only this machine |
| | `MCP_ALLOWED_EMAILS` | anyone Access lets in |
| | `MCP_ALLOWED_SERVICE_TOKENS` | none: no Access service token gets in (see [What each caller may do](#what-each-caller-may-do)) |
| | `MCP_AUTOMATION_TIERS` | `read,power-off`: what an admitted service token may call |

To use it as a connector, with cloudflared running on the same machine (keep the `127.0.0.1` bind):

1. **Tunnel route:** a public hostname, say `mcp.example.com`, path `batocera/*`, to
   `http://localhost:8717`. Several servers can share the hostname, one path each.
2. **Access application** (self-hosted) covering that hostname and path, with a policy for who may use it
   and Managed OAuth turned on, so Claude's connector can sign in through Access. Note its AUD tag.
3. **The env file:** `MCP_PUBLIC_HOSTS=mcp.example.com`, `CF_ACCESS_TEAM_DOMAIN=<team>.cloudflareaccess.com`,
   `CF_ACCESS_AUD=<the AUD tag>`, then `rc-service mcp-server-batocera restart`.
4. **The connector:** `https://mcp.example.com/batocera/mcp`.

`GET /healthz` and `GET /batocera/mcp/healthz` (the one a tunnel that routes only `batocera/*` reaches)
answer without auth, for monitoring, with the commit the install script stamped (`"commit"`, `"repo"`; from
`/opt/mcp-server-batocera/COMMIT`). From outside: `curl -s https://mcp.example.com/batocera/mcp/healthz`.
Details are in `src/batocera_mcp/remote.py`.

## Tools

All tools are prefixed with `batocera_` to eliminate namespace collisions when multiple MCP servers run concurrently in an agent's context. CLI commands support shorthand (e.g., `mcp-server-batocera call find_games query=mario`).

| Tool                         | What it does                                                                                  |
| ---------------------------- | --------------------------------------------------------------------------------------------- |
| `batocera_get_status`         | Reachable, EmulationStation version, the running game, busy (scraping/updating), RetroArch state |
| `batocera_list_systems`       | Systems with games (not collections or the picture viewer): counts, played, favorites, most played |
| `batocera_find_games`         | Search by name (punctuation-insensitive), filter by genre / players, list favorites / most played / most time / recent / random; pages with `offset` |
| `batocera_get_game`           | Description, developer, publisher, rating, players, play count and time                        |
| `batocera_launch_game`        | Start a game by system + id; refuses while another game runs; confirms it started             |
| `batocera_quit_game`          | Quit the running game (**destructive**: unsaved progress is lost)                             |
| `batocera_show_message`       | Over the game (RetroArch), or a frontend notification or popup                                |
| `batocera_reload_games`       | Rescan game lists after adding ROMs (rate-limited)                                             |
| `batocera_pause_game`         | Pause or resume (RetroArch)                                                                   |
| `batocera_save_state`         | Save to the current slot (RetroArch, rate-limited)                                             |
| `batocera_load_state`         | Load from the current slot (RetroArch, **destructive**, rate-limited)                          |
| `batocera_take_screenshot`    | Save a screenshot on the cabinet (RetroArch)                                                  |
| `batocera_reset_game`         | Reset the game (RetroArch, **destructive**, rate-limited)                                      |
| `batocera_adjust_volume`      | Volume up or down one step (0.5 dB), or toggle mute (RetroArch)                               |
| `batocera_change_save_slot`   | Next or previous save-state slot, used by `save_state` / `load_state` (RetroArch)              |

### What each caller may do, and the costly tools

Every tool has an authorization tier (`read`, `power-off`, `everyday` or `costly`; the tier is declared in
`server.py` with `@tier`, from `remote.py`). People may use all of them. An automated caller, an Access
service token, may use only the tiers in `MCP_AUTOMATION_TIERS` (default `read,power-off`; never `costly`)
and only if its client ID is in `MCP_ALLOWED_SERVICE_TOKENS`. The full rules are in
[mcp-server-shared](https://github.com/SDNick484/mcp-server-shared#what-each-caller-may-do).

Three tools are **costly**: they lose unsaved progress, so each asks the person to confirm in a prompt the
model can't answer, then runs once:

- `batocera_quit_game`: "Quit the running game? Anything not saved in it is lost."
- `batocera_load_state`: "Load the saved state? Progress since the last save in the current slot is lost."
- `batocera_reset_game`: "Reset the running game? It restarts from the beginning and anything not saved is lost."

If the app can't show the prompt, or the answer is anything but an explicit yes, the call is refused and
nothing happens. In practice that means these three work from Claude Code (and from
`mcp-server-batocera call`, which asks on the terminal), until other apps show confirmation prompts. Saving
a state (`batocera_save_state`) overwrites the current slot but is routine, so it is `everyday` and asks
nothing; there is no reboot or shutdown tool.

Play counts and play time come from EmulationStation itself (it records them in its game lists), so
"what have we played most?" works without Home Assistant.

Every tool that changes something returns the same structured result as the sibling servers:

```json
{ "cabinet": "Game Room", "outcome": "done", "detail": "Launched Galaga (mame).",
  "sent": ["POST /launch /userdata/roms/mame/galaga.zip"], "warnings": [] }
```

`outcome` is `done`, `unchanged` (already the case, so nothing was sent) or `dry_run`; `sent` is what
went to the cabinet, or in a dry run what would have. Failures are MCP error results with a message
saying what to fix.

## Safety design

- **Games are an allow-list.** `launch_game` takes a system and EmulationStation's game id. The server
  looks the id up in EmulationStation's own list and sends that entry's path; the model never supplies a
  path.
- **Endpoints that change the system aren't reachable:** `/quit`, `/restart`, `/addgames`,
  `/removegames`, metadata and media uploads, `/input` (simulated key presses) and `/storage/event`.
- **One game at a time, on purpose.** `launch_game` won't replace a running game; quitting is a separate
  tool that asks the person to confirm (and is marked destructive, so MCP clients ask too) before ending
  someone's game.
- **Rate limits against runaway loops.** `launch_game` and `quit_game` share a budget of 3 (one more every
  5 s), and `reload_games` has its own of 2 (one more every 20 s). Past that, a call is refused with how long
  to wait. Dry runs and calls that change nothing (already running, nothing to quit) don't count.
- **RetroArch gets constants only** (`PAUSE_TOGGLE`, `SAVE_STATE`, `LOAD_STATE`, `SCREENSHOT`, `RESET`),
  plus `SHOW_MSG` with validated single-line text.
- Every tool has a title and MCP annotations. Errors say what to do ("turn on public web access",
  "add `global.retroarch.network_cmd_enable=true`"), and logs go to stderr.
- **Over HTTP, the server is the gate** (the cabinet's APIs have none): Access assertions are checked on
  every request, and without Access it serves only its own machine. See
  [Remote access](#remote-access-stdio-or-http-behind-cloudflare-access).

## Play tracking in Home Assistant (playtracker)

### What gets logged, and what doesn't

Batocera's screensaver (dim, black, random video, slideshow, suspend) **never starts a game**. The
random-video and slideshow screensavers *select* games to show their videos, which fires EmulationStation's
`game-selected` event. (A Pixelcade marquee doesn't follow those: Pixelcade's own screensaver hook locks
it in attract mode until the screensaver ends.) playtracker only logs `game-start`/`game-end`, which fire
only when a game actually launches.

Two filters on top of that:
- **Screensaver launches.** With *Screensaver controls* on, pressing START on a screensaver video
  launches that game. playtracker recognizes this case: the launched game is the one the screensaver was
  showing for at least a second, and the screensaver was active within the last 10 seconds. With
  `IGNORE_SCREENSAVER_LAUNCHES=yes` (the default) it logs nothing for that session. The one-second rule is
  for launches through this server: newer EmulationStation fires `game-selected` for the launched game
  right before `game-start`, which would otherwise look like START on a video (`B-PT-API-SELECTED`). The
  price is that START pressed in a video's first second is logged as a normal session.
- **Short sessions.** Sessions under `MIN_SESSION_SECONDS` (default 60) aren't logged.

### Install

1. In Home Assistant, create a user for the cabinet (*Settings > People > Users*, e.g. `batocera`). The
   Mosquitto add-on accepts Home Assistant users.
2. Copy the files to the cabinet, from a clone of this repository (the PyPI package is the MCP server
   only; playtracker runs on the cabinet and isn't part of it):
   ```sh
   scp playtracker/playtracker.py root@192.168.1.20:/userdata/system/configs/emulationstation/scripts/
   scp playtracker/playtracker.conf.example root@192.168.1.20:/userdata/system/configs/playtracker.conf
   ssh root@192.168.1.20 'chmod +x /userdata/system/configs/emulationstation/scripts/playtracker.py;
                          chmod 600 /userdata/system/configs/playtracker.conf'
   ```
3. Edit `playtracker.conf` (broker host, user, password, device name), then restart EmulationStation or
   reboot. A device named after `DEVICE_NAME` (*Batocera* unless you change it) appears in Home
   Assistant under MQTT.

Scripts directly in `.../emulationstation/scripts/` get every event, with the event name first. This
doesn't interfere with Pixelcade's per-event scripts in the subfolders. To debug, read
`/tmp/playtracker/playtracker.log` on the cabinet.

### Entities

Home Assistant names the entities after the device, so with the default `DEVICE_NAME=Batocera` they
come out as below. Rename the device and they follow: `DEVICE_NAME=Game Room Arcade` gives
`sensor.game_room_arcade_now_playing`, and so on. Check the device page for the exact IDs.

| Entity                                  | State                  | Attributes                                           |
| --------------------------------------- | ---------------------- | ---------------------------------------------------- |
| `sensor.batocera_now_playing`           | game name, or `Idle`   | system, rom, started, source                         |
| `binary_sensor.batocera_playing`        | on while a game runs   |                                                      |
| `sensor.batocera_now_playing_system`    | system name            |                                                      |
| `sensor.batocera_last_session`          | last game played       | system, rom, started, ended, duration_s              |
| `sensor.batocera_last_session_length`   | minutes                |                                                      |
| `event.batocera_game_session`           | `session_start`, `session_end` | game, system, rom, source, started (+ ended, duration_s at the end) |
| `binary_sensor.batocera_screensaver`    | on while the screensaver runs | type (dim, black, random video, slideshow, suspend) |
| `sensor.batocera_activity`              | `menu`, `screensaver`, `playing`, `off` |                                    |
| `event.batocera_cabinet`                | `start`, `wake`, `sleep`, `quit`, `reboot`, `shutdown` | at          |
| availability                            | `batocera/<id>/status` | online on start and wake, offline on quit, reboot, shutdown |

Each logged session is one `session_end` event, so it shows up in the logbook, history and automations.
`session_start` fires as a logged game starts (not for ignored screensaver launches).

**For automations** (lights when a game starts or the screensaver kicks in), use *Activity*. It describes
what's on screen rather than what's logged: a game launched from the screensaver reads `playing` even when
it isn't logged. It has no availability topic, so it shows `off` after a quit, reboot or shutdown instead of
*unavailable*. When START on a screensaver video launches a game, *Activity* can pass through `menu` for a
moment on its way to `playing` (EmulationStation's two events race), so give such triggers a `for:` of a
couple of seconds. EmulationStation's `sleep` and `wake` are its idle sleep during a dim or black screensaver,
not a system suspend, so the cabinet stays online through them, and a reboot or shutdown is one *Cabinet*
event, not a `quit` as well.

Daily play time:

```yaml
sensor:
  - platform: history_stats
    name: Arcade play time today
    entity_id: binary_sensor.batocera_playing
    state: "on"
    type: time
    start: "{{ today_at() }}"
    end: "{{ now() }}"
```

If the broker is unreachable (Home Assistant restarting, say), messages are queued in `/tmp/playtracker`
and sent with the next event: the latest value of each entity, and logged sessions. Other events
(`session_start`, *Cabinet*) are dropped, because a late one would run its automation at the wrong time: a
shutdown event would arrive at the next boot. `/tmp` is a tmpfs, emptied by any restart. If the cabinet loses power, `status` stays
`online` until it next boots, because the script doesn't keep a connection open for an MQTT last will.

## Verification status

Every Batocera behavior the code relies on is listed in `src/batocera_mcp/assumptions.py`, with its
source and how sure we are; the code cites each id where it depends on it, and
[HARDWARE_VALIDATION.md](https://github.com/SDNick484/mcp-server-batocera/blob/main/HARDWARE_VALIDATION.md) has the step that confirms it. *high* means read
directly in the code that implements it; *medium* means read in source but dependent on settings,
timing or versions; *low* means our own guess. Hardware results are from Batocera 43 (2026-10-21 to 2026-10-24); every assumption except `B-PT-LIFECYCLE`, `B-PT-API-SELECTED`, and `B-RA-AUDIO-SLOT` is confirmed.

| Assumption | Confidence | Status |
|---|---|---|
| `B-ES-PUBLIC-ACCESS` | high | hardware-verified |
| `B-ES-DURING-GAME` | medium | hardware-verified |
| `B-ES-RUNNINGGAME` | high | hardware-verified |
| `B-ES-LAUNCH` | high | hardware-verified |
| `B-ES-EMUKILL` | medium | hardware-verified |
| `B-ES-GAME-ID` | high | hardware-verified |
| `B-ES-METADATA` | high | hardware-verified |
| `B-ES-SYSTEMS` | high | hardware-verified |
| `B-ES-THREADS` | high | hardware-verified |
| `B-ES-MESSAGES` | medium | hardware-verified |
| `B-RA-ENABLE` | medium | hardware-verified |
| `B-RA-STATUS` | medium | hardware-verified |
| `B-RA-COMMANDS` | medium | hardware-verified |
| `B-RA-AUDIO-SLOT` | medium | simulator-only |
| `B-PT-SCRIPTS` | high | hardware-verified |
| `B-PT-GAME-ARGS` | high | hardware-verified |
| `B-PT-SCREENSAVER` | high | hardware-verified |
| `B-PT-SCREENSAVER-START` | medium | hardware-verified |
| `B-PT-API-SELECTED` | medium | simulator-only |
| `B-PT-TMP` | medium | hardware-verified |
| `B-PT-LIFECYCLE` | high | simulator-only |
| `B-PT-HA-MQTT` | high | hardware-verified |

## Not yet included

- Fixed-command SSH tools (CPU temperature, disk space, restart EmulationStation). These need SSH
  credentials, so they'd be opt-in.
- Adding ROMs (`/addgames`), or editing metadata and media.
- Choosing the save-state slot. RetroArch's network commands only step it up or down.

## Development

```sh
pip install -e ".[dev]"
pytest              # tools via an in-process MCP client against the simulator, faults, CLI, playtracker, stdio, HTTP + Access
ruff check . && ruff format --check .
mypy                # strict, src/ and playtracker/
```

## License

MIT. See [LICENSE](https://github.com/SDNick484/mcp-server-batocera/blob/main/LICENSE).
