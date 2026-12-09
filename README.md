# my-home-assistant

Home Assistant configuration and deployment for a Raspberry Pi 5 home server, kept in git so the Pi can be rebuilt from scratch.

[![OpenSpec](https://img.shields.io/badge/workflow-OpenSpec-blue)](openspec/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Container-41BDF5?logo=homeassistant&logoColor=white)](https://www.home-assistant.io/installation/raspberrypi-other)

> [!NOTE]
> **Status: planning.** The hardware hasn't arrived yet. Phase 1 is fully specified in [`openspec/changes/setup-pi-home-assistant/`](openspec/changes/setup-pi-home-assistant/), but not yet implemented. The commands below describe the planned workflow and will work once that change is applied.

## Overview

- **Hardware:** a Raspberry Pi 5 from [The Pi Hut's starter kit](https://thepihut.com/products/raspberry-pi-5-starter-kit), eventually housed in a [SmartiPi Touch Pro 3](https://thepihut.com/products/smartipi-touch-pro-3) with a touchscreen.
- **Software:** [Home Assistant Container](https://www.home-assistant.io/installation/raspberrypi-other) running under Docker Compose on Raspberry Pi OS (64-bit).
- **Source of truth:** this repo holds the host setup, the container stack and the Home Assistant YAML config. Changes reach the Pi through git.

### Why Container rather than Home Assistant OS?

The touchscreen will run a full-screen dashboard on the **same** Pi that runs Home Assistant. Home Assistant OS doesn't drive a local display, and the community kiosk workaround is fragile on the Pi 5. Raspberry Pi OS with Docker gives a well-supported display stack.

The trade-off is that there is no Supervisor and no Apps (add-ons). Companion services such as an MQTT broker or Zigbee2MQTT run as containers defined here.

### Roadmap

| Phase | What | Status |
|---|---|---|
| 1 | Headless on microSD: host bootstrap, Compose stack, config checks, guarded deploy, backups | Planned ([change](openspec/changes/setup-pi-home-assistant/)) |
| 2 | Move to an NVMe SSD to avoid microSD wear | Future change |
| 3 | SmartiPi Touch Pro 3 touchscreen with a Chromium kiosk | Future change |

## Repository layout

```text
host/       Pi provisioning (idempotent bootstrap, --dry-run)   [planned]
compose/    Docker Compose stack + .env.example                 [planned]
config/     Home Assistant /config (YAML tracked, state ignored) [planned]
scripts/    check-config and deploy                             [planned]
openspec/   specs and change proposals
.agents/    project agent skills (pinned in skills-lock.json)
```

## Getting started (planned)

### Prerequisites

- A Raspberry Pi 5 with 4GB+ RAM, active cooling, the official 27W USB-C power supply and a 32GB+ microSD card. This follows [Pimoroni's recommendations](https://learn.pimoroni.com/article/getting-started-with-home-automation).
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your computer.
- Docker on your computer, for validating config before you push.

### First-time setup on the Pi

1. Flash **Raspberry Pi OS Lite (64-bit)** with Raspberry Pi Imager, enabling SSH and setting a user.
2. Boot the Pi on Ethernet and SSH in.
3. Clone this repo and run the bootstrap:

   ```bash
   git clone https://github.com/abuxton/my-home-assistant.git
   cd my-home-assistant
   host/bootstrap.sh --dry-run   # preview
   host/bootstrap.sh
   ```

4. Create the local, git-ignored files from their examples:

   ```bash
   cp compose/.env.example compose/.env
   cp config/secrets.yaml.example config/secrets.yaml
   ```

5. Deploy, then open `http://<pi-address>:8123` to complete Home Assistant onboarding:

   ```bash
   scripts/deploy.sh
   ```

## Day-to-day workflow (planned)

```bash
make check            # validate config/ with HA's own checker (Mac or Pi)
make lint             # shellcheck the scripts
make deploy-dry-run   # on the Pi: show incoming commits, change nothing
make deploy           # on the Pi: pull, check config, docker compose up -d
```

> [!IMPORTANT]
> Automations created in the Home Assistant UI are written to `config/automations.yaml` on the Pi. Commit and push them from the Pi before you deploy: the deploy script refuses to run while tracked files have uncommitted changes, so UI edits are never overwritten.

### Optional services

MQTT (Mosquitto) and Zigbee2MQTT are defined in the stack but stay off until enabled with `COMPOSE_PROFILES` in `compose/.env`. The first devices haven't been chosen yet. For Zigbee, Home Assistant's built-in ZHA integration with a USB adapter is the simpler route that [Pimoroni's guide](https://learn.pimoroni.com/article/getting-started-with-home-automation) walks through. Zigbee2MQTT is the alternative if you want MQTT anyway.

### Upgrading Home Assistant

The image version is pinned in `HA_VERSION`. To upgrade, change it in `compose/.env.example` and `compose/.env`, run `make check`, and deploy. To roll back, set the old value again.

## Backups

> [!WARNING]
> Git is **not** a backup. Integrations, devices, entities and credentials live in `config/.storage/`, which is deliberately not committed.

Home Assistant's built-in automatic backups (**Settings → System → Backups**) are encrypted and sent to a location off the Pi. Keep the backup emergency kit (the encryption key) in a password manager, not on the Pi.

**Rebuilding from nothing:** follow the first-time setup above, then choose **Restore from backup** during Home Assistant onboarding.

## Development

This repo uses [OpenSpec](https://github.com/Fission-AI/OpenSpec) for planning changes, and pins agent skills for Home Assistant, Docker Compose and Bash in `skills-lock.json`. To restore those skills, run:

```bash
npx skills install
```

```bash
openspec list                                       # active changes
openspec status --change setup-pi-home-assistant    # progress
```

See [`CLAUDE.md`](CLAUDE.md) for the conventions agents follow in this repo.

## References

- [Getting Started with Home Automation](https://learn.pimoroni.com/article/getting-started-with-home-automation) (Pimoroni Learn): Pi 5 hardware recommendations, choosing Zigbee devices, ZHA pairing and your first automation. It also notes that booting from NVMe needs a Pi firmware update first, which matters for phase 2.
- [The Pi Hut Tutorials](https://thepihut.com/blogs/raspberry-pi-tutorials): Raspberry Pi and Home Assistant project guides, such as [radar motion sensing in Home Assistant](https://thepihut.com/blogs/raspberry-pi-tutorials/radar-motion-sensing-in-home-assistant-with-3-wires) and an [ESP32 Bluetooth proxy](https://thepihut.com/blogs/raspberry-pi-tutorials/bt-proxy-user-guide).
- [Home Assistant on Raspberry Pi (Container)](https://www.home-assistant.io/installation/raspberrypi-other): the official install docs for this approach.
- [home assistant project](https://github.com/home-assistant)
  - [docs](https://www.home-assistant.io/)
  - [awesome home assistant](https://github.com/frenck/awesome-home-assistant)
