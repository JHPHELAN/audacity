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

## Good board booted from the SD (no NVMe attached yet; user waiting for standoffs)
- serial 8998fe4546fdecc1, kernel 6.8.0-1068-raspi, 47 C idle, throttled 0x0.
- ADDRESSES MOVED with the board: eth0 2c:cf:67:96:ac:b2 = 192.168.68.71, wlan0
  2c:cf:67:96:ac:b3 = 192.168.68.54 (NOT .69: the .69 reservation is on the bad board's wlan0
  ..1f:50:28, now in Stormy). `ssh AUDACITY` (.69) fails -> used
  ssh -o HostKeyAlias=192.168.68.69 ubuntu@192.168.68.54 (same SD host key, nothing written to
  known_hosts). Fix later in the Deco app (step 5): .69 -> ..ac:b3.
- NVMe: not seen (1000110000.pcie link down) -- expected, X1001 not connected yet.

## Fan test (user request, 10:29) -- WORKS
- Fan DT status already "okay", pwm_fan + pwm_rp1 loaded, cooling_device0 pwm-fan, trips
  50 / 60 / 67.5 / 75 C. No config.txt line needed on AUDACITY.
- pwm1 0 -> 255: 7550, 7830 RPM; then the thermal governor (temp touched 50 C) set 75 ->
  ~2750 RPM; restored pwm1 0 -> 0 RPM at 47.7 C.
- Likely explanation for Stormy (DT fan "disabled" there with the same-size DTB): the Pi 5
  boot firmware enables cooling_fan only when it detects a fan on the header; Stormy's dead
  header -> not detected. Unconfirmed.
- User didn't see it spin in the 2 s burst -> 60 s hold (10:33:22-10:34:26, pwm1 re-written to
  255 every 0.5 s so the governor can't take it back): 8127 -> 9398 RPM, 51.0 -> 42.8 C. User
  confirmed visually "it's running". Handed back to auto (governor at pwm1 125 right after,
  steps down as it cools).

## Deco reservations (step 5)
- Deco app list (user, ~10:40): AUDACITY .69 2C-CF-67-1F-50-28; HANKREARDEN .70
  0C-37-96-83-AE-ED; LinuxBox .99 B8-2A-72-99-4F-41; Stingray .66 90-DE-80-10-12-A6 (dongle).
- CORRECTION to 12-14 notes: Stormy's wlan0 fallback .96 was NEVER a reservation (just a
  repeating DHCP lease).
- Asked the user: AUDACITY .69 -> MAC 2C-CF-67-96-AC-B3 (good board wlan0); optional new
  "Stingray-wlan0" .96 -> 2C-CF-67-1F-50-28. AUDACITY moves .54 -> .69 at its next reboot.
- DONE (user): old AUDACITY reservation (..1F-50-28) deleted; new reservations for BOTH of
  AUDACITY's new MACs: wlan0 2C-CF-67-96-AC-B3 = 192.168.68.54, eth0 2C-CF-67-96-AC-B2 =
  192.168.68.71 (the app pre-filled the current IPs; user chose to KEEP .54 rather than .69).
  No reservation for Stormy's wlan0 fallback (..1F-50-28) -> dynamic.
- After a reboot (11:01) the Deco gave .54 again (fresh 7200 s lease from 192.168.68.1); .69 is
  unused.
- HankRearden C:\Users\jhphe\.ssh\config (user OK): Host AUDACITY HostName .69 -> .54, plus
  `HostKeyAlias 192.168.68.69` (the host key is saved in known_hosts under .69 only; known_hosts
  untouched). `ssh AUDACITY` verified: AUDACITY, 8998fe4546fdecc1, .71 + .54. User updates
  PuTTY + FileZilla. context.txt Network section to update at close (.69 -> .54 / .71).
- Stormy's wlan0 fallback .96 is a STATIC address on Stormy itself (verified ~11:45): NM
  connection netplan-wlan0-H0bb1tH0l3, ipv4.method manual 192.168.68.96/22, raised/lowered by
  /usr/local/bin/wifi-watchdog.sh. That is why it is outside the Deco's .50-.79 reservation
  range and never appears in the Deco client list. NO reservation needed; it survived the board
  swap. (Tried first: Deco reservation for 2C-CF-67-1F-50-28 at .76 -> the app insisted on the
  stale label "AUDACITY" (it remembers names by MAC) -> abandoned.)
