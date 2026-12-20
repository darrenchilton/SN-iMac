# SN iMac — Machine Reference

Current hardware and configuration of the monitored machine. History and incidents live in `SYSTEM_NOTES.md`.

## Hardware
- **Model**: iMac19,1 (27-inch, 2019)
- **Hostname**: SNiMac ("Slavica's iMac")
- **Processor**: 3 GHz 6-Core Intel Core i5
- **Memory**: 64 GB 2666 MHz DDR4 — matched OWC 32 GB + 32 GB, 2 of 4 slots populated (since 2025-12-15; previously 72 GB mixed 32+32+4+4)
- **Graphics**: Radeon Pro 570X 4 GB
- **Internal storage**: Fusion Drive (27.6 GB SSD + 1 TB HDD) — failed, not bootable, not in use
- **macOS**: Sequoia 15.8.4 (reinstalled in place 2026-12-20). Earlier notes labelled this "Sonoma 15.7.2"; version 15 is Sequoia.

## Boot drive
- **Drive**: SanDisk Professional PRO-G40 1 TB external SSD
- **Connection**: Thunderbolt 3
- **Rated speed**: 3000 MB/s read, 2700 MB/s write
- **Installed**: 2025-11-01, all data restored from Time Machine
- **Backup**: Time Machine backs up the external SSD only

## Why external boot
- Internal Fusion Drive failed: system volume seal broken, macOS could not be reinstalled, severe slowdown before failure.

## Known hardware concerns
- RTC clock drift (~45–54 ppm) found 2025-12-09; SMC reset 2025-12-11, PRAM reset 2025-12-15. Tracked by v3.4.0 clock-drift monitoring.
- GPU timeouts / watchdog panics (Dec 2025), partly attributed to Chrome hardware acceleration.
- iMessage/FaceTime device validation failure (2026-12-19), fixed by an in-place macOS reinstall — see SYSTEM_NOTES.

## Remote access
- Tailscale (see `tailscale-setup.md`), AnyDesk.
