# MAIN-01 Commissioning Journal

## Entry 001 — Build, deployment, and commissioning record

**System:** DARKSTAR-MAIN-01  
**Earlier project name:** Project Cerberus  
**Event period covered:** 2026-11-28 through 2026-12-05  
**Status at last recorded check:** Installed and operating at the desktop; commissioning and acceptance remain in progress.

This entry records the hardware build, Linux deployment, software configuration, successful checks, problems and fixes, and open validation. “Completed” means the described action or check was recorded; it does not mean the complete workstation passed final acceptance.

### 1. Initial hardware baseline

- AMD Ryzen 5 9600X
- MSI MAG B850 Tomahawk MAX WiFi
- MSI MAG CORELIQUID A15 360
- 32 GB DDR5 (2 × 16 GB)
- 1 TB NVMe system drive
- MSI RTX 3050 Ventus 2X 6G OC
- Corsair RM850e (2025), 850 W
- MUSETEX case

The RTX 3050 is the installed initial GPU. The MSI RTX 3060 Ventus 2X 12G OC V1 remains a staged future primary GPU. Exact NVMe model was not recorded.

### 2. Installation media and first startup

The Linux Mint ISO checksum and Rufus signature were verified before the USB was used. Early checksum commands returned “path not found” because the ISO had not finished downloading and the assumed filename/path was not yet correct. After the download, the correct file was located and verified. The installer USB was a Lexar 64 GB drive.

At first startup, the monitor showed the ViewSonic splash and then reported no input. The DRAM debug light stayed on with the memory initially in slots 1 and 3. A long power-button hold did not shut the machine down; power cycling at the PSU was also used. HDMI was moved from the motherboard output to the discrete RTX 3050. BIOS and installer output were then visible through GPU HDMI. The memory was reseated in the recommended A2/B2 slots. BIOS access was subsequently confirmed.

The record establishes that video output worked through the GPU and the system entered BIOS. It does not establish why the original memory placement or video path produced the startup symptoms.

### 3. Cooling and firmware troubleshooting

The AIO pump began connected through the fan hub. During troubleshooting, its connection was moved to CPU_FAN1, then SYS_FAN1; the last recorded arrangement has the AIO connection on the CPU header and the fan hub on a SYS_FAN header. The radiator-fan lead and ARGB/fan-hub wiring were also reviewed. The exact result of each intermediate wiring arrangement was not separately recorded, so physically recheck the final wiring before relying on it.

The GPU fans were observed spinning. A later BIOS reading showed CPU temperature 42°C and motherboard temperature 32°C; both were assessed as normal at that time. CPU temperature had earlier been noted as rising in BIOS, which prompted continued cooling checks. No sustained-load temperature, pump-speed log, burn-in, or thermal acceptance test is recorded.

The BIOS audit recorded these settings as enabled: Fan Fail Warning, CPU Over Temperature Alert, System Power Fault Protection, SVM, IOMMU, and Pre-boot DMA Protection. MSI Driver Utility Installer was disabled. The settings were reported to persist after restart. Secure Boot was initially greyed out during the review; it was later enabled. The recorded post-install state also confirms Secure Boot enabled. The Canonical Master CA and a local module-signing key were enrolled for the selected NVIDIA driver path. Key material is intentionally excluded from this record.

### 4. Linux Mint installation and verification

Linux Mint 22.3 Cinnamon was installed on the 1 TB NVMe with full-disk encryption (LUKS) and LVM. The system hostname is `darkstar-main-01`.

Recorded layout:

| Partition or volume | Size | Role |
|---|---:|---|
| EFI system partition | 512 MB | FAT32, `/boot/efi` |
| `/boot` | 1.7 GB | ext4 |
| Encrypted container | 929.3 GB | LUKS container holding LVM |
| LVM root | 927.4 GB | ext4, mounted at `/` |
| LVM swap | 1.9 GB | swap |

The post-install record reports kernel `6.14.0-37-generic`, MSI firmware `2.A40` dated 2025-06-19, x86-64 architecture, and Secure Boot enabled. The recommended NVIDIA driver was installed and the desktop was reached. The system update backlog was cleared; `dpkg --audit` returned no findings, `apt check` passed, and `apt list --upgradable` showed no remaining packages at the recorded check.

### 5. Applications and developer tooling

Confirmed installed or launch-verified by the end of the recorded work:

- ChatGPT Desktop (`.deb` package; installed and pinned to the panel)
- Slack, Visual Studio Code, Git, VLC, Discord, and OBS Studio
- Flameshot
- LibreOffice
- GitHub CLI (`gh`) installed; GitHub authentication is still pending
- AWS CLI 2.43.3; the downloaded archive signature returned “Good signature.” GPG also reported that the key was not certified in the local trust database; no signature mismatch was reported.
- Azure CLI 2.94.0
- Tailscale 1.106.4; service enabled, but authentication deferred
- Virtual Machine Manager with QEMU/KVM
- Claude Desktop 18.35363.2; launch verified
- Claude Code 2.1.337; version verified after fixing PATH
- OpenRGB 1.1 AppImage
- Timeshift

