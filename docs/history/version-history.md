# Version and Lifecycle History

## DARKSTAR-MAIN-01 — initial deployed baseline

The former Project Cerberus workstation build is now tracked as DARKSTAR-MAIN-01. Its intended role is the daily Linux workstation and DARKSTAR engineering/control system.

### Initial hardware baseline

- AMD Ryzen 5 9600X
- MSI MAG B850 Tomahawk MAX WiFi
- MSI MAG CORELIQUID A15 360
- 32 GB DDR5 memory (2 × 16 GB)
- 1 TB NVMe system drive
- MSI RTX 3050 Ventus 2X 6G OC, installed initial GPU
- Corsair RM850e (2025), 850 W
- MUSETEX case

The MSI RTX 3060 Ventus 2X 12G OC V1 is a staged future primary GPU. It is not part of the current installed baseline.

### Initial software baseline

- Linux Mint 22.3 Cinnamon
- Full-disk LUKS encryption with LVM
- MSI firmware 2.A40
- Secure Boot enabled in the recorded post-install check
- Kernel 6.14.0-37-generic
- Recommended NVIDIA driver reported installed
- ChatGPT Desktop and OBS installed; Slack remains required but unconfirmed

The system was assembled and the operating system installed on 2026-11-28–29. It is bootable to the desktop according to the installation record. Thermal, memory, multi-display, backup/recovery, SSH, and full hardening acceptance remain open.

## Project direction history

The repository began as Project Cerberus and documented earlier hardware and OS proposals. Those proposals were superseded before the current deployed baseline:

- Linux Mint Cinnamon is the installed host OS; earlier Fedora KDE planning is obsolete.
- Ryzen 5 9600X and 32 GB RAM are the installed initial configuration; earlier Ryzen 9 9900X and 64 GB plans are obsolete.
- The installed initial GPU is the RTX 3050 6 GB; RTX 3060 12 GB is staged as a future primary GPU.
- The system drive is the installed 1 TB NVMe; earlier 2 TB plans are obsolete.
- MAIN-01 is being commissioned as the workstation and engineering/control node.
- The wider display plan and OBS/Twitch configuration remain future work; the last recorded setup used one monitor.
- DARKSTAR-NET design and SSH connectivity are not yet recorded as completed.

## Acceptance target

The initial operational acceptance is reached when hardware stability and temperatures, Linux updates and drivers, recovery, firewall policy, peripherals, intended displays, and required applications have been checked and documented. Authorized SSH routes must be tested independently. Streaming remains a later phase after the core workstation is stable.
