# Milestones

**System:** DARKSTAR-MAIN-01  
**Status:** Installed desktop; commissioning and acceptance in progress.  
**Evidence baseline:** User-confirmed work through 2026-12-05.

## 1. Hardware, firmware, and first POST

- [x] Assemble the initial Ryzen 5 9600X / 32 GB / 1 TB NVMe / RTX 3050 configuration.
- [x] Reach BIOS and installer video through the discrete GPU.
- [x] Correct initial RAM placement to the recommended A2/B2 slots and reach BIOS.
- [x] Record BIOS 2.A40 and the BIOS-protection settings.
- [x] Enable Secure Boot and enroll the needed CA/module-signing keys for the NVIDIA driver path.
- [ ] Complete memory stress testing and storage-health checks.
- [ ] Record sustained-load thermal results and confirm final cooler/fan wiring.

## 2. Linux Mint deployment

- [x] Verify Linux Mint 22.3 installation media and Rufus signature.
- [x] Install Linux Mint 22.3 Cinnamon with LUKS encryption and LVM.
- [x] Record the hostname, kernel, encrypted layout, firmware, and Secure Boot state.
- [x] Install the recommended NVIDIA driver and reach the desktop.
- [x] Clear the recorded package updates; `dpkg --audit`, `apt check`, and `apt list --upgradable` checks passed.
- [ ] Verify a recovery procedure without publishing secret material.

## 3. Applications and development environment

- [x] Install core desktop tools, including ChatGPT Desktop, Slack, VS Code, Git, VLC, Discord, and OBS Studio.
- [x] Install or verify recorded cloud/engineering tools, including GitHub CLI, AWS CLI 2.43.3, Azure CLI 2.94.0, and Claude Desktop/Code.
- [x] Install Virtual Machine Manager and verify QEMU/KVM connection after correcting group membership.
- [x] Install Tailscale 1.106.4 and enable its service.
- [ ] Complete GitHub, AWS, Azure, Tailscale, and Claude authentication/MCP permissions.
- [ ] Create and validate a VM; VM creation is not yet tested.
- [ ] Confirm any unresolved utilities (DBeaver, Nextcloud/FileZilla, Remmina) before treating them as installed.
- [x] Defer Docker on MAIN-01; it is planned for HOST-01.

## 4. Recovery and system protection

- [x] Correct Timeshift's initial `/boot` target selection to RSYNC on the encrypted root and create a first snapshot.
- [ ] Perform a Timeshift restore test.
- [ ] Configure and test an independent backup target.
- [ ] Review firewall policy and complete security hardening.
- [ ] Complete thermal, memory, and broader system acceptance tests.

## 5. Displays and desktop

- [x] Configure two 1920×1080 displays at 60 Hz.
- [x] Apply DARKSTAR wallpaper/theme, matching icons and pointer, independent panels, clock/date, and screenshot shortcut.
- [x] Select different login and lock-screen images.
- [x] Fix reversed LightDM display order with a persistent initialization script and verify after restart/reboot.
- [x] Configure and verify a persistent red OpenRGB profile with autostart; case-fan light control remains unsupported.
- [ ] Complete remaining Cinnamon workflow preferences and full peripheral integration.

## 6. Connectivity and broader deployment

- [ ] Configure and verify key-based LT-01 → MAIN-01 SSH.
- [ ] Configure and verify key-based MAIN-01 → Atlas v1 SSH.
- [ ] Preserve and verify direct LT-01 → Atlas v1 SSH.
- [ ] Apply the temporary MAIN-01 Wi-Fi / LT-01 Ethernet arrangement and test connectivity.
- [ ] Complete the Windows 10 data audit and migration after MAIN-01 commissioning.
- [ ] Configure streaming after core stability and security acceptance.
- [ ] Complete acceptance review and document cutover readiness.

A checked item records a completed action or check. It does not imply that every related system acceptance criterion has passed.
