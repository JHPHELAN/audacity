# NOTES 2026-12-23 — AUDACITY: replacement X1001 + EN600 #3 + longer PCIe ribbons

Machine: AI session (Claude) on HankRearden, ssh to the rover. Continues
notes/NOTES-2026-12-21-new-pi5-stack-proven.md. Incremental crash-guard note.

## User report
- Arrived today: replacement Geekworm X1001, replacement EDILOCA EN600 (#3), longer PCIe ribbons.
- Running now in isolation: Pi 5 (29b1c8) + 52Pi PD power board + SD card. No OSR PCB, no rover
  power, no X1001, no SSD.

## Baseline, bare stack (~up 14 min, read-only)
- AUDACITY, serial 29b1c83e46869c45. EXT5V 5.092 V, throttled 0x0, 49.9 C.
- lspci: only the BCM2712 bridge + RP1 (no PCIe device); no /dev/nvme* (as expected).
- Plan (from 12-21): fit the new X1001 + longer ribbon with NO SSD, meter the M.2 slot's 3.3 V,
  only then fit SSD #3 and copy SD -> NVMe.
