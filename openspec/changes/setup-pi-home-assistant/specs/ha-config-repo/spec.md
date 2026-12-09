# Spec Delta

## Purpose

Defines which parts of the Home Assistant config directory are version-controlled, keeps credentials and runtime state out of git, and provides a config check that runs anywhere Docker runs.

## ADDED Requirements

### Requirement: Runtime state and secrets are never tracked
Git SHALL ignore HA runtime state and secrets in `config/`: `.storage/`, the recorder database and its WAL/SHM files, logs, `secrets.yaml`, local backups, `.cloud/`, and other files HA generates. The stack's `.env` SHALL also be ignored.

#### Scenario: HA has run
- **WHEN** Home Assistant has run against `config/` and `git status` is checked
- **THEN** none of the ignored paths appear as untracked or modified

### Requirement: Example files document every secret
Each secret referenced from tracked config SHALL have an entry in `config/secrets.yaml.example`. Each variable used by the stack SHALL have an entry in `compose/.env.example`. Example entries use placeholder values.

#### Scenario: New secret added
- **WHEN** tracked YAML gains a new `!secret name` reference
- **THEN** `secrets.yaml.example` contains `name` with a placeholder value

### Requirement: Config check runs anywhere Docker runs
A single command SHALL validate `config/` with Home Assistant's own config check, using the same image version as the stack, on either the Mac or the Pi. It SHALL exit non-zero when the config is invalid.

#### Scenario: Invalid config
- **WHEN** a tracked YAML file contains an invalid key and the check runs
- **THEN** it exits non-zero and prints HA's error for that file

#### Scenario: Missing secrets file
- **WHEN** the check runs where `secrets.yaml` does not exist
- **THEN** it validates against the values in `secrets.yaml.example` and leaves no `secrets.yaml` behind
