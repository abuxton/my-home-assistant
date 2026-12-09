# Tasks

## 1. Repo scaffolding

- [ ] 1.1 Create `host/`, `compose/`, `config/`, `scripts/lib/` and `tmp/`, and a root `.gitignore` covering `tmp/`, `compose/.env`, and `config/` runtime state (`.storage/`, `home-assistant_v2.db*`, `*.log*`, `secrets.yaml`, `backups/`, `.cloud/`, `deps/`, `tts/`, `.HA_VERSION`, `.ha_run.lock`). Verify that `git check-ignore -v` matches each listed path.
- [ ] 1.2 Add `scripts/lib/common.sh` with `log_info`, `log_success`, `log_warn`, `log_error`, a `run()` dry-run helper and a `require_cmd` helper. Verify that `shellcheck scripts/lib/common.sh` is clean.
- [ ] 1.3 Add a `Makefile` with `check`, `lint`, `deploy` and `deploy-dry-run` targets. Verify that `make -n <target>` prints the expected command for each.

## 2. Container stack

- [ ] 2.1 Write `compose/compose.yaml` with the `homeassistant` service (pinned `${HA_VERSION}`, host network, `unless-stopped`, dbus mount, `../config:/config`, `TZ`), plus `mosquitto` and `zigbee2mqtt` services under the `mqtt` and `zigbee` profiles. Verify that `docker compose -f compose/compose.yaml --env-file compose/.env.example config` exits 0.
- [ ] 2.2 Write `compose/.env.example` with `HA_VERSION` (the current stable release, read from the GitHub releases API), `TZ` and `COMPOSE_PROFILES=`. Verify that `docker compose ... config --services` lists only `homeassistant` under the default profiles.
- [ ] 2.3 Smoke-test on the Mac: run `docker compose up -d homeassistant` with the example env, then `curl -sf localhost:8123` (or the documented Docker Desktop host-networking caveat), then `docker compose down`. Verify that the HA onboarding page responded, or record why it couldn't.

## 3. Home Assistant config

- [ ] 3.1 Create a minimal `config/configuration.yaml` (`default_config:`, `automation: !include automations.yaml`, `script: !include scripts.yaml`, `scene: !include scenes.yaml`) and empty `automations.yaml` (`[]`), `scripts.yaml` and `scenes.yaml`, following the `home-assistant-best-practices` skill. Verify that the files exist and parse as YAML.
- [ ] 3.2 Add `config/secrets.yaml.example` with a placeholder entry and a comment explaining the convention. Verify that `git check-ignore config/secrets.yaml` matches while the example is tracked.
- [ ] 3.3 Write `scripts/check-config.sh` (copy tracked config to `./tmp/`, fall back to the example secrets, run `check_config` in a throwaway container, clean up). Verify that it exits 0 on the minimal config, exits non-zero after adding an invalid key to a temp copy, and leaves no `config/secrets.yaml` behind. `shellcheck` must be clean.

## 4. Host provisioning

- [ ] 4.1 Write `host/bootstrap.sh`: arg parsing (`--dry-run`, `--help`), OS and architecture guard, base packages (`git`, `curl`, `ca-certificates`, `shellcheck`), the Docker apt repo with `docker-ce` and `docker-compose-plugin`, adding the user to the `docker` group, and enabling the Docker service. Each step checks state first. Verify that `shellcheck` is clean.
- [ ] 4.2 Exercise the bootstrap in `docker run --rm --platform linux/arm64 -v "$PWD":/repo debian:trixie bash /repo/host/bootstrap.sh --dry-run`. Verify that it prints the `[DRY-RUN]` plan and exits 0, and that it exits non-zero when run without `--dry-run` on an unsupported host (simulate the arch check).

## 5. Deployment

- [ ] 5.1 Write `scripts/deploy.sh` (dirty-tree guard, fetch, `merge --ff-only`, check-config, `compose pull`/`up -d`, `--dry-run`). Verify that `shellcheck` is clean.
- [ ] 5.2 Test the deploy guards against a scratch clone with a local bare remote under `./tmp/`, with Docker calls running in dry-run mode. Verify that it refuses on a modified tracked file, refuses on diverged history, and that `--dry-run` lists incoming commits and leaves the tree unchanged.

## 6. Documentation

- [ ] 6.1 Update the initial `README.md` (written during planning): remove the "planned" markers and status note, and check that it covers what this is, hardware, the first-time setup (flash, clone, bootstrap, env and secrets, deploy, onboarding), the day-to-day loop (edit or UI-edit, commit, deploy), enabling MQTT/Zigbee profiles, upgrading `HA_VERSION`, backups and the rebuild procedure, and the phase 2/3 roadmap. Verify that every command in it exists in the repo.
- [ ] 6.2 Update the existing `CLAUDE.md` (written during planning) by replacing its "Current state" note with the real commands (`make check`/`lint`/`deploy`, single-file shellcheck, compose validation), the architecture (Container not HA OS, no Apps, config bind-mount and the UI-edit git flow, deploy guard order, what is ignored and why), and pointers to the project skills and OpenSpec. Verify that it doesn't duplicate the README and that its commands run.

## 7. Integration check

- [ ] 7.1 From a fresh clone: copy the example env, run `make lint` and `make check`, and run `docker compose config`. Verify that all exit 0 and that `git status` is clean afterwards.
- [ ] 7.2 Run `openspec validate setup-pi-home-assistant --strict`. Verify that it passes.

## Workflow follow-up

- On the real Pi: run the bootstrap, deploy, onboarding and backup configuration, which is the acceptance run for the `host-provisioning` and `ha-backups` specs.
- Archive the change after the on-Pi acceptance run.
- Next changes: `migrate-to-nvme-ssd` (phase 2) and `add-touchscreen-kiosk` (phase 3).
