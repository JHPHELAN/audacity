# NOTES 2026-12-20 — AUDACITY: NVMe (new EN600) not detected

Machine: AI session (Claude) on HankRearden, ssh to the rover. Continues
notes/NOTES-2026-12-19-pi5-nvme.md. Stormy side: JHPHELAN/stingray
notes/NOTES-2026-12-20-stormy-board-wont-boot.md. Incremental crash-guard note.

## User report (~12:35)
- Good board (8998fe4546fdecc1) + proven X1001 (its LED lights on Stormy's set) + AUDACITY's
  NEW EN600 + AUDACITY's SD: boots SD, does NOT see the SSD.
- Same board/X1001/ribbon with STORMY's EN600 instead: boots SD as AUDACITY and DOES see the
  SSD. X1001 LED only blinks briefly at boot with AUDACITY's SSD.
- User's theory: AUDACITY's SSD is unseen because it is blank.

## Read-only check 12:38 (AUDACITY's SSD installed)
- serial 8998fe4546fdecc1, EXT5V 5.18 V, throttled 0x0 (official PSU).
- "1000110000.pcie: link down"; lspci -nn only the BCM2712 bridge + RP1; no nvme device.
- ANALYSIS: a blank SSD is still detected -- PCIe link training and the NVMe controller do not
  depend on partitions/data; a blank drive shows in lspci as "Non-Volatile memory controller"
  and as /dev/nvme0n1 with no partitions (every new SSD starts blank). "link down" = no
  electrical PCIe link. With everything else identical and Stormy's SSD linking, the
  difference is AUDACITY's SSD itself: seating, a model/controller incompatibility, or DOA.
- Next: compare the two SSD labels; test AUDACITY's SSD in a USB-NVMe enclosure or a PC.

## VERDICT: AUDACITY's new EN600 is DEFECTIVE (DOA)
- User: the two SSD labels are IDENTICAL (same model).
- USB PCIe/NVMe adapter test: Stormy's SSD shows up, AUDACITY's does NOT.
- -> Not the Pi, X1001, ribbon or "blank": the drive is dead. Return/replace (Amazon/Ediloca).
  AUDACITY stays on its SD card until a replacement arrives.
