# MAIN-01 Commissioning Journal

## Entry 001 — Deployment baseline and commissioning handoff

**Date recorded:** 2026-12-05  
**System:** DARKSTAR-MAIN-01  
**Project record:** Project Cerberus build repository  
**Evidence cutoff:** On-device events documented below occurred on 2026-11-28 and 2026-11-29. This entry reconciles those records; it does not claim new machine-side changes on December 5.

### Objective

Record the first completed physical build and encrypted Linux Mint deployment, preserve the troubleshooting history, and identify the remaining commissioning work without presenting planned tasks as completed.

### Work completed

The initial workstation was assembled with the AMD Ryzen 5 9600X, MSI MAG B850 Tomahawk MAX WiFi motherboard, MSI MAG CORELIQUID A15 360 cooler, 32 GB DDR5 memory (2 × 16 GB), 1 TB NVMe system drive, Corsair RM850e (2025) 850 W power supply, MUSETEX case, and MSI RTX 3050 Ventus 2X 6G OC. The later RTX 3060 12 GB upgrade remains staged; the RTX 3050 is the currently recorded GPU.

Linux Mint 22.3 Cinnamon was installed to the NVMe drive with full-disk encryption (LUKS) and LVM. The recorded layout is a 512 MB EFI partition, a 1.7 GB ext4 /boot partition, and a 929.3 GB encrypted container holding the LVM root (927.4 GB ext4) and 1.9 GB swap. The installed hostname is `darkstar-main-01`.

The post-install record identifies kernel `6.14.0-37-generic`, MSI firmware `2.A40` dated 2025-06-19, x86-64 architecture, and Secure Boot enabled. The recommended NVIDIA driver was reported installed. ChatGPT Desktop and OBS were installed; ChatGPT was pinned to the panel. Slack remains a required application, but its installation is not confirmed in the available record.

### Troubleshooting and decisions

- **First video output:** The monitor showed the ViewSonic splash, then reported no input. The display cable was moved from the motherboard output to the RTX 3050. BIOS and installer output were later confirmed through the GPU HDMI port.
- **DRAM indicator / memory placement:** The DRAM debug light remained on with memory initially in slots 1 and 3. The memory was reseated in the recommended motherboard slots. The available record confirms later BIOS access, but does not include a separate memory stress-test result.
- **Cooling and fan wiring:** The AIO pump and fan hub connections were reviewed and changed during troubleshooting. The last recorded arrangement places the AIO connection on the CPU header and the hub on a SYS_FAN header. Confirm the physical wiring during the next inspection; no thermal acceptance test is recorded.
- **BIOS temperature observation:** CPU temperature was seen rising while in BIOS. No temperature values, duration, or final thermal test results were captured, so cooling performance remains unverified.
- **Power/POST recovery:** Power cycling and a long power-button hold were tried during early troubleshooting. The long hold did not shut the system down. Later BIOS and installer access established that the system could progress through startup.

These observations are recorded as symptoms and actions. They do not establish a root cause beyond the specific corrective change where output was confirmed.

### Validation recorded

- BIOS entry was confirmed.
- Linux Mint installer and BIOS video output were confirmed through the discrete GPU.
- Linux Mint installation completed with LUKS/LVM.
- `hostnamectl`, `lsblk`, and Secure Boot state were inspected after installation.
- The recommended NVIDIA driver installation and successful desktop appearance were reported by the owner.

No full hardware burn-in, memory stress test, multi-display test, backup restore, SSH test, or end-to-end security acceptance is recorded.

### Current handoff

The system has reached an installed, bootable desktop baseline. Remaining commissioning work includes integrating peripherals; completing the selected application set and Cinnamon preferences; checking updates, firewall policy, recovery material, and thermal stability; and validating the intended display setup.

Secure SSH is planned for three authorized paths: DARKSTAR-LT-01 to MAIN-01, MAIN-01 to Atlas v1, and DARKSTAR-LT-01 directly to Atlas v1. These paths have not been verified in the available record. The temporary network plan is MAIN-01 over Wi-Fi while its Ethernet connection is used by LT-01 until DARKSTAR-NET is ready. This is a temporary commissioning arrangement, not the final network design.

Streaming and broader ecosystem development remain later work. The system is not yet documented as fully hardened or accepted for primary-workstation cutover.

### Lessons

Early POST troubleshooting is easier to interpret when cable location, memory slot placement, debug indicators, fan-header changes, and video-output confirmation are captured as they happen. BIOS temperatures should be written down with their time and test conditions before making a thermal conclusion.

### Follow-up

1. Confirm final AIO and fan-hub wiring and record idle/load temperatures.
2. Complete peripheral and application setup, including Slack.
3. Confirm firewall configuration, updates, backup/recovery approach, and multi-display operation.
4. Configure and verify the three key-based SSH paths independently, including the LT-01 to Atlas administration path.
5. Record each validation result and unresolved issue before declaring commissioning complete.
