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

## AUDACITY stack layout (user correction -- NOT like Stormy's)
- Bottom -> top: 52Pi PD power board, X1001 + EN600, Pi 5 ON TOP.
- The Pi MUST be the top of the stack, held with SMALL screws (standoffs on top would crowd out
  the full 40-pin GPIO ribbon cable to the OSR PCB; Stormy has no such ribbon).
- The short PCIe FFC (Pi -> X1001) forces the SSD to sit BELOW the Pi.
- The 52Pi's longer USB C-C power cable arcs around the SSD up to the Pi.
- The OSR PCB ribbon fits with the Active Cooler in place (user). Cooler installed next; then
  re-check PCIe link/lspci, fan, temp.

## After the Active Cooler install (~18:20 boot) -- SSD NOT READY
- User: cooler in, fan ran at boot, boot was SLOW. Same IPs.
- Boot took 2 min 10 s in the KERNEL (normal is seconds): dmesg 128.68 s
  "nvme nvme0: Device not ready; aborting initialisation, CSTS=0x0" -> the kernel waited ~2 min
  for the SSD's controller and gave up. /dev/nvme0n1 does not exist.
- PCIe itself is CLEAN: "link up, 5.0 GT/s PCIe x1", lspci still lists the MAXIO MAP1202, no
  correctable/uncorrectable errors. So the ribbon carries data; the SSD's controller just never
  reported ready (CSTS=0 = never started). Typical causes: SSD power, SSD/M.2 seating, or a stuck
  controller that a full power-off clears.
- Fan: OK and automatic -- pwm-fan cooling_device0 0/4, pwm 0 at 47.2 C (fan off below 50 C;
  the spin at boot is normal). Ubuntu found the fan without a config.txt line on this board.
- Power still good: EXT5V 5.09 V, throttled 0x0.
- Next: full cold power cycle (shutdown, unplug the 52Pi power 30 s); watch the X1001 LED.
- User: the PREVIOUS shutdown (before the cooler install) HUNG at the "target power off" screen
  and never reached full power-off. This shutdown (~18:24) completed normally: HDMI blank, green
  LED off. Now unplugged for the cold power cycle.

## Cold power cycle (unplugged 30 s, booted ~18:26) -- SAME FAILURE
- User: X1001 LED ON constantly, Pi green; boot showed a udev-queue timeout, then the desktop.
- dmesg identical: link up 5.0 GT/s x1, then 128.68 s "Device not ready; aborting
  initialisation, CSTS=0x0"; no /dev/nvme*. Kernel stage 2 min 10 s again (the udev timeout the
  user saw = the same ~2 min wait for the SSD). EXT5V 5.07 V, throttled 0x0, 48.3 C.
- -> NOT a stuck controller (survives a full power-off). The only change since it worked
  (446 MB/s at 17:50) is the Active Cooler install. Suspect PHYSICAL: the cooler's two spring
  push-pins come out the UNDERSIDE of the Pi, which (Pi on top) faces the X1001 + SSD below --
  they may press on / short the SSD or X1001, or pressing them in flexed the stack and unseated
  the SSD in its M.2 slot.

## Inspect + reseat (booted ~18:46) -- SAME FAILURE (3rd boot in a row)
- User: cooler anchors do NOT touch the PCIe side; PCIe ribbon reseated; SSD reseated;
  reassembled. Boot again waited on the udev queue; desktop; no NVMe in lsblk.
- dmesg identical: link up 5.0 GT/s x1, lspci lists the MAP1202, 128.69 s "Device not ready;
  aborting initialisation, CSTS=0x0". EXT5V 5.08 V, throttled 0x0.
- Journals of the earlier boots: the working boot (17:27-18:08) logged nothing bad about nvme;
  its hung shutdown is not visible (the journal stops before the final power-off on every boot).
- Next: isolate SSD vs Pi side -> the SSD back in the USB-NVMe adapter on HankRearden (Disk
  Management showed it as Disk 1 before the build). Do NOT initialize.

## USB adapter test (~19:00) -- SSD #2 DEAD
- User: EN600 #2 in the USB-NVMe adapter on HankRearden -> NO Disk 1 (it showed as Disk 1 before
  the build). -> Replacement EN600 has died too: 2 of 2 EN600s dead in AUDACITY's stack.
- Pattern: #2 was PROVEN alive (Windows adapter, then 446 MB/s on the Pi at 17:50) and died in
  AUDACITY's stack between 17:50 and the 18:20 boot (the window holding the hung 18:08 shutdown
  and the cooler install). #1 (12-19) was never seen working on AUDACITY: it sat in AUDACITY's
  stack on the OSR power path (bench 16 V -> OSR PCB 5 V regulator, 4.79 V undervoltage) with the
  40-pin ribbon to the OSR PCB, then failed the adapter test 12-20. Stormy's identical EN600 has
  run for days on Stormy's X1001.