- User test: dongle + Ethernet unplugged -> Stormy fell back to wlan0 .96 (ssh OK, -48 dBm);
  replugged -> wlxUSB .66 back. Stormy eth0 now 192.168.68.69 (plain DHCP lease since the
  11:23 reboot; .69 was freed by AUDACITY's old reservation).
- Deco reservable range = .50-.79 (app rule).

## CLOSE-OUT (~14:30)
### RECAP
1. AUDACITY now runs on Stormy's old good Pi 5 board (8998fe4546fdecc1), booting the SD card;
   EEPROM already NVMe-first (0xf416, PCIE_PROBE=1). NVMe (X1001 + EN600) NOT attached yet --
   waiting for standoffs (480-pc assortment arriving 12-19).
2. Its Active Cooler WORKS (unlike Stormy's dead fan header): fan DT "okay" by default, 9400
   RPM held at full, auto from 50 C. No config.txt change needed.
3. Addresses: wlan0 .54 + eth0 .71, both Deco-reserved (kept .54, not .69).
   HankRearden ~/.ssh/config Host AUDACITY -> .54 + HostKeyAlias .69; PuTTY/FileZilla by user.
4. context.txt updated (board, cooler, EEPROM, network, ssh).
### NEXT (AUDACITY)
- Standoffs -> assemble the sandwich (fresh ribbon, latches; X1001 blue LED should light).
  Boot SD; check lspci/lsblk see nvme0n1.
- Before cloning: add to the SD's config.txt a [pi5] block with dtoverlay=uart0-pi5 +
  enable_uart=1 (RoboClaws on pins 8/10 via the ribbon); roboclaw_params.yaml device
  "/dev/ttyAMA0" (was /dev/serial1). Then copy SD -> NVMe, boot NVMe.
- Then the Pi 5 onto the rover + first real RoboClaw test (watch the 2.24 V RXD idle; verify
  stop_motors() on Ctrl-C).

## Evening (~20:30): AUDACITY sandwich assembled -- 2 problems
- User: assembled with difficulty; the PCIe ribbon gets in the way of the standoffs on that side.
  AUDACITY on a bench supply 16 V, 0.45 A, ~7.1 W. eth0 .71, wlan0 .54 (reservations work).
- Desktop popup "Raspberry Pi PMIC Monitor: Low voltage warning".
- Read-only check (up 8 min): throttled=0x50000 (under-voltage HAS occurred + throttling HAS
  occurred; not active at that instant); EXT5V_V 4.788 V at idle; kernel "hwmon3: Undervoltage
  detected!" 5x from 390 s to 503 s (each ~2-4 s); 3V3 3.33, 1V8 1.80, core 0.805 V; temp 48.8 C.
  usb_max_current_enable=1, PSU_MAX_CURRENT=5000.
- NVMe NOT seen: lsblk only mmcblk0, "1000110000.pcie: link down" at boot (same signature as
  Stormy 12-18 = ribbon contact).
- User: power path = bench 16 V -> OSR PCB -> its 5 V regulator -> USB-C -> Pi (no USB-PD
  handshake). EN600 SSD's own blue LED lit, X1001 LED NOT lit.
- User reseated the ribbon + switched to the OFFICIAL Pi 5 27 W supply (20:55): EXT5V 5.191 V,
  throttled 0x0, 0 undervoltage messages -> the low-voltage problem is the OSR regulator path
  (5.0 V nominal, 4.79 V at the Pi). To fix before AUDACITY runs off the rover battery.
- NVMe STILL not seen: "1000110000.pcie: link down"; lsblk only mmcblk0. (The kernel does probe
  the connector -- same as on Stormy, where the same Ubuntu config linked up at 5 GT/s once the
  ribbon was good -- so this is hardware: ribbon / X1001 / EN600.)
- Reference (user, Stormy's WORKING sandwich): NO light on the X1001, only the EDILOCA's blue
  LED. So "X1001 LED off" is NORMAL; the EN600 LED = power reaches the SSD. (Corrects the 12-18
  "X1001 blue LED lit" wording: that light was the EN600's.) AUDACITY: EN600 lit -> power OK,
  PCIe data link not forming -> ribbon seating/orientation most likely. User shutting down to
  re-assess the ribbon (~21:05).
- CORRECTION (user misread): Stormy's WORKING sandwich = X1001 LED ON, EN600 LED OFF.
  AUDACITY = the OPPOSITE (EN600 ON, X1001 OFF) -> AUDACITY's state is NOT normal.
- 21:12 (ribbon re-checked, "looks correct"; official PSU on the Pi + OSR PCB bench power on):
  EXT5V 5.188 V, throttled 0x0, 0 undervoltage; still "link down", only mmcblk0.
- Suggested next check: EN600 fully seated in the X1001 M.2 slot + the X1001-end latch; then
  swap parts one at a time with Stormy's known-good set (ribbon first).
- Open question: does the OSR PCB's 5 V also reach the Pi through the 40-pin ribbon? If yes,
  PCB power + the official USB-C supply = two 5 V sources in parallel (OK briefly on the bench,
  not as a setup).
- ~21:20 user: the OSR PCB is very hard to access -> removing the Pi/NVMe sandwich to work on it
  in isolation (bench, official PSU). Stopped for the day.

## EVENING CLOSE-OUT
### RECAP (evening)
1. Sandwich assembled with standoffs (the PCIe ribbon crowds the standoffs on one side).
2. Undervoltage on the OSR power path (bench 16 V -> OSR PCB regulator -> USB-C): EXT5V 4.79 V
   idle, 5 "Undervoltage detected" events in 2 min, throttled 0x50000. Official 27 W PSU:
   5.19 V, 0x0. Do NOT clone SD -> NVMe or run ROS on the OSR path until it is fixed.
3. NVMe not detected ("link down") after a ribbon re-check; LED pattern is the opposite of
   Stormy's working one (Stormy: X1001 ON / EN600 OFF; AUDACITY: X1001 OFF / EN600 ON).
### NEXT (AUDACITY)
- On the bench, sandwich out of the rover, official PSU only: reseat the EN600 in the M.2 slot,
  check both ribbon ends; if still "link down", swap ribbon / X1001 / EN600 one at a time with
  Stormy's known-good set. Goal = X1001 LED on, lsblk shows nvme0n1.
- Then config.txt [pi5] uart0-pi5 + enable_uart=1 and roboclaw_params /dev/ttyAMA0 on the SD,
  copy SD -> NVMe, boot NVMe.
- Power: a 5.1-5.2 V supply to the Pi on the rover (OSR's regulator path sags to 4.79 V);
  answer whether the 40-pin ribbon carries the OSR 5 V to the Pi.
