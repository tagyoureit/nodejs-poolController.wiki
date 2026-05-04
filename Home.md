# nodejs-poolController (njsPC) Wiki

> **Current Version: 9.0** | Requires **Node.js 20+**

---

## What's New in 9.0

- **IntelliCenter v3.008 firmware support** — full circuit management, state polling, heater control, expansion panel decoding
- **Jandy JXi/LXi heater protocol** — native RS485 support for Jandy gas heaters (#1128)
- **Virtual equipment management** — API endpoints for virtual circuits, features, and groups
- **ETI250 heater support** — added to IntelliCenter unit handling
- **Enhanced cover management** — improved pool cover state tracking
- **3rd power center expansion modules** — correctly processes IntelliCenter expansion panels

See post-9.0 fixes: IntelliTouch i9+3 disambiguation (#1179), chlorinator ID fallback (#1178).

---

## Getting Started

| | |
|---|---|
| **[Quick Start Guide](Quick-Start-Guide)** | Install on Raspberry Pi, macOS, Windows, or Linux |
| **[Docker](Docker)** | Pre-built images and Docker Compose examples |
| **[Auto-start at boot (PM2 & Systemd)](Automatically-start-at-boot---PM2-&-Systemd)** | Keep njsPC running after reboot |
| **[Windows Quick Start](Windows-Quick-Start)** | Windows-specific setup instructions |

---

## Projects & Repositories

| Project | Description |
|---------|-------------|
| [nodejs-poolController](https://github.com/tagyoureit/nodejs-poolController) | Core controller — RS485 communication, Nixie, API server |
| [dashPanel](https://github.com/rstrouse/nodejs-poolController-dashPanel) | Web-based UI for pool control and configuration |
| [Relay Equipment Manager (REM)](https://github.com/rstrouse/relayEquipmentManager) | GPIO relay control for valves, heaters, lights (Raspberry Pi / BeagleBone / Orange Pi) |

---

## Supported Equipment

njsPC communicates with these Pentair automation systems via RS485:
- Pentair **IntelliCenter** (all models, including v3.008 firmware)
- Pentair **EasyTouch** (all models)
- Pentair **IntelliTouch** (all models, including i9+3)
- Pentair **SunTouch** (all models — status/control only, no config)
- **AquaLink** (via Aqualinkd interface — status/control only)
- **No automation (Nixie standalone)** — build a full DIY controller from scratch

---

## Hardware & Setup

- [RS485 Adapter Details](RS-485-Adapter-Details)
  - [Elfin EW11 RS485‐WiFi setup](Elfin-EW11-RS485%E2%80%90WiFi-setup)
- [Socat](Socat) — bridge RS485 over TCP between machines
- [Raspberry Pi Setup (by gw8674)](https://github.com/rstrouse/nodejs-poolController-dashPanel/wiki/nodejs-poolController-dashPanel-setup-and-configuration-on-a-Raspberry-Pi-for-the-novice)

---

## Nixie — Direct Pool Control (No OCP)

- [DIY Standalone Nixie Pool Controller](DIY-Standalone-Nixie-Pool-Controller) — build a complete pool controller from off-the-shelf parts
- [Nixie Controller Setup](Nixie-Controller-Setup) — configure equipment not managed by a Pentair panel

---

## Integrations

| Integration | Notes |
|-------------|-------|
| [MQTT](Bindings-Integrations#mqtt) | Core dependency, auto-discovery for Home Assistant |
| [Home Assistant](Home-Assistant-Setup-Instructions) | Preferred: MQTT auto-discovery binding |
| [InfluxDB (1.8 & 2.0)](Bindings-Integrations#influx) | Time-series metrics, Grafana dashboards |
| [Hubitat](Bindings-Integrations#smartthingshubitat) | Community-supported drivers |
| [Homeseer](Homeseer-Setup-Instructions) | |
| [UDI Eisy/Polisy](https://github.com/tagyoureit/nodejs-poolController/issues/917) | |
| [Valve Relays](Bindings-Integrations#valve-relays) | HTTP relay control for external valve boards |
| [HTTP Bindings](Bindings-Integrations#http-bindings) | Generic outbound HTTP events |
| [Custom Bindings](Bindings-Integrations#customize-the-bindings) | Create your own binding templates |

Legacy: [SmartThings Classic](Bindings-Integrations#smartthingshubitat) (discontinued), [Vera](Bindings-Integrations#vera) (discontinued)

---

## Troubleshooting

- [How to capture all packets for issue resolution](How-to-capture-all-packets-for-issue-resolution)
  - [In dashPanel](How-to-capture-all-packets-for-issue-resolution#-dashpanel) | [Via API](How-to-capture-all-packets-for-issue-resolution#api-method) | [Command Line](How-to-capture-all-packets-for-issue-resolution#command-line)
- [MessageManager](https://github.com/rstrouse/nodejs-poolController-dashPanel/wiki/Message-Manager) — snoop on RS485 traffic in real time

---

## API & Developer Reference

- [Swagger API Documentation](https://tagyoureit.github.io/nodejs-poolcontroller-api/)
- [Data Structures](Data-Structures) — poolState, poolConfig, and emit objects
