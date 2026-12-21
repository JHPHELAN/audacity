# NOTES 2026-12-21 — AUDACITY: new Pi 5 + replacement EN600 stack proven (before cooler)

Machine: AI session (Claude) on HankRearden, ssh to the rover. Continues
notes/NOTES-2026-12-20-nvme-not-detected.md. Incremental crash-guard note.

## User report
- Parts arrived. Stack assembled and running: 52Pi PD power board, NEW Raspberry Pi 5 8GB,
  Geekworm X1001, replacement EDILOCA EN600 PRO 256GB. Active Cooler NOT yet installed (user
  wants to prove the stack and ribbon room first).
- SSD pre-tested on Windows in the USB-NVMe adapter: Disk Management saw it as Disk 1 and
  offered to initialize -> user backed off (correct; the SD -> NVMe copy writes the partitions).
- AUDACITY: eth0 .72, wlan0 .73 (DHCP, not reserved yet); lsblk shows nvme0n1 238.5G, no
  partitions.

## Read-only checks (~17:50, up 23 min, ssh ubuntu@192.168.68.72 with HostKeyAlias .69)
- NEW BOARD: Raspberry Pi 5 Model B Rev 1.1, serial 29b1c83e46869c45,
  eth0 88:a2:9e:7b:1a:c8 (.72), wlan0 88:a2:9e:7b:1a:c9 (.73).
- Power (52Pi PD board): EXT5V 5.09 V, throttled 0x0 (OSR regulator path was 4.79 V on 12-19).
- Temp 56.0 C idle with NO cooler (55.4 C after the read test).
- PCIe: dmesg "1000110000.pcie: link up, 5.0 GT/s PCIe x1"; lspci 01:00.0 MAXIO MAP1202
  (DRAM-less) [1e4b:1202]; LnkSta 5GT/s x1 (Gen 2 default; drive capable of Gen3 x4).
  Model "EDILOCA EN600Pro 256GB", firmware SN15259. blkid: no signature (blank, as expected).
- Read test: sudo dd if=/dev/nvme0n1 of=/dev/null bs=1M count=2000 iflag=direct ->
  2.1 GB in 4.70 s = 446 MB/s (about the max for Gen 2 x1). No nvme/pcie errors in dmesg (only
  the boot-time "AER: enabled" lines).
- EEPROM = FACTORY: BOOT_ORDER=0xf461 (SD first), no PCIE_PROBE, no PSU_MAX_CURRENT -> set
  0xf416 / PCIE_PROBE=1 / PSU_MAX_CURRENT=5000 later (per-board setting).
- config.txt: no pcie / fan / uart lines yet.
- VERDICT: stack PROVEN electrically (link, enumeration, 2 GB transfer, power) before the cooler.
  The same stack WITH an Active Cooler under the X1001 has run on Stormy (board 8998fe) since
  12-18, so ribbon room is proven. The risk is re-seating the ribbon when un-stacking to fit the
  cooler (cause of the 12-18 link-down on Stormy) -> re-run the lspci/dmesg check after.
