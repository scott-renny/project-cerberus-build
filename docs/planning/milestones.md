# Milestones

**System:** DARKSTAR-MAIN-01  
**Status:** Initial build and OS installation completed; commissioning remains in progress.  
**Evidence baseline:** Available on-device record through 2026-11-29.

## 1. Platform and hardware

- [x] Establish MAIN-01 as the Linux Mint workstation and DARKSTAR engineering/control system.
- [x] Assemble the initial configuration: Ryzen 5 9600X, MSI B850 Tomahawk MAX WiFi, 32 GB DDR5, 1 TB NVMe, MSI RTX 3050 6 GB, A15 360 AIO, RM850e 850 W, and MUSETEX case.
- [x] Record the staged RTX 3060 12 GB primary-GPU upgrade.
- [ ] Complete physical inspection of pump/fan wiring and case airflow.
- [ ] Record thermal validation with measured values and test conditions.
- [ ] Validate memory stability and document test coverage.

## 2. Firmware and operating system

- [x] Reach BIOS and installer through the discrete GPU.
- [x] Record MSI firmware version 2.A40.
- [x] Install Linux Mint 22.3 Cinnamon.
- [x] Install with full-disk LUKS encryption and LVM.
- [x] Record hostname, kernel, disk layout, and Secure Boot state.
- [x] Report installation of the recommended NVIDIA driver.
- [ ] Confirm current updates and driver version.
- [ ] Test recovery procedure without exposing recovery secrets.
- [ ] Recheck firewall configuration and record the actual policy.

## 3. Troubleshooting and application setup

- [x] Document the initial display no-input issue and GPU HDMI resolution.
- [x] Document the DRAM debug light and memory reseating.
- [x] Document fan/AIO wiring changes and the unresolved thermal check.
- [x] Install ChatGPT Desktop and OBS.
- [ ] Confirm Slack installation.
- [ ] Complete remaining application setup and Cinnamon preferences.
- [ ] Integrate peripherals.

## 4. Connectivity and security

- [ ] Use MAIN-01 Wi-Fi and move its Ethernet cable to LT-01 as a temporary arrangement until DARKSTAR-NET is ready.
- [ ] Establish key-based LT-01 → MAIN-01 SSH access.
- [ ] Establish key-based MAIN-01 → Atlas v1 SSH access.
- [ ] Preserve and verify direct key-based LT-01 → Atlas v1 access.
- [ ] Verify authorized access, account restrictions, and firewall scope before considering remote access complete.
- [ ] Validate backup and representative restore.
- [ ] Complete system hardening and record evidence.

## 5. Displays, workflows, and later deployment

- [ ] Validate the intended display setup; the last record documents one monitor.
- [ ] Complete the workstation workflow and development toolchain.
- [ ] Complete authorized DARKSTAR administration and dashboard integration.
- [ ] Configure OBS/Twitch streaming after the core system is stable.
- [ ] Complete acceptance review and document cutover readiness.

A checked item means the available record reports it completed. It does not imply that every related acceptance test has passed.
