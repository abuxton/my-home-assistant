# Proposal

## Why

We are buying a Raspberry Pi 5 (Pi Hut starter kit) to run Home Assistant at home. Eventually it will also drive a SmartiPi Touch Pro 3 touchscreen from the same Pi. Before the hardware arrives we want a repo that can rebuild the server from scratch. Host setup, the container stack and the Home Assistant configuration should all be version-controlled, so the Pi is disposable and changes are reviewable.

## What Changes

- New repo layout: `host/` for Pi provisioning, `compose/` for the container stack, `config/` for the Home Assistant `/config` directory, and `scripts/` for deploy and validation.
- An idempotent `host/bootstrap.sh` with `--dry-run`. It prepares a fresh Raspberry Pi OS (64-bit) install: base packages, Docker Engine with the Compose plugin, and a clone of the repo.
- A Docker Compose stack that runs Home Assistant Container on the host network. Services for Mosquitto and Zigbee2MQTT are documented but left disabled until devices are chosen.
- A `scripts/check-config.sh` that validates the HA config in a throwaway container. It works on the Mac and on the Pi.
- A `scripts/deploy.sh` for the Pi, with `--dry-run`. It refuses to run on a dirty tracked tree, then pulls, validates and restarts the stack.
- `.gitignore` rules that keep HA runtime state and secrets (`.storage/`, the recorder DB, logs, `secrets.yaml`, `.env`, local backups) out of git. A `secrets.yaml.example` and `.env.example` take their place.
- A documented backup approach: HA built-in automatic backups sent to an off-Pi backup location, with the encryption key kept outside the Pi.
- A `CLAUDE.md` and `README.md` that describe the repo for people and agents.
- Out of scope, as future changes: phase 2 (migrating to an NVMe SSD) and phase 3 (SmartiPi touchscreen with a Chromium kiosk).

## Capabilities

### New Capabilities
- `host-provisioning`: preparing a Raspberry Pi OS host to run the stack, idempotently, with a dry-run mode.
- `ha-container-stack`: how Home Assistant and companion services are defined and run as containers.
- `ha-config-repo`: what part of the HA config directory is version-controlled, how secrets are handled, and how config is validated.
- `ha-deployment`: getting committed config and stack changes onto the running Pi safely.
- `ha-backups`: protecting HA state that git does not hold.

### Modified Capabilities
- None (new repository).

## Impact

- New files only: there is no existing code.
- External dependencies: Docker Engine and the Compose plugin on the Pi, the `ghcr.io/home-assistant/home-assistant` image, and Docker on the Mac for local config checks.
- The Pi needs read access to the git remote, and write access if changes made in the UI are committed from the Pi.
- Approaches considered: Home Assistant OS with a community kiosk app was rejected because the kiosk is fragile on the Pi 5. Home Assistant OS with a separate display device was rejected because the screen must be on the server Pi. Raspberry Pi OS with Docker Compose was chosen.
