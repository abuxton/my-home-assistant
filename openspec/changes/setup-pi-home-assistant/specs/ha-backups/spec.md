# Spec Delta

## Purpose

Protects the Home Assistant state that git deliberately does not hold, such as integrations, the device and entity registries, credentials and history, so the Pi can be rebuilt after a failure.

## ADDED Requirements

### Requirement: Automatic backups leave the Pi
Home Assistant SHALL be configured to make automatic backups on a schedule, with at least one backup location that is not the Pi's own storage.

#### Scenario: Scheduled backup
- **WHEN** the scheduled backup time passes
- **THEN** a new backup exists in the off-Pi location

### Requirement: Encryption key stored off the Pi
The backup encryption key (the emergency kit) SHALL be stored somewhere other than the Pi and the git repo.

#### Scenario: Pi lost
- **WHEN** the Pi's storage is unrecoverable
- **THEN** the latest off-Pi backup can be decrypted with the stored key

### Requirement: Documented rebuild procedure
The repo SHALL document how to rebuild from nothing: bootstrap a new host, deploy the stack, then restore the latest backup in HA's onboarding.

#### Scenario: Rebuild
- **WHEN** someone follows the documented procedure on new hardware
- **THEN** Home Assistant comes back with its integrations and entities from the restored backup