Nmap and Zenmap were reported installed. Python/development tools and other reviewed utilities were part of the setup sequence, but versions and a complete package inventory were not captured.

Installation issues and unresolved package state:

- The first Slack download was an RPM package, which was not the correct package for Linux Mint. A `.deb` package was downloaded and installed.
- A Visual Studio Code `.tar.gz` download was initially selected; the official `.deb` path was then used, and VS Code was confirmed installed.
- A DBeaver search returned “no matching packages.” The official download route was discussed, but a completed DBeaver installation is not confirmed.
- Nextcloud/FileZilla and Remmina were discussed during setup; the final install state for these applications is not clear enough to claim.
- Docker was deliberately deferred for HOST-01 rather than installed on MAIN-01.
- GitHub, AWS, Azure, and Claude account authentication, plus Claude MCP/project permissions, remain pending.

### 6. KVM connection issue and correction

Virtual Machine Manager was installed and `libvirtd` was active, but the QEMU/KVM connection initially failed. The account lacked membership in the `libvirt` and `kvm` groups. The account was added to both groups and the system was restarted. The QEMU/KVM connection then succeeded.

This verifies the manager-to-hypervisor connection. Creating and booting a virtual machine, networking it, and testing snapshots or recovery remain unverified.

### 7. Backup and recovery

Timeshift was installed. Its first configuration selected the `/boot` partition by mistake, leaving no snapshot. The target was corrected to the encrypted root device (`dm-1`) with RSYNC. A first snapshot was created and verified.

This is a local system snapshot, not an independent backup. A restore test and independent backup target are still pending.

### 8. Display and desktop configuration

The system was first configured with one monitor; by the December 5 configuration session, two 1920×1080 monitors at 60 Hz were in use. The recorded X display layout places HDMI-1 at the left position and HDMI-0 at the right, with HDMI-0 primary.

The DARKSTAR desktop appearance was customized with a dual-monitor wallpaper, black/red theme, matching icons and window decorations, pointer theme, independent monitor taskbars, a digital clock/date, and a screenshot shortcut. Separate login and lock-screen images were selected. The power/display timeout was set to 15 minutes after a “Never” option was unavailable. The screenshot workflow initially failed twice; the user later obtained the screenshot, but the exact corrective step was not recorded.

A LightDM problem caused the login-screen wallpaper order to appear reversed across the monitors. Before changing configuration, `/etc/lightdm` was copied to a dated backup under `/root`. A persistent LightDM initialization script was then used to set the monitor order while preserving the NVIDIA setup. Restarting the display manager/rebooting verified the corrected order. The rollback approach was documented. The exact script contents are not reproduced here.

### 9. RGB lighting

OpenRGB 1.1 was run from its AppImage. Its udev rules were generated at `/etc/udev/rules.d/60-openrgb.rules`, then the rules were reloaded and triggered without errors. OpenRGB detected two Corsair DDR5 modules and an MSI Mystic Light controller.

The case fans were not supported as controllable devices. Several device/effect attempts made no visible change; setting a color also caused the fan lights to go out while the fan motors continued spinning. The final recorded state is a persistent red profile with autostart verified. Fan-light control remains limited; the loss of illumination did not indicate that the fans themselves stopped.

### 10. Current state and work still open

The system has a working, encrypted Linux Mint desktop; BIOS protections and Secure Boot/MOK setup were recorded; two-monitor use, the LightDM order correction, KVM connection, a first Timeshift snapshot, and the red RGB profile were verified.

The following are not complete in the available record:

- Full hardware stability and sustained-load thermal validation
- Memory and storage stress/health testing
- Backup restoration and an independent backup
- Final peripheral integration and full application inventory
- Authentication for GitHub, AWS, Azure, Tailscale, and Claude
- VM creation and workload validation
- Key-based SSH on LT-01 → MAIN-01, MAIN-01 → Atlas v1, and LT-01 → Atlas v1
- The temporary Wi-Fi/Ethernet handoff to LT-01
- Firewall policy review, full system hardening, and final acceptance
- The later Windows 10 file audit/migration
- Streaming setup and broader DARKSTAR ecosystem work

The host firewall is enabled, but its rules and the connections they allow or block have not been fully validated. The SSH routes and temporary network change are planned, not configured or tested. MAIN-01 is not yet documented as fully hardened or accepted for primary-workstation cutover.

### Related GitHub records

- [Hardware assembly and first POST](build-day.md)
- [Linux Mint deployment](../configuration/linux-mint.md)
- [Desktop, display, login, and RGB configuration](../configuration/desktop.md)
- [Portfolio journal entry](https://scott-renny.github.io/journal/building-darkstar-main-01.html)
