# Changelog

## 0.31.0-openclaw.1

- Synced with upstream v0.31.0 (c8eba01), preserving the OpenClaw integration.
- Updated Tailscale to v1.106.3 and the app base image to v21.1.1.
- Updated nginx to v1.30.8-r1.
- Renamed the always_use_derp option to tweaks.always_use_derp; existing
  configurations are migrated automatically.
- Added the tweaks.force_noise_443 option.
- Refactored finish-script logging, finish timeouts, and subnet protection log
  messages.
- Cleaned up the S6 service dependency graph, including the redundant
  post-tailscaled dependency of the OpenClaw share service.

## 0.30.6-openclaw.1

- Synced with upstream v0.30.6 (8415df4), preserving the OpenClaw integration.
- Updated Tailscale to v1.104.5 and the app base image to v21.0.10.
- Updated bind-tools to v9.20.30-r0 and nginx to v1.30.6-r0.
- Increased the app shutdown timeout to 120 seconds and MagicDNS proxy finish
  timeouts to 30 seconds.
- Used the S6-provided service name in finish scripts, including OpenClaw.
- Expanded the userspace networking documentation.

## 0.30.0-openclaw.1

- Synced with upstream v0.30.0 and the subsequent comment fix (16dc791).
- Updated Tailscale to v1.102.4 and the app base image to v21.0.5.
- Migrated the legacy log_level option to log_suppression.
- Migrated local_subnets route entries to explicit subnet addresses.
- Moved the OpenClaw service registration to the new S6 user bundle location.

## 0.29.1-openclaw.1

- Synced the app with upstream Tailscale v0.29.0.
- Preserved the OpenClaw sharing integration.
- Updated Home Assistant app configuration mappings to their current names.
