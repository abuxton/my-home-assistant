# Spec Delta

## Purpose

Prepares a fresh Raspberry Pi OS (64-bit) host so it can run the Home Assistant container stack. It is repeatable, and every step can be previewed before it runs.

## ADDED Requirements

### Requirement: Idempotent host bootstrap
The bootstrap SHALL bring a fresh Raspberry Pi OS (64-bit) host to a state where it can run the stack: base packages, Docker Engine with the Compose plugin, and the deploy user in the `docker` group. Running it again on a provisioned host SHALL make no further changes.

#### Scenario: First run on a fresh host
- **WHEN** the bootstrap runs on a fresh Raspberry Pi OS 64-bit install with network access
- **THEN** `docker compose version` succeeds and the deploy user can run `docker ps` after logging in again

#### Scenario: Re-run on a provisioned host
- **WHEN** the bootstrap runs a second time
- **THEN** it reports each step as already satisfied and exits 0 without reinstalling or rewriting anything

### Requirement: Dry-run mode
The bootstrap SHALL accept `--dry-run`. In that mode it reports each action it would take and changes nothing on the host.

#### Scenario: Dry run
- **WHEN** the bootstrap runs with `--dry-run`
- **THEN** it prints every action prefixed with `[DRY-RUN]`, installs and writes nothing, and exits 0

### Requirement: Refuse unsupported hosts
The bootstrap SHALL stop with a non-zero exit and a clear message when the host is not a 64-bit Debian-based OS. The only exception is a dry run.

#### Scenario: Wrong architecture
- **WHEN** the bootstrap runs without `--dry-run` on a host that is not `aarch64` or `x86_64`, or is not Debian-based
- **THEN** it exits non-zero and names the unsupported property, before making any change

### Requirement: Fail fast on errors
The bootstrap SHALL stop at the first failing step, report which step failed, and exit non-zero.

#### Scenario: Package install fails
- **WHEN** a package install step fails, for example because there is no network
- **THEN** the bootstrap exits non-zero, names the failed step, and runs no later steps
