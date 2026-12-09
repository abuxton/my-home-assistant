# Spec Delta

## Purpose

Gets committed config and stack changes onto the running Pi without losing edits made in the Home Assistant UI, and without starting a config that fails validation.

## ADDED Requirements

### Requirement: Deploy applies the committed state
A deploy on the Pi SHALL fast-forward the repo to its upstream branch, validate the config, and apply the stack with `docker compose up -d`.

#### Scenario: Clean deploy
- **WHEN** new commits are pushed and the deploy runs on the Pi with a clean working tree
- **THEN** the Pi's checkout matches upstream and running containers reflect the stack definition

### Requirement: Never overwrite uncommitted UI edits
The deploy SHALL refuse to run when tracked files have uncommitted changes, for example `automations.yaml` edited through the HA UI. It SHALL list those files and exit non-zero.

#### Scenario: UI edit not yet committed
- **WHEN** an automation was changed in the HA UI and the deploy runs
- **THEN** it exits non-zero, names `config/automations.yaml`, and changes nothing

### Requirement: Invalid config is not applied
The deploy SHALL run the config check after pulling and before touching containers. It SHALL stop with a non-zero exit when the check fails.

#### Scenario: Bad config pushed
- **WHEN** a commit with invalid config is pulled
- **THEN** the deploy exits non-zero, and the running Home Assistant container is not restarted or recreated

### Requirement: Non-fast-forward is refused
The deploy SHALL only fast-forward. It SHALL exit non-zero when local commits have diverged from upstream.

#### Scenario: Diverged history
- **WHEN** the Pi has a local commit that is not on upstream, and upstream has new commits
- **THEN** the deploy exits non-zero without merging or rebasing

### Requirement: Deploy dry-run
The deploy SHALL accept `--dry-run`. It then reports the incoming commits and the container changes it would make, and makes no changes.

#### Scenario: Preview
- **WHEN** the deploy runs with `--dry-run`
- **THEN** it lists incoming commits, the checkout and containers are unchanged, and it exits 0
