# APRSBox (fluoroom fork)

APRSBox is a lightweight APRS operations application for Raspberry Pi and Linux systems with a native deployment model. The repository contains two FastAPI applications:

- `app.main`: the web GUI
- `app.core_main`: the APRS runtime process responsible for traffic monitoring, outbound queue processing, and periodic schedulers

The project is no longer "GUI only". It already includes a working SQLite-backed configuration model, authenticated GUI, APRS runtime services, Packet Routing flows, APRS-IS uplink runtime, and native installation scripts for OpenRC and systemd hosts.

> **Fork notice**
>
> This repository is the [`fluoroom/APRSBox`](https://github.com/fluoroom/APRSBox)
> fork of [`SQ9MDD/APRSBox`](https://github.com/SQ9MDD/APRSBox). It tracks upstream
> `main` and adds the experimental multi-station, multi-APRS-IS, messaging and map
> features described below. Upstream remains the reference for stable releases.
>
> If you are upgrading an existing installation, read
> [Fork Status and Upgrade Notes](#fork-status-and-upgrade-notes) first.

<img width="1600" alt="APRSBox map with APRS path tracing and station markers" src="screenshots/map-path.png" />

## Fork Features

- **Multi-station identities** — define several stations, each with its own callsign/SSID, position and symbol, beacon and status schedule, sidebar entry and Packet Routing identity. An existing single-station configuration is migrated to a `Primary` station on first start.
- **Multiple APRS-IS connections** — each APRSIS interface owns its server, port, login, passcode, receive filter, runtime state and TX/drop counters. Leaving the receive filter empty makes that interface upload-only.
- **Station-aware Packet Routing** — a `tx_aprsis` target selects a named APRS-IS connection, and a Local TX source can match every TNC (`local_tx`) or one TNC by name.
- **Map tools** — persistent advanced filters (time window, tail window, callsign, path, max hops) and path tracing drawn from APRS packet paths.
- **Per-station messages** — separate inboxes, conversations and unread counters for each station.
- **Backups and migration** — station data is included in configuration backups, and v1 backups can be imported (see the current limitations below).
- **Runtime reliability** — the core process reloads Packet Routing configuration on interface and flow changes, and the outbound worker survives transient errors instead of stopping.

## Screenshots

| | |
| --- | --- |
| [![Traffic monitor with per-interface APRS-IS status](screenshots/traffic.png)](screenshots/traffic.png) | [![Multiple station identities](screenshots/my-stations.png)](screenshots/my-stations.png) |
| [![Per-station beacon and status configuration](screenshots/station-detail.png)](screenshots/station-detail.png) | [![APRS-IS interface with station assignment](screenshots/interfaces-aprsis.png)](screenshots/interfaces-aprsis.png) |
| [![Per-station message inbox](screenshots/messages.png)](screenshots/messages.png) | [![Map advanced filters](screenshots/map-filters.png)](screenshots/map-filters.png) |
| [![Packet Routing flows](screenshots/packet-routing.png)](screenshots/packet-routing.png) | [![Station-aware Local TX flow](screenshots/packet-routing-flow.png)](screenshots/packet-routing-flow.png) |

## Fork Status and Upgrade Notes

This fork is a development snapshot, not an upstream release. The schema and UI are still changing, and some parts are intentionally incomplete:

- **Upgrading from upstream:** the first start creates a `Primary` station from the existing single-station settings. Before enabling beacon TX, open **Settings → My Stations** and confirm the station's interface/TNC assignment. APRS-IS credentials are now stored per interface; verify them under **Settings → Interfaces** as well.
- **Objects, items and bulletins:** the station selector is present in the form, but per-station targeting is not yet persisted by the current write path.
- **Legacy single-station views:** the dashboard, map default view, WX, notifications distance and own alerts still read the legacy `My Station` row. Editing a station under **My Stations** does not synchronize that row yet.
- **Backups:** v1 configuration import is supported, but APRS-IS server/login/passcode may need to be re-entered after a restore. Older v2 backups produced by upstream are not accepted yet.
- **Station routing changes:** editing a station does not yet trigger the core routing reload used by interface and Packet Routing edits. Restart the core service after station identity changes if Packet Routing behaves stale.


## Run Docker Container

This fork is not published as a prebuilt Docker image. Build it from the fork checkout:

```bash
git clone https://github.com/fluoroom/APRSBox.git
cd APRSBox
docker build -t aprsbox:fork .
docker run -d \
  --name aprsbox \
  --restart unless-stopped \
  -p 8000:8000 \
  -v aprsbox_data:/opt/aprsbox/data \
  -v aprsbox_logs:/opt/aprsbox/logs \
  aprsbox:fork
```

Open the web interface: http://127.0.0.1:8000

Docker installation detected. In-app system actions are disabled. Update APRSBox by rebuilding the image and recreating the container with the same volumes. Restart or stop APRSBox using Docker commands.

Example update flow:

```bash
git pull
docker build -t aprsbox:fork .
docker stop aprsbox
docker rm aprsbox
docker run -d \
  --name aprsbox \
  --restart unless-stopped \
  -p 8000:8000 \
  -v aprsbox_data:/opt/aprsbox/data \
  -v aprsbox_logs:/opt/aprsbox/logs \
  aprsbox:fork
```


## Fast Install

If you want to install APRSBox on a target Linux machine, the fastest path is a single installer command.

- run one command
- the script installs packages, creates the Python environment, initializes the database, installs services, and starts the app

**Installer-supported targets**

- Alpine Linux
- Debian, Raspberry Pi OS / Raspbian, and Debian-like systems exposing `ID_LIKE=debian`

**Alpine Linux** (run as root):

```bash
curl -fsSL https://raw.githubusercontent.com/fluoroom/APRSBox/main/scripts/install.sh | \
  env APRSBOX_GIT_URL=https://github.com/fluoroom/APRSBox.git APRSBOX_GIT_BRANCH=main sh
```

The Alpine installer uses BusyBox user-management tools and Alpine's preferred `doas`, so it does not require the `shadow` or `sudo` packages.

**Raspberry Pi OS / Debian / Debian-like** (use `sudo`):

```bash
curl -fsSL https://raw.githubusercontent.com/fluoroom/APRSBox/main/scripts/install.sh | \
  sudo env APRSBOX_GIT_URL=https://github.com/fluoroom/APRSBox.git APRSBOX_GIT_BRANCH=main sh
```

**After installation**

- web GUI: `http://<host>:8000/login`
- default login: `admin`
- default password: `aprs` — created by the installer; change it immediately after the first login
- the installer clones this fork (`fluoroom/APRSBox`, branch `main`), so the fork features are included

## APRS Runtime Scope

Current behavior in this fork:

- RX:
  - connects to enabled TCP or serial KISS TNC interfaces
  - connects to every enabled APRS-IS interface, each with its own login and receive filter
  - reads KISS and APRS-IS lines
  - decodes AX.25 UI frames to TNC2 when possible
  - stores frames in SQLite
  - updates heard-station views, band condition processing, and APRS message ingestion
- TX:
  - queues outbound jobs in SQLite
  - processes jobs from the core worker
  - supports `beacon`, `status`, `object`, APRS messages (`direct`, `query`, `ack`), bulletins / announcements, WX, and DIGI TX jobs
  - supports per-station identities and station-scoped outbound interfaces
  - builds TNC2 lines and wraps them into KISS frames
  - sends them via active monitor connection (with direct transport fallback)
- Packet Routing (DIGI Flows):
  - sources are `receiver_rf`, `receiver_aprsis` and `receiver_local_tx`
  - a Local TX source can match every TNC (`local_tx`) or one TNC by name
  - supports filters (`dupe`, `path`, `strict`, `direct_only`, `digi`, `callsign`, `packet_type`, `icon`, `distance`)
  - supports targets `tx_rf`, `tx_aprsis` (a named APRS-IS connection), `action_log`, `action_drop`
- APRS-IS uplink:
  - one connection per enabled APRSIS interface, configured under **Settings → Interfaces**
  - managed automatically from enabled Packet Routing flows with a `tx_aprsis` target
  - an empty receive filter makes the interface upload-only
  - includes strict guard for blocked path tokens and malformed third-party frames
  - provides per-connection runtime diagnostics and counters in the GUI
- Scheduling:
  - per-station beacon scheduler
  - per-station APRS Status scheduler
  - object scheduler with jitter spacing between object transmissions
  - bulletin / announcement scheduler with jitter spacing between message transmissions
  - WX scheduler

Important current limitations:

- Runtime transport supports `TCP` modem definitions with `host:port` and `SERIALL` modem definitions with `device_path` plus `baud_rate`.
- Objects, items and bulletins do not yet persist per-station targeting from the GUI.
- Dashboard, map defaults, WX, notifications distance and own alerts still use the legacy `My Station` row.
- See [Fork Status and Upgrade Notes](#fork-status-and-upgrade-notes) for upgrade caveats.

---

# APRSBox PL

APRSBox to lekka aplikacja APRS dla Raspberry Pi i systemów Linux z natywnym modelem instalacji. Repozytorium zawiera dwie aplikacje FastAPI:

- `app.main`: web GUI
- `app.core_main`: proces runtime odpowiedzialny za monitoring ruchu, kolejkę outbound i schedulery okresowe

Projekt nie jest już wyłącznie szkieletem GUI. W repo są działające elementy runtime APRS: RX/TX KISS, kolejka outbound w SQLite, Packet Routing (DIGI Flows), uplink APRS-IS, wiadomości APRS oraz schedulery beacon/status/object/bulletin/WX.

> **Uwaga:** to repozytorium jest forkiem [`fluoroom/APRSBox`](https://github.com/fluoroom/APRSBox).
> Dodatki względem upstreamu opisuje sekcja [Fork Features](#fork-features), a ograniczenia
> i uwagi dotyczące aktualizacji — [Fork Status and Upgrade Notes](#fork-status-and-upgrade-notes).
> Fork jest eksperymentalny; upstream pozostaje źródłem stabilnych wydań.

## Szybka instalacja

Najprostszy przekaz dla mniej zaawansowanego użytkownika jest taki:

- uruchamiasz jedno polecenie
- skrypt robi resztę sam

To znaczy:

- instaluje wymagane pakiety systemowe
- tworzy virtualenv Pythona
- kopiuje aplikację do `/opt/aprsbox/app`
- inicjalizuje bazę SQLite
- zakłada konto admin
- instaluje serwisy `aprsbox-web` i `aprsbox-core`
- uruchamia aplikację i sprawdza health check

Alpine Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/fluoroom/APRSBox/main/scripts/install.sh | \
  env APRSBOX_GIT_URL=https://github.com/fluoroom/APRSBox.git APRSBOX_GIT_BRANCH=main sh
```

Instalator dla Alpine używa narzędzi BusyBox do zarządzania użytkownikami oraz zalecanego w Alpine `doas`, dlatego nie wymaga pakietów `shadow` ani `sudo`.

Raspberry Pi OS / Debian:

```bash
curl -fsSL https://raw.githubusercontent.com/fluoroom/APRSBox/main/scripts/install.sh | \
  sudo env APRSBOX_GIT_URL=https://github.com/fluoroom/APRSBox.git APRSBOX_GIT_BRANCH=main sh
```

Po instalacji:

- panel WWW: `http://<host>:8000/login`
- domyślny login: `admin`
- domyślne hasło: `aprs` — konto zakłada instalator; zmień hasło zaraz po pierwszym logowaniu
- instalator pobiera ten fork (`fluoroom/APRSBox`, gałąź `main`), więc zawiera opisane wyżej funkcje
