# Hardware Assembly and First-POST Record

**System:** DARKSTAR-MAIN-01  
**Project repository:** Project Cerberus build  
**Assembly period:** 2026-11-28 to 2026-11-29  
**Status:** Initial assembly and operating-system installation completed; commissioning remains in progress.

## Installed initial configuration

| Component | Recorded configuration |
|---|---|
| CPU | AMD Ryzen 5 9600X |
| Motherboard | MSI MAG B850 Tomahawk MAX WiFi |
| Cooler | MSI MAG CORELIQUID A15 360 |
| Memory | 32 GB DDR5 (2 × 16 GB) |
| System drive | 1 TB NVMe |
| GPU | MSI RTX 3050 Ventus 2X 6G OC |
| Power supply | Corsair RM850e (2025), 850 W |
| Case | MUSETEX |

The RTX 3050 is the installed initial GPU. The MSI RTX 3060 Ventus 2X 12G OC V1 is a later staged upgrade, not part of the current baseline.

## Assembly and startup record

| Step | Outcome | Notes |
|---|---|---|
| Initial hardware assembly | Completed | Initial configuration assembled with the RTX 3050 installed. |
| First display output | Resolved | ViewSonic splash appeared, followed by “no input.” HDMI was moved from motherboard output to the discrete GPU; BIOS and installer output were subsequently confirmed through GPU HDMI. |
| Memory placement | Corrected | DRAM debug light remained on with memory initially in slots 1 and 3. Memory was reseated in the motherboard-recommended slots. Later BIOS access was confirmed; no memory stress-test result is recorded. |
| Fan/AIO wiring | Adjusted | Connections were reviewed during troubleshooting. Last recorded arrangement: AIO on the CPU header and the fan hub on a SYS_FAN header. Recheck physical wiring before treating it as verified. |
| BIOS access | Confirmed | BIOS entry was reached. CPU temperature was observed rising in BIOS; values and conditions were not recorded, so thermal acceptance remains open. |
| Linux installation | Completed | Linux Mint 22.3 Cinnamon installed with full-disk encryption and LVM. See [Linux Mint deployment](../configuration/linux-mint.md). |

## Issues, actions, and verification

### Display showed “no input”

The monitor initially showed the ViewSonic splash and then lost input. HDMI was moved from the motherboard to the discrete GPU. BIOS and installer output were later visible through the GPU HDMI connection. This verified the chosen output path at that time; it does not replace later checks of every GPU port or display.

### DRAM debug light remained on

The memory was initially installed in slots 1 and 3. After the DRAM debug light remained on, it was reseated in the motherboard-recommended slots. BIOS access was later confirmed. The exact memory-test coverage and cause of the initial indicator are not established by the available record.

### Cooling connections were revised

The AIO pump and fan-hub wiring were changed during troubleshooting. The last recorded arrangement places the AIO lead on the CPU header and the hub on a SYS_FAN header. CPU temperature was seen rising in BIOS, but no numeric readings or completed stress/thermal test were recorded. Do not mark cooling validation complete until measured.

### Power-button hold did not shut down the system

A long power-button hold was attempted during early troubleshooting and did not shut the system down. Power cycling was also used. Later BIOS and installer access confirmed that startup could proceed. The available record does not establish the cause of the unsuccessful shutdown attempt.

## Follow-up checks

- Reconfirm pump and fan operation in firmware and Linux.
- Record idle and sustained-load temperatures with test conditions.
- Run an appropriate memory validation and document its result.
- Confirm cold boot, GPU driver behavior, and each display output as peripherals are added.
- Preserve sanitized photographs only after checking them for serial numbers and other identifying details.

See the [commissioning journal](commissioning-journal.md) for the installation baseline and remaining system-level work.
