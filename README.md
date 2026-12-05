<div align="center">

# DARKSTAR-MAIN-01
### Linux Mint Cinnamon workstation and engineering control node

![status: commissioning](https://img.shields.io/badge/status-commissioning-d97706?style=flat-square)
![platform: Linux Mint 22.3 Cinnamon](https://img.shields.io/badge/platform-Linux%20Mint%2022.3%20Cinnamon-22d3ee?style=flat-square)

[License](LICENSE)

</div>

This repository documents the build and commissioning of DARKSTAR-MAIN-01, the Linux engineering workstation and administration/control system for the DARKSTAR environment. It continues the earlier Project Cerberus build record. The workstation is assembled and Linux Mint is installed; validation, application setup, access configuration, and hardening remain in progress.

## Current baseline

**Last recorded on-device validation:** 2026-11-29. Repository updates on 2026-12-05 reconcile the available build and installation notes; they do not represent a new physical inspection.

| Area | Recorded state |
|---|---|
| CPU | AMD Ryzen 5 9600X |
| Motherboard | MSI MAG B850 Tomahawk MAX WiFi |
| Memory | 32 GB DDR5 (2 × 16 GB) |
| System storage | 1 TB NVMe |
| Initial GPU | MSI RTX 3050 Ventus 2X 6G OC |
| Later GPU plan | MSI RTX 3060 Ventus 2X 12G OC V1 staged as a future primary GPU |
| Operating system | Linux Mint 22.3 Cinnamon |
| Disk security | Full-disk LUKS encryption with LVM |
| Secure Boot | Enabled in the recorded post-install check |
| Firmware | MSI BIOS/UEFI 2.A40, dated 2025-06-19 |
| Kernel | 6.14.0-37-generic |

The initial system has a working desktop baseline. The recommended NVIDIA driver was reported installed. ChatGPT Desktop and OBS were installed. Slack is required, but its installation is not confirmed. The current record does not establish thermal acceptance, multi-display validation, backup recovery, completed SSH setup, or full security hardening.

## Scope

MAIN-01 is intended for daily workstation use, development, administration of DARKSTAR systems, dashboards and temporary labs, and later streaming. It is the operator workstation; long-running household services and specialized isolated workloads belong on their designated systems.

The wider display plan and Twitch workflow are future work. Only a single monitor was in use during the last documented setup. Streaming configuration remains deferred until the core workstation is stable.

## Commissioning sequence

1. Complete peripheral and application setup, including Cinnamon preferences.
2. Recheck updates, firewall policy, recovery materials, and system behavior.
3. Verify cooler/pump/fan wiring and record temperatures under defined conditions.
4. Validate the intended display arrangement and NVIDIA behavior.
5. Configure and test key-based SSH separately for LT-01 → MAIN-01, MAIN-01 → Atlas v1, and LT-01 → Atlas v1.
6. Use the temporary network arrangement—MAIN-01 on Wi-Fi and its Ethernet cable moved to LT-01—until DARKSTAR-NET is ready; document it as temporary.
7. Complete backup/recovery and security acceptance.
8. Configure streaming and promote the workstation to its broader operational role after the core checks pass.

## Build and deployment record

- [Hardware assembly and first POST](docs/build/build-day.md)
- [MAIN-01 commissioning journal](docs/build/commissioning-journal.md)
- [Linux Mint deployment](docs/configuration/linux-mint.md)
- [BIOS configuration notes](docs/configuration/bios.md)
- [System hardening plan](docs/configuration/hardening.md)
- [Milestones](docs/planning/milestones.md)
- [Version and lifecycle history](docs/history/version-history.md)
- [Changelog](CHANGELOG.md)

## Security and privacy

This repository is public. Do not add passwords, recovery keys, serial numbers, order numbers, public IPs, private network details, unredacted host configuration, or unsanitized screenshots. See [SECURITY.md](SECURITY.md).
