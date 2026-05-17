# CLAUDE.md — HtStation

## What This Is

HtStation is a Node.js base-station daemon for amateur (HAM) radio. It pairs to a supported handheld radio over Bluetooth and runs automated services: a packet BBS, a local WinLink server, an echo server, APRS send/receive, and a browser-based web dashboard. It also integrates with Home Assistant via MQTT.

An **amateur radio license is required** to transmit. This software is tested on Raspberry Pi.

**Supported radios:** BTech UV-Pro, RadioOddity GA-5WB, Vero VR-N76, VR-N7500, VR-N7600.

---

## Repository Layout

```
htstation.js          Entry point / CLI shim (run with `node htstation`)
config-sample.ini     Template for config.ini (never committed)
src/
  htstation.js        Main application — startup, config loading, service orchestration
  Radio.js            Radio hardware interface (Bluetooth GAIA commands)
  radioctl.js         Radio control: VFO, channels, volume, scan, squelch
  RadioCodec.js       Protocol codec for radio Bluetooth messages
  GaiaClient.js       Low-level GAIA Bluetooth serial client
  AX25Address.js      AX.25 callsign address encoding/decoding
  AX25Packet.js       AX.25 frame parser and builder
  AX25Session.js      AX.25 layer-2 session state machine
  AX25SessionDebug.js Debug utilities for AX.25 sessions
  AX25SessionTest.js  Test harness for AX.25 sessions
  bbs.js              Packet Bulletin Board System
  winlinkserver.js    WinLink server (local exchange only)
  winlink-mail.js     WinLink mail handling
  winlink-utils.js    WinLink utility functions
  echoserver.js       Echo server for testing packet connections
  aprs.js             APRS send/receive engine
  webserver.js        Web dashboard HTTP + WebSocket server
  storage.js          SQLite persistence (better-sqlite3)
  yapp.js             YAPP file transfer protocol (file downloads over packet)
  games-blackjack.js  BBS game: Blackjack
  games-guess.js      BBS game: Guess the Number
  games-joke.js       BBS game: Joke of the Day
  utils.js            General utilities
  aprs/               APRS sub-modules
  utils/              Utility sub-modules
  tools/              Development/diagnostic tools
  web/                Static web assets for the dashboard
  BBS.cs              C# reference implementation (not used by the JS code)
docs/
  quicksetup.md       Quick-start installation guide
  config.md           Full config.ini reference
  bbs.md              BBS features and commands
  winlink.md          WinLink configuration and usage
  echoserver.md       Echo server guide
  authentication.md   APRS authentication setup
  homeassistant.md    MQTT and Home Assistant integration
  webpage.md          Web dashboard guide
  bluetooth.md        Bluetooth pairing on Raspberry Pi
  dev/                Developer documentation
```

---

## Configuration

Copy `config-sample.ini` to `config.ini` (never commit it — it contains credentials).

Key settings:

| Setting | Description |
|---|---|
| `MACADDRESS` | Bluetooth MAC address of the radio |
| `CALLSIGN` | Your licensed callsign (e.g. `N0CALL`) |
| `BBS_STATION_ID` | SSID suffix for BBS (e.g. `1` → `N0CALL-1`) |
| `ECHO_STATION_ID` | SSID suffix for echo server |
| `WINLINK_STATION_ID` | SSID suffix for WinLink |
| `WINLINK_PASSWORD` | WinLink password |
| `MQTT_BROKER_URL` | MQTT broker for Home Assistant |
| `MQTT_TOPIC` | MQTT topic prefix |
| `MQTT_USERNAME` / `MQTT_PASSWORD` | MQTT credentials |
| `WEBSERVERPORT` | Web dashboard port (default `8089`) |
| `AUTH` | Web dashboard credentials (`CALLSIGN,password`); repeat for multiple users |
| `CONSOLEMSG` | Filter console output categories (or `ALL` / `NONE`) |

Console message categories: `App`, `Radio`, `RadioCtl`, `MQTT`, `WebServer`, `BBS`, `APRS`, `WinLink`, `Echo`, `Storage`, `YAPP`, `Session`, `Bulletin`, `Files`, `Mail`, `Joke`.

---

## Development Setup

### Prerequisites

- Node.js ≥ 14
- Bluetooth development libraries (`libbluetooth-dev` on Debian/Raspberry Pi OS)
- A paired, supported Bluetooth radio

### Install

```bash
npm install
```

### Run

```bash
node htstation            # foreground
node htstation --install  # install as system service (background)
```

### Lint

```bash
npx eslint src/
```

No automated test suite is wired into `package.json`. `src/AX25SessionTest.js` and `src/GaiaClientTest.js` are standalone test harnesses that can be run directly with Node.

---

## Key Conventions

- **Single-file services**: each radio service (`bbs.js`, `winlinkserver.js`, `echoserver.js`, `aprs.js`) is self-contained. They receive a configured radio session and `storage` instance from `htstation.js`.
- **Storage**: all persistence goes through `src/storage.js` (SQLite via `better-sqlite3`). Do not write directly to the DB from service files.
- **No TypeScript**: this is plain JavaScript (CommonJS). Do not introduce TypeScript or ES modules.
- **No build step**: source runs directly with Node. Keep it that way.
- **Callsign arithmetic**: BBS/Echo/WinLink each use a different SSID derived from the base callsign. Station IDs are configured in `config.ini`.
- **Bluetooth layering**: radio communication flows `GaiaClient.js` → `Radio.js` → `radioctl.js`. Never call `bluetooth-serial-port` directly from service files.
- **Web dashboard**: served by `webserver.js` using built-in `http` + `ws`. Assets live in `src/web/`. Do not add Express or other HTTP frameworks.
- **MQTT**: Home Assistant integration is in `htstation.js` (main). MQTT is publish-only from the app's perspective.
- **License**: Apache-2.0. An amateur radio license is required to transmit using this software.

---

## Documentation

Detailed feature documentation is in `docs/`. Start with `docs/quicksetup.md` for installation and `docs/config.md` for the full configuration reference.
