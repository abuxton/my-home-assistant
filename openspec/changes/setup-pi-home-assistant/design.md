# Design

## Context

This is a greenfield repo with no hardware yet. The target is a Raspberry Pi 5 from the Pi Hut starter kit, running Raspberry Pi OS 64-bit from the bundled microSD and run headless at first. Development happens on a Mac, and the Pi is the only runtime. Because this is Home Assistant **Container** rather than HA OS, there is no Supervisor, no Apps and no add-on store, so every companion service is a container we define. Requirements are in `specs/`, and motivation and the rejected approaches are in `proposal.md`.

## Goals / Non-Goals

**Goals:**
- A fresh Pi can go from blank OS to running HA with `bootstrap`, then `deploy`, then restoring a backup.
- Every change reaches the Pi through git, and HA never starts on an unvalidated config.
- The same config check runs on the Mac before pushing.

**Non-Goals:**
- SSD migration (phase 2) and the touchscreen kiosk (phase 3), which are separate future changes. The layout leaves room for them: `host/` grows an SSD step, and a `kiosk/` dir is added later.
- GitOps auto-pull or webhooks, because deploys are run by hand.
- CI. There is no git remote yet. `scripts/check-config.sh` is written so a CI job can call it later.
- Remote access from outside the LAN, and reverse proxy or TLS.

## Decisions

**Layout.**
```
host/bootstrap.sh          # provision Raspberry Pi OS (idempotent, --dry-run)
compose/compose.yaml       # stack; compose/.env (ignored) + .env.example
config/                    # mounted as HA /config; YAML tracked, state ignored
scripts/lib/common.sh      # log_info/log_success/log_warn/log_error, dry-run helper
scripts/check-config.sh    # HA config check in a throwaway container
scripts/deploy.sh          # on the Pi: guard → pull → check → compose up
Makefile                   # thin entry points: check, lint, deploy, deploy-dry-run
```
`config/` lives inside the repo and is bind-mounted, rather than kept in a separate path or volume, so the files HA edits from the UI (`automations.yaml`, `scripts.yaml`, `scenes.yaml`) show up as git diffs on the Pi. The alternative, a separate `/opt/ha/config` synced from the repo, hides UI edits from git and makes overwriting them easy.

**Compose.** One `homeassistant` service using `ghcr.io/home-assistant/home-assistant:${HA_VERSION}` with `network_mode: host`, `restart: unless-stopped`, `/run/dbus:/run/dbus:ro` (for Bluetooth), `TZ` from `.env`, and `./../config:/config`. `HA_VERSION` is pinned in `.env`, with no `stable` tag, so upgrades are explicit commits to `.env.example` plus a matching edit on the Pi. Mosquitto and Zigbee2MQTT are written as services under Compose `profiles: [mqtt]` / `[zigbee]`. They exist and are validated, but don't start unless `COMPOSE_PROFILES` names them, which keeps them "off until chosen" without commented-out YAML. We use host networking rather than port mapping because HA discovery (mDNS, SSDP, HomeKit, Bluetooth) needs it, and that's what upstream recommends for Container installs.

**Config check.** `check-config.sh` copies the tracked parts of `config/` into a temporary dir under `./tmp/`. It uses the real `secrets.yaml` if one exists, otherwise `secrets.yaml.example`. It then runs `docker run --rm -v <tmp>:/config <image>:${HA_VERSION} python -m homeassistant --script check_config -c /config` and removes the temp dir. Copying keeps the check from writing into the live `config/` or creating a `secrets.yaml`. On Apple Silicon the arm64 image runs natively, the same architecture as the Pi 5.

**Deploy guard order.** The deploy runs these steps in order:
1. Check the tree is clean: `git status --porcelain --untracked-files=no`.
2. `git fetch`.
3. `git merge --ff-only @{u}`.
4. `check-config.sh`.
5. `docker compose pull` and `docker compose up -d`.

The check runs after the pull, so a bad commit leaves HA running on the old config files on disk. HA only rereads them on restart or reload. The script then reports that the checkout is ahead of the running config. `--dry-run` runs `git fetch` and shows `git log HEAD..@{u}` and `docker compose config --services`, and changes nothing.

**UI edits.** HA's UI keeps writing `automations.yaml` and similar files on the Pi. The flow is: edit in the UI, then on the Pi `git commit` and `git push`, then pull on the Mac. The Pi needs push access through a per-repo deploy key with write access. This beats making those files read-only, because the HA UI is the recommended way to author automations (see the `home-assistant-best-practices` skill).

**Scripts.** Bash with `set -euo pipefail`, the shared logging helpers, and `--dry-run` routed through one `run()` helper that either prints `[DRY-RUN] cmd` or runs it. Lint with `shellcheck`. The bootstrap installs Docker from Docker's official apt repo rather than `docker.io` from Debian, so the Compose v2 plugin is current. It checks `dpkg -s` and group membership before acting, which makes it idempotent.

**Backups.** HA's built-in backup feature, configured in the UI (Settings → System → Backups), makes automatic daily backups. These are encrypted, kept locally under `config/backups/` (git-ignored), and sent to at least one off-Pi backup location. The emergency kit is stored in the user's password manager. This is UI configuration in `.storage/`, so the repo documents it in the README rather than encoding it.

## Risks / Trade-offs

- [microSD wear and corruption from recorder writes] → Phase 2 moves to an SSD. Until then, backups go off the Pi daily, and the recorder can be tuned (`purge_keep_days`) if needed.
- [A UI edit on the Pi and a Mac commit to the same file conflict] → The deploy refuses on a dirty tree or diverged history, and the user resolves it with git. Nothing gets overwritten silently.
- [Pinned `HA_VERSION` falls behind] → This is accepted as deliberate. HA shows update notices, and an upgrade is a one-line commit.
- [The Pi holds a write-capable deploy key] → It is scoped to this repo only, and the repo holds no secrets.
- [Host networking exposes every HA port on the LAN] → Accepted for a home LAN. Remote access is out of scope.
- [The bootstrap can't be fully tested until the hardware arrives] → Verify it with `shellcheck` and with `--dry-run` in a `debian` arm64 container. The first real run on the Pi is the acceptance test.

## Migration Plan

Greenfield, so there's nothing to roll back. When the Pi arrives:
1. Flash Raspberry Pi OS Lite 64-bit with SSH and a user set in Raspberry Pi Imager.
2. Clone the repo.
3. Run `host/bootstrap.sh`.
4. Create `compose/.env` and `config/secrets.yaml`.
5. Run `scripts/deploy.sh`.
6. Run HA onboarding.
7. Configure backups.

## Open Questions

- Which off-Pi backup location to use: HA Cloud, Google Drive, a NAS or an S3-compatible target. This is chosen in the HA UI when backups are set up and doesn't change the repo.
- Which devices come first. That only decides which Compose profiles get enabled.
- Whether to use the Lite (headless) or the desktop image of Raspberry Pi OS. Lite fits phase 1, and phase 3 adds the minimal display stack the kiosk needs, so this doesn't change this change's tasks.
