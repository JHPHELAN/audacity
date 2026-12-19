# NOTES 2026-12-19 — AUDACITY: good Pi 5 board + X1001/EN600 NVMe ("AUDACITY sandwich")

Machine: AI session (Claude) on HankRearden (stingray-repo window), ssh to the rover.
Incremental crash-guard note. Stormy side of the board swap: JHPHELAN/stingray
notes/NOTES-2026-12-18-pi5-board-swap-nvme.md (Stormy boots NVMe on the bad-pin board; its
fan header is dead).

## Startup state
- audacity main f921d57 = GitHub. stingray main 1837d79 pushed (12-18 close-out).
- AUDACITY gets Stormy's old GOOD board (serial 8998fe4546fdecc1, Active Cooler fitted, EEPROM
  BOOT_ORDER 0xf416 NVMe-first, PCIE_PROBE=1, PSU_MAX_CURRENT=5000) + new Geekworm X1001 +
  Ediloca EN600 PRO. SD card (Pi 5 Ubuntu 24.04 + Jazzy + audacity/jazzy work) stays in to
  boot first; then copy SD -> NVMe.
- Lessons from Stormy (12-18): a bad/badly seated ribbon = X1001 blue LED off + "failed to
  open device 'nvme'" + dmesg "1000110000.pcie: link down"; fixed by a fresh ribbon + restack.
  Ubuntu's Pi 5 DTB has the fan DISABLED -> add dtparam=cooling_fan=on to config.txt [pi5]
  (AUDACITY's SD config.txt lacks it too; plan: add with the uart0-pi5 block before cloning).
