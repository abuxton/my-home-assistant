# Spec Delta

## Purpose

Defines how Home Assistant and its companion services run as containers on the Pi. It covers restart behaviour, device and network access, and where persistent data lives.

## ADDED Requirements

### Requirement: Home Assistant runs as a managed container
The stack SHALL run Home Assistant Container from the official image. The container SHALL use host networking, so device discovery (mDNS, SSDP, Bluetooth) works, and SHALL restart automatically after a crash or host reboot.

#### Scenario: Start the stack
- **WHEN** the stack is started on a provisioned host
- **THEN** Home Assistant's web UI answers on port 8123 of the Pi's LAN address

#### Scenario: Host reboot
- **WHEN** the Pi reboots
- **THEN** Home Assistant comes back without manual action

### Requirement: Persistent config on the host
The repo's `config/` directory SHALL be mounted as Home Assistant's `/config`, so runtime state survives container recreation and image upgrades.

#### Scenario: Recreate container
- **WHEN** the Home Assistant container is removed and recreated, for example on an image upgrade
- **THEN** integrations, entities and history are unchanged

### Requirement: Pinned, explicit image version
The Home Assistant image version SHALL be set in one place, in the env file, so upgrades are deliberate and can be rolled back by changing that value.

#### Scenario: Upgrade
- **WHEN** the image version value is changed and the stack is redeployed
- **THEN** Home Assistant runs the new version, and setting the old value back restores the previous version

### Requirement: Validated stack definition
The stack definition SHALL pass `docker compose config` with only the example env file present.

#### Scenario: Validate from a fresh clone
- **WHEN** `docker compose config` runs in a fresh clone with `.env` copied from `.env.example`
- **THEN** it exits 0

### Requirement: Optional companion services stay off until chosen
Companion services (an MQTT broker and Zigbee2MQTT) SHALL be documented in the stack, but SHALL NOT start unless explicitly enabled.

#### Scenario: Default start
- **WHEN** the stack starts with default settings
- **THEN** only the Home Assistant container runs
