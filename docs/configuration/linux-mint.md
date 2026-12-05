# Linux Mint Cinnamon Deployment Record

**System:** DARKSTAR-MAIN-01  
**Deployment date:** 2026-11-29  
**Status:** Installed and bootable; system commissioning is still underway.

## Installation media

- Target: Linux Mint 22.3 Cinnamon
- ISO checksum: verified against the recorded SHA-256 value before media creation
- Rufus: version 4.16; signature verification was recorded
- USB: Lexar 64 GB

The exact full checksum and USB identifier are intentionally not reproduced here.

## Installed system

- Hostname: `darkstar-main-01`
- Operating system: Linux Mint 22.3 Cinnamon
- Kernel recorded after installation: `6.14.0-37-generic`
- Architecture: x86-64
- Motherboard: MSI MAG B850 Tomahawk MAX WiFi (MS-7E62)
- BIOS/UEFI: MSI version `2.A40`, dated 2025-06-19
- Secure Boot: enabled
- NVIDIA: owner reported the recommended driver installed

## Disk layout

Installation used full-disk encryption (LUKS) with LVM on the 1 TB NVMe device:

| Partition or volume | Recorded size | Format / role |
|---|---:|---|
| EFI system partition | 512 MB | FAT32, mounted at `/boot/efi` |
| `/boot` | 1.7 GB | ext4 |
| LUKS container | 929.3 GB | Holds the LVM volume group |
| LVM root | 927.4 GB | ext4, mounted at `/` |
| LVM swap | 1.9 GB | Swap |

The encrypted root configuration is recorded as installed. No recovery-key value or other secret belongs in this public repository.

## Applications recorded

- ChatGPT Desktop package installed and pinned to the panel
- OBS installed
- Slack is required, but installation is not confirmed in the available record

Application setup and Cinnamon customization remain in progress.

## Issues and observations

During first startup, the monitor showed the ViewSonic splash and then “no input.” Moving HDMI to the discrete RTX 3050 output restored visible BIOS and installer output. Memory was initially in slots 1 and 3 while the DRAM debug light remained on; it was reseated in the motherboard-recommended slots and BIOS access was later confirmed. The AIO/fan-hub wiring was adjusted during troubleshooting. CPU temperature was seen rising in BIOS, but readings and thermal test results were not captured.

See [hardware assembly and first POST](../build/build-day.md) for the detailed troubleshooting record.

## Remaining deployment and acceptance work

- Confirm updates and installed application versions.
- Recheck Secure Boot, NVIDIA driver operation, firewall policy, and recovery procedure.
- Confirm AIO/pump/fan operation and capture thermal readings under defined conditions.
- Complete peripheral integration, Cinnamon preferences, and multi-display validation.
- Complete backups and a representative recovery test.
- Configure and independently verify the planned key-based SSH paths: LT-01 to MAIN-01, MAIN-01 to Atlas v1, and LT-01 directly to Atlas v1.
- Record temporary Wi-Fi/Ethernet commissioning behavior without treating it as the final DARKSTAR-NET design.
- Defer streaming setup until the system is otherwise stable.

Do not mark the workstation hardened or fully accepted until the relevant checks have been performed and recorded.