- -> The brand/model is not the suspect (Stormy proves the EN600 works on a Pi 5). Suspect
  something in AUDACITY's stack that KILLS SSDs: the X1001's 3.3 V supply to the M.2 slot, or
  OSR PCB voltage reaching the Pi through the 40-pin ribbon (open question since 12-19).
  Do NOT fit a 3rd SSD until found.
- User: AUDACITY's stack has stayed ISOLATED today -- never connected to the OSR PCB or its power.
  -> OSR backfeed is ruled out for SSD #2.
- User then saw Disk Management show "Disk 1, Unknown, Not Initialized". Read-only check on
  HankRearden (PowerShell Win32_DiskDrive): Disk 1 = "ANYOYO EC-6607 USB Device" (Realtek RTL9210
  bridge, USB 0bda:9210), MediaLoaded False, Size 0, serial 0000000000000000; Get-Disk lists
  only the laptop's Samsung. -> That Disk 1 is the EMPTY ADAPTER (the bridge chip alone), not the
  SSD. The SSD behind it still does not answer.
- User: Disk Management Disk 1 shows NO size, just "Unknown" -> confirmed empty adapter; SSD #2 is
  DEAD (return it like #1).
- User: SAME X1001 board held both dead SSDs (#1 on 12-19/20, #2 today).
- ANALYSIS: the common factor across both deaths is AUDACITY's X1001 (+ its PCIe ribbon). Not the
  Pi (#1 died on board 8998fe, #2 on the new 29b1c8 board), not the 52Pi (#1 never ran on it),
  not the OSR PCB (#2 never connected), not the EN600 model (Stormy's EN600 has run for days on
  Stormy's X1001). (Stormy's EN600 sat briefly in this X1001 on 12-20 and survived, so the fault
  is not instant -- e.g. a power-up/power-off event; #2 died across the hung 18:08 shutdown.)
- RECOMMENDATION: a different SSD brand is NOT the fix. Retire this X1001 + ribbon; replace them;
  never put Stormy's SSD in this X1001 again. Meter a new X1001's SSD 3.3 V (no SSD fitted)
  before risking a third SSD.

## CLOSE-OUT (~19:30)
### RECAP
1. NEW Pi 5 board 29b1c83e46869c45 (Rev 1.1, 8 GB) is AUDACITY's: boots the SD, Active Cooler
   fitted and automatic (47-48 C idle vs 56 C without), 52Pi PD power EXT5V 5.07-5.09 V,
   throttled 0x0. eth0 .72 / wlan0 .73 (plain DHCP). EEPROM still factory.
2. Stack layout recorded (Pi on top with small screws for the OSR GPIO ribbon; SSD below).
3. Replacement EN600 (#2) worked (446 MB/s) then died after the hung 18:08 shutdown / cooler
   install. Both dead SSDs shared one X1001 + ribbon -> retired as suspect.
4. Dead-SSD signature learned: link up, then ~128 s "Device not ready ... CSTS=0x0" (2-min boot
   stall, "udev queue" timeout); in the ANYOYO adapter Disk Management shows "Unknown", no size.
### NEXT (AUDACITY)
- Return EN600 #2. Order a new X1001 + ribbon; meter its SSD 3.3 V (no SSD) before fitting SSD #3.
- Without an SSD, on the SD: EEPROM 0xf416 / PCIE_PROBE=1 / PSU_MAX_CURRENT=5000; Deco
  reservations for 88:a2:9e:7b:1a:c8/c9; HankRearden ~/.ssh/config HostName .54 -> new address.
- User decision: RETURN BOTH (SSD #2 + the suspect X1001) and get a LONGER PCIe (Pi -> X1001)
  ribbon -- the stock ones have been VERY tight in AUDACITY's Pi-on-top stack. A ribbon under
  tension can lose contact intermittently (PCIe reset/power lines) -- a plausible part of why
  SSDs fail here. Buying note: 16-pin, 0.5 mm pitch FFC; match the ORIGINAL's contact
  orientation (same-side vs opposite-side contacts at the two ends) -- compare against the old one.

## Evening: SD-card-only work (52Pi + SD, no X1001)
- 19:38 up: serial 29b1c8, eth0 .72 / wlan0 .73, EXT5V 5.10 V, throttled 0x0, 36.7 C, fast boot
  (no SSD wait).
- BOOTLOADER (user OK): sudo rpi-eeprom-config --apply with BOOT_UART=1, BOOT_ORDER=0xf416,
  NET_INSTALL_AT_POWER_ON=1, PCIE_PROBE=1, PSU_MAX_CURRENT=5000 -> flashrom VERIFY SUCCESS (the
  Pi 5 writes the EEPROM immediately), rebooted 19:42. Verified: bootloader 2025-06-13 ->
  2025-12-08 (1765222194, "up to date"), config as above, throttled 0x0, EXT5V 5.09 V, same IPs.
- DECO (user): reserved board 29b1c8 wlan0 88-A2-9E-7B-1A-C9 = .73 and eth0 88-A2-9E-7B-1A-C8 =
  .72; the Deco list shows 3 "AUDACITY" entries (old .54 for board 8998fe's wlan0 unused; the
  .71 reservation serves Stormy's eth0 on board 8998fe).
- HankRearden C:\Users\jhphe\.ssh\config (user OK) Host AUDACITY: HostName .54 -> .73 (wlan0),
  HostKeyAlias .69 kept. `ssh AUDACITY` verified (AUDACITY, 29b1c8, via 192.168.68.73).
  User updated PuTTY + FileZilla to .73.
- ROBOCLAW SERIAL PREP (user OK): AUDACITY /boot/firmware/config.txt (backup
  config.txt.bak-20261221) appended "[pi5] / # comment / dtoverlay=uart0-pi5 / [all]" (no
  enable_uart: Stormy's uart4 works with the overlay alone, and no console is on that port).
  osr-rover-code audacity/jazzy a005955: roboclaw_params.yaml line 7 device "/dev/serial1" ->
  "/dev/ttyAMA0" (Ubuntu on the Pi 5 has no /dev/serial* names). Workspace is symlink-install
  (installed yaml -> src), so no rebuild. ~/audacity on the Pi fast-forwarded to 6d21d34.
- Rebooted 19:55: /dev/ttyAMA0 (dialout) present = "1f00030000.serial: ttyAMA0 ... PL011 AXI";
  serial-getty@ttyAMA0 inactive, no process holds it; throttled 0x0. RoboClaw test waits for
  the OSR PCB hookup. (pinctrl is not installed on AUDACITY.)
- FOXGLOVE (user request): apt install ros-jazzy-foxglove-bridge 3.6.3 (ROS stable channel) on
  AUDACITY. Test: ros2 launch foxglove_bridge foxglove_bridge_launch.xml -> "Server listening on
  port 8765" (0.0.0.0); stopped after 15 s. HankRearden Foxglove app -> ws://192.168.68.73:8765.
- NOMACHINE (user request) -- NOT installed, needs a decision: the only download now is
  "NoMachine Personal Edition" 10.3.10 arm64 (Pi 5, Ubuntu 24.04), which must be ACTIVATED with a
  paid subscription or a 14-day trial before it accepts connections. The free 9.11.7 that
  LinuxBox (9.11.7-3) and HankRearden (9.11.7.0) run is gone for arm64 (404). AUDACITY's desktop
  is GNOME on Wayland (gdm WaylandEnable not set). Free alternative: Ubuntu's built-in GNOME
  Remote Desktop (RDP) + Windows Remote Desktop Connection.
- USER DECISION: NO NoMachine on AUDACITY; use Ubuntu's built-in Remote Desktop (RDP, Windows
  "Remote Desktop Connection") as needed -- not set up yet.
- CHROMIUM (user request): sudo snap install chromium -> 159.0.8154.112 rev 3623 (Canonical,
  latest/stable), /snap/bin/chromium (on 24.04 Chromium is snap-only).
- User: NoMachine won't show the subscription price until you create an account -> "Nuts to
  that!" -> NoMachine dropped for AUDACITY.

## CLOSE-OUT 2 (~20:20)
- context.txt (user OK): EEPROM done (bootloader 2025-12-08, 0xf416 / PCIE_PROBE / PSU 5000);
  Pi 5 SD software (a005955, uart0-pi5, foxglove_bridge, Chromium, Remote Desktop instead of
  NoMachine); RoboClaw device /dev/ttyAMA0; ssh HostName .73; Deco reservations .72/.73.
- Pushed: osr-rover-code audacity/jazzy a005955 (from AUDACITY to the JHPHELAN fork); this repo.
### NEXT (AUDACITY)
- Return SSD #2 + the X1001. New X1001 + LONGER PCIe ribbon; meter its SSD 3.3 V before SSD #3;
  then copy SD -> NVMe.
- First RoboClaw test on /dev/ttyAMA0 once the stack is connected to the OSR PCB (52Pi power on
  the rover's battery path still to test).
