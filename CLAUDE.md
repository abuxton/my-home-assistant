# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Home Assistant configuration and deployment for a Raspberry Pi 5 home server. The rollout has three phases:
1. Headless, running from microSD.
2. Migrate to an NVMe SSD.
3. Add a SmartiPi Touch Pro 3 touchscreen running a Chromium kiosk **on the same Pi**.

**Current state:** planning only. Phase 1 is fully specified in the OpenSpec change `openspec/changes/setup-pi-home-assistant/` (proposal, specs, design, tasks), but none of its tasks have been implemented yet. Read `design.md` and `tasks.md` there before building anything. When files such as `host/`, `compose/`, `config/`, `scripts/` and the `Makefile` exist, update this file with their real commands.

## Architecture decisions that constrain all work

- **Home Assistant Container on Raspberry Pi OS 64-bit with Docker Compose, not HA OS.** There is no Supervisor and there are no Apps (add-ons), so any companion service (Mosquitto, Zigbee2MQTT, ...) is a Compose service. HA OS was rejected because the touchscreen kiosk must run on the server Pi. Don't propose Supervisor-only features.
- **`config/` in the repo is bind-mounted as HA's `/config`.** Edits made in the HA UI (`automations.yaml`, `scripts.yaml`, `scenes.yaml`) therefore show up as git changes on the Pi and are committed from there. The deploy script must refuse to run on a dirty tracked tree or on diverged history, rather than overwrite them.
- **Never commit HA runtime state or secrets:** `.storage/`, `home-assistant_v2.db*`, logs, `secrets.yaml`, `compose/.env`, `config/backups/`. Every `!secret` and env var needs a placeholder in `config/secrets.yaml.example` or `compose/.env.example`. Never edit `.storage/` by hand.
- **Git is not a backup.** Integrations and registries live in `.storage/` and are protected only by HA's built-in encrypted backups sent off the Pi.
- **Deploy order:** clean-tree guard, then `git fetch`, then `merge --ff-only`, then the HA config check in a throwaway container, then `docker compose pull`/`up -d`. HA never restarts on a config that fails the check.
- **`HA_VERSION` is pinned in `.env`**, never `stable`. Optional services are switched on with Compose `profiles` and `COMPOSE_PROFILES`, not with commented-out YAML.
- **Shell scripts:** bash with `set -euo pipefail`, the shared `log_info`/`log_success`/`log_warn`/`log_error` helpers, idempotent (check state before acting), `--dry-run` routed through one `run()` helper, and `shellcheck`-clean.
- Use `./tmp/` (git-ignored) for scratch files, not `/tmp`.

## Workflow

Work goes through OpenSpec, using the project skills in `.claude/skills/` (symlinked to `.agents/skills/`):

```bash
openspec status --change setup-pi-home-assistant   # artifact/task progress
openspec validate setup-pi-home-assistant --strict # validate change artifacts
openspec list                                      # active changes
```

- To implement, use the `openspec-apply-change` skill and tick off tasks in `tasks.md` as they're done. New work starts with `openspec-propose`. Phases 2 and 3 are planned as separate changes (`migrate-to-nvme-ssd`, `add-touchscreen-kiosk`).
- Project context for OpenSpec artifacts is in `openspec/config.yaml`.
- Skills are pinned in `skills-lock.json`. To restore them, run `npx skills install`. To add one, run `npx skills add <owner/repo> --skill <name>`.

## Project skills to load

- `home-assistant-best-practices`: load it before any HA config, automation, helper, dashboard or backup work. It prefers native triggers, conditions and helpers over templates, and uses `entity_id`, not `device_id`.
- `docker-compose-patterns`: for anything in the Compose stack.
- `docker-destructive-guardrails`: before any Docker command that deletes containers, volumes or images. This is a live home server.
- `bash-defensive-patterns`: for `host/` and `scripts/`.
