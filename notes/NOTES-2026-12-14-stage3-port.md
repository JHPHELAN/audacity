# NOTES 2026-12-14 — AUDACITY Stage 3: code to the Pi 5, port to Jazzy

Machine: AI session (Claude) on HankRearden, opened in the stingray-repo window, reaching
AUDACITY over ssh. Incremental crash-guard note.

## SESSION ROUTINES — do these EVERY session (carry this block forward)
### OPEN — "Read, Recall, Pull"
1. READ: .github/copilot-instructions.md AND context.txt (this repo's root).
   On AUDACITY: PULL FIRST, then read. Path there: /home/ubuntu/audacity.
2. RECALL: read the NEWEST notes/NOTES-YYYY-MM-DD-*.md BY DATE, state back where we left off,
   wait for the user to confirm.
3. PULL: git pull --ff-only on the repo(s) you'll touch (audacity main; osr-rover-code
   active branch on AUDACITY).
### DURING — commit the day's note INCREMENTALLY as findings land (local commits as crash guards).
### CLOSE — "Recap, Remember, Push"
1. RECAP. 2. REMEMBER: finish this note AND update context.txt (stable facts only).
3. PUSH (notes/context -> JHPHELAN/audacity main; robot code -> JHPHELAN/osr-rover-code).

## Startup state (07:49)
- HankRearden audacity repo up to date at da4f5a9 (12-13 close-out).
- Stingray side: MT7921AU dongle has NOT arrived yet (user) -> today is AUDACITY.
- AUDACITY Pi 5 (read-only survey): up 19 min, kernel 6.8.0-1068-raspi, 62.6 C idle (still no
  cooler), throttled=0x0. No GitHub key (~/.ssh has only authorized_keys), no git identity,
  no ~/audacity, no ~/osr_ws. Serial: only /dev/ttyAMA10 (Pi 5 debug UART); no /dev/serial*
  links, config.txt has no enable_uart / disable-bt (only i2c_arm + spi on). USB: keyboard +
  Logitech receiver only.

## Home-made fan (07:55)
- User "Aggie engineered" a fan onto the Pi 5 (Active Cooler still on order).
- Idle temp 62.6 C (no fan, 07:49) -> 38.4-38.9 C (fan, 5 reads 2 s apart, 07:55), throttled=0x0,
  ARM 1.5 GHz (normal idle clock). Not yet tested under load.
- How to check: AUDACITY terminal `vcgencmd measure_temp` (live: `watch -n 2 vcgencmd
  measure_temp`, Ctrl-C to stop); from HankRearden PowerShell `ssh AUDACITY vcgencmd measure_temp`.

## Pi 5 header pins 8 + 10 are BAD (user, from prior experience and testing)
- Pins 8 and 10 = GPIO 14 (TXD) and GPIO 15 (RXD) (user confirmed). Do NOT use them. The stock OSR runs the RoboClaw packet-serial bus on exactly this
  UART -> it must move to another Pi 5 UART on other pins (e.g. uart2/3/4 via dtoverlay) and the
  OSR board's TX/RX re-wired to those pins. To decide before the config.txt UART step.

## GitHub key for the Pi 5 (08:06)
- AUDACITY ~/.ssh/id_ed25519 (no passphrase), comment ubuntu@AUDACITY, fingerprint
  SHA256:OJh8SuBdSh/16suMHxe5GtmxmDOvMsaejDhi1nE+X5Y. ~/.gitconfig JHPHELAN <jhphelan@hal-pc.org>.
- User added the .pub on GitHub as "AUDACITY Pi5" (~08:15).
- Verified from AUDACITY: github.com ED25519 host key SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
  (= GitHub's published one); ssh -T -> "Hi JHPHELAN!" (test used a throwaway known_hosts,
  so github.com is NOT yet in AUDACITY ~/.ssh/known_hosts).

## Repos cloned on the Pi 5 (~08:20, user OK)
- ~/.ssh/known_hosts += github.com ED25519 (same verified fingerprint).
- ~/audacity = JHPHELAN/audacity main at da4f5a9.
- ~/osr_ws/src/osr-rover-code = JHPHELAN/osr-rover-code branch audacity/humble-2024 at 0e9b97e.
  REMOTES CHANGED vs the Pi 4 card: origin = JHPHELAN fork (ssh); upstream = nasa-jpl (https,
  for borrowing the Jazzy sim / odometry fixes). No Achllle remote (his work is already in the
  branch). Packages under ROS/: osr_bringup, osr_control, osr_interfaces, led_screen. Not built yet.

## The fan, per the user
- An old computer fan (draws in the side, blows out one edge) on an old Radio Shack 3-12 V wall
  wart set to 9 V, barrel jack wired to the fan. Normally the soldering fume fan. "Aggie
  engineered" (Texas A&M: improvised from what's on hand, and it works; the user's wife's family
  are SERIOUS Aggies).

## First Jazzy build (08:29:51-08:30:12) -- PASSES
- On AUDACITY: cd ~/osr_ws; colcon build --symlink-install --packages-skip led_screen
  -> 3 packages (osr_interfaces 16.3 s, osr_bringup, osr_control) in 20 s, exit 0.
- Only warnings: SetuptoolsDeprecationWarning in osr_control setup.cfg (script-dir ->
  script_dir, install-scripts -> install_scripts). Harmless now; easy fix later.
- led_screen already has COLCON_IGNORE (colcon: "ignoring unknown package") -> the skip flag is
  not needed.
- No rosdep gaps ("All system dependencies have been satisfied"; python3-serial 3.5).

## Temperature plot during the build (user asked for a picture, not numbers)
- Foxglove not used: AUDACITY has no foxglove_bridge and nothing publishes temperature.
- AUDACITY ~/claude-probe/templog.sh = 1 Hz CSV (epoch, temp, ARM clock, throttled, load),
  started with setsid nohup, stopped by PID (~/claude-probe/templog.pid).
- Run temp-20261214-082828.csv (204 s: 83 s idle, 20 s build, ~100 s cool-down). Plot with
  HankRearden C:\Users\jhphe\claude-probe\audacity\plot_temp.py -> temp-20261214-build.png.
- Result: idle ~37.5 C, peak 50.5 C at the end of the build (ARM at 2.4 GHz the whole build),
  back to ~40 C within ~25 s after; get_throttled 0x0 throughout. Fan is fine for a short load;
  a 20 s build is NOT a sustained load test.
- User: graph seen on HankRearden ("nice touch with the processor speed").
- Pi 5 is NOT mounted on AUDACITY yet (waiting for the NVMe) -> no RoboClaws connected.

## First launch on Jazzy, no hardware (08:56, 15 s, timeout -s INT)
- ros2 launch osr_bringup osr_mod_launch.py: all 4 processes start.
- teleop_node + joy_node: start and stop cleanly; teleop params as on the Pi 4 (LB enable, RB
  turbo, axis 1 x 0.5 / turbo 1.0, axis 3 yaw 1.0 / turbo 3.95).
- roboclaw_wrapper: dies at start, "Could not open serial port: /dev/serial1" -- EXPECTED (no
  UART set up; roboclaw_params.yaml device "/dev/serial1", 115200; pins 8/10 off limits).
- rover: starts ("Initializing Rover", "Calculting wheel odometry..."), no errors while
  running; on Ctrl-C dies with a KeyboardInterrupt traceback (exit -2).
- Code review (read-only) of what the launch showed:
  1. rover.py line 48: should_calculate_odom = get_parameter("enable_odometry") (a Parameter
     object, always truthy) -> needs .value (known bug from 12-13).
  2. main() in rover.py and roboclaw_wrapper.py: rclpy.spin() then cleanup with no try/except.
     On Jazzy Ctrl-C raises KeyboardInterrupt out of spin -> cleanup never runs. In
     roboclaw_wrapper that skips wrapper.stop_motors() = motors are NOT commanded to stop when
     the node is Ctrl-C'd (SAFETY; RoboMagellan needs a fail-safe stop anyway).
  3. osr_control setup.cfg: script-dir / install-scripts -> script_dir / install_scripts.
- No leftover processes after the test.

## Branch audacity/jazzy + the 3 fixes (09:20, user OK) -- NOT committed yet
- AUDACITY osr-rover-code: git switch -c audacity/jazzy (from audacity/humble-2024 0e9b97e).
- Edits as proposed: rover.py line 49 .value; rover.py + roboclaw_wrapper.py main() wrapped in
  try/except (KeyboardInterrupt, ExternalShutdownException)/finally (stop_motors in the wrapper's
  finally; rclpy.try_shutdown()) + import of ExternalShutdownException; setup.cfg underscores.
  py_compile OK; colcon build OK, osr_control stderr.log now EMPTY (setuptools warnings gone).
- Relaunch (09:22): rover STILL tracebacks, now inside rover.destroy_node() in the finally.
  Cause: Ctrl-C under ros2 launch delivers SIGINT TWICE (terminal/timeout signals the whole
  process group, then launch forwards one; "user interrupted with ctrl-c (SIGINT) again"). The
  first is caught, the second lands during cleanup. In roboclaw_wrapper that second SIGINT could
  interrupt stop_motors() itself. Proposed: first line of each finally ignores further SIGINTs
  (signal.signal(signal.SIGINT, signal.SIG_IGN)) + import signal.
- Applied (user: "do the fix", 09:29): import signal + that line at the top of both finally
  blocks. Relaunch: rover "process has finished cleanly" (no traceback); teleop/joy clean;
  roboclaw_wrapper still dies on /dev/serial1 (expected). stop_motors() on exit NOT yet tested
  with real RoboClaws.
- COMMITTED on AUDACITY: audacity/jazzy 6316357 "Jazzy port: clean Ctrl-C shutdown, motors
  stopped on exit, odometry switch" (3 files).
- PUSHED (user OK, ~09:40): git push -u origin audacity/jazzy -> new branch on
  JHPHELAN/osr-rover-code; GitHub shows audacity/jazzy 6316357, audacity/humble-2024 0e9b97e.
  AUDACITY now tracks origin/audacity/jazzy.

## RoboClaw serial vs the bad pins -- planning (~10:00)
- User: OSR control board connects to the Pi by a 40-pin RIBBON cable.
- Pi 5 UART overlays (AUDACITY /boot/firmware/overlays/README): uart0-pi5 GPIO 14/15 (pins
  8/10), uart1-pi5 GPIO 0/1 (27/28, HAT ID EEPROM pins), uart2-pi5 GPIO 4/5 (7/29), uart3-pi5
  GPIO 8/9 (24/21, SPI0), uart4-pi5 GPIO 12/13 (32/33). uartN-pi5 -> /dev/ttyAMA<N> (Stormy has
  uart0+uart1 -> ttyAMA0, ttyAMA1). No /dev/serial0/1 links on Ubuntu Pi 5.
- OSR v3.1.0 control board netlist (nasa-jpl v3.1.0 electrical/pcb/control_board/Control
  Board.net; copy in HankRearden C:\Users\jhphe\claude-probe\audacity\osr-v3.1.0\): two 40-pin
  headers J4 + J15 (S9175-ND) wired pin-for-pin; ONLY pin 8 (/TXD -> RoboClaw RC1-5 pin 21) and
  pin 10 (/RXD -> RC1-5 pin 22) go anywhere on the board, plus power/ground. Every other GPIO is
  just passed between the two headers.
- CAUTION: R1 4.7K pulls /RXD (Pi pin 10) up to +5V (the RoboClaw 5 V logic rail) -- the RoboClaws'
  multi-unit TX is open drain. Pi GPIO is 3.3 V only, so the Pi's RX pin sits ~0.3 mA into its
  protection diode whenever the bus idles. NOT the cause of the bad pins (user: the spare Pi 5
  never lived on AUDACITY). User: the Pi 4 tolerated it fine for years; the Pi 5 might differ;
  R1 is wired on the PCB, not easy to switch. -> WATCH ITEM only (measure pin 10 idle voltage
  once the good Pi 5 is on the ribbon).
- USER IDEA: SWAP the Pi 5 boards between Stormy and AUDACITY -- on Stormy the RoboClaw is on
  plain DuPont jumpers to pins 8/10, so moving 2 wires there is easier than the ribbon.
- User answers: (1) the BAD board = the AUDACITY bench board (serial ...3edb); Stormy's board
  is good. (2) nothing on Stormy's pins 27/28 (uart1-pi5 line 62 is unused). (3) the 52Pi board
  keeps all GPIO pins accessible -> pins 32/33 reachable on Stormy.
- Swap order proposed: (1) EEPROM on the bench board = Stormy's; (2) eth0 netplan match by name
  on both; (3) Stormy UART -> uart4-pi5 + device /dev/ttyAMA4 in both RoboClaw yamls; (4) user
  swaps boards + moves DuPont wires 8/10 -> 32/33; (5) Deco reservations; (6) test Stormy;
  (7) later AUDACITY uart0-pi5 + roboclaw_params device /dev/ttyAMA0. Not on dongle day.

## User caution: "a Pi 5-specific config setting for UARTs" -- found, it's config.txt
- Stormy /boot/firmware/config.txt (on its NVMe) has a [pi5] SECTION, lines 60-63:
  [pi5] / dtoverlay=uart0-pi5 / dtoverlay=uart1-pi5 / enable_uart=1, then [all] (line 64)
  usb_max_current_enable=1. Lines under [pi5] apply only on a Pi 5 ([pi4] lines only on a Pi 4).
- It lives on the BOOT DRIVE, so it travels with Stormy's NVMe in a board swap -- nothing to
  move. The EEPROM holds only boot settings (BOOT_UART=1 = bootloader output on the Pi 5's
  separate 3-pin debug connector / ttyAMA10, not the GPIO header).
- AUDACITY SD config.txt has NO [pi5] section (lines 37-57: [pi4], [pi3+], [pi02], [cm4], [all])
  -> step 7 adds the same [pi5] block there.
- Neither cmdline.txt has a serial console (console=tty1 only); serial-getty@ttyAMA0 and
  @ttyAMA10 inactive on both -> no boot messages on the RoboClaw bus.
- Overlay README: dtoverlay=uart0 (Pi 4 style) can move uart0 to GPIO 32/33 or 36/37 -- the
  Pi 5 has its own uartN-pi5 overlays instead; base dtparam uart0_console (2712 only) would put
  the console on pins 8/10 -- NOT wanted.

## Swap step 1 DONE: EEPROM on the bench board = Stormy's (~10:53, user OK)
- Backup AUDACITY ~/claude-probe/eeprom-before.txt ([all] BOOT_UART=1, POWER_OFF_ON_HALT=0,
  BOOT_ORDER=0xf41); new ~/claude-probe/eeprom-new.txt. sudo rpi-eeprom-config --apply flashed
  it live (flashrom, "VERIFY: SUCCESS"; bootloader 2025-12-08 unchanged).
- Rebooted over ssh; up again within ~75 s. As booted: BOOT_ORDER=0xf416, PCIE_PROBE=1,
  PSU_MAX_CURRENT=5000 (+ BOOT_UART=1, POWER_OFF_ON_HALT=0) = Stormy's exactly. Still boots the
  SD card (/dev/mmcblk0p2) with no NVMe fitted. throttled 0x0, 42.8 C just after boot.
  Undo: sudo rpi-eeprom-config --apply ~/claude-probe/eeprom-before.txt + reboot.

## Swap step 2 prep (read-only)
- Stormy 50-cloud-init.yaml eth0: match name "eth0" AND macaddress (line 7), set-name (14),
  Google DNS, dhcp4/6, route-metric 600. cloud-init network config DISABLED on Stormy.
- AUDACITY 50-cloud-init.yaml eth0: match macaddress only (line 6), set-name (9), dhcp4/6.
  cloud-init 26.2 ENABLED, network config NOT disabled (99-fake-cloud.cfg) -> add the same
  network: {config: disabled} as Stormy so it can never rewrite the edited file.

## Swap step 2 DONE: eth0 matched by NAME on both robots (11:18-11:22, user OK)
- User: Stormy's eth0 is plugged in too (it had 192.168.68.73) -> tested live on both.
- AUDACITY: backup /etc/netplan/50-cloud-init.yaml.bak.2026-12-14T11-18-11; removed the match
  (macaddress) + set-name lines -> eth0: dhcp4/dhcp6 only. New
  /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg = network: {config: disabled}.
  netplan generate OK; netplan apply (detached) rc=0; eth0 .60 + wlan0 .69 back.
- Stormy: backup /etc/netplan/50-cloud-init.yaml.bak.2026-12-14T11-18-58; removed match (name +
  macaddress) + set-name; DNS 8.8.8.8/8.8.4.4 + route-metric 600 kept. generate OK, apply rc=0,
  eth0 .73 OK. BUT the apply re-associated the WiFi and the RTL8812BU firmware failed during the
  handshake ("failed to get tx report from firmware" 11:19:30 -> 4WAY_HANDSHAKE_TIMEOUT ->
  wpa_supplicant "pre-shared key may be incorrect" -> NM "need authentication"). wifi-watchdog
  11:20:25 reloaded rtw88_8822bu -> wlxUSB .66 back by 11:22. Verified over .66: routes wlxUSB
  metric 100 / eth0 600, gateway ping 0% loss. LESSON: netplan apply on Stormy can wedge the
  dongle -- only with eth0 (or the watchdog) as a backstop.

## R1 / pin 10 measurement on the rover (user, ~12:00, waiting for Amazon)
- Setup: Pi 4 still on the rover, running (HDMI, wired keyboard, wireless mouse), RoboClaws
  powered, no ROS. Ribbon from the Pi to one OSR header; the OTHER header empty -> probed there.
- Reading A: pin 10 (RXD) vs battery GND = 2.25 V. NOT the 3.3-3.8 V I predicted (Pi clamping a
  5 V pull-up) -> the Pi 4's RX pin is NOT being pushed above 3.3 V in this state. Something
  holds the line at 2.25 V (5 V via 4.7K would need ~3.9K to ground). Unexplained so far; first
  confirm pin numbering on the empty header (pin 1 = 3.3 V, pin 2 = 5 V, pin 8 = Pi TX idle).
- Numbering check (same state): pin 1 3.3 V, pin 2 4.9 V, pin 8 3.1 V (Pi TX idle high),
  pin 10 2.25 V again -> numbering right; 2.25 V on RXD is real.
- Reading B: Pi 4 shut down, power unplugged, ribbon unplugged at the Pi; battery + RoboClaws on.
  Empty header vs battery GND: pin 10 (RXD) = 2.244 V, pin 8 (TXD, undriven) = 0.245 V.
- CONCLUSION: the board side itself idles RXD at ~2.24 V with or without the Pi (2.25 V with the
  Pi 4 connected) -> the Pi's RX pin never sees more than ~2.25 V -> NO over-voltage, no clamp
  current. R1 is NOT a risk to the Pi 5 (watch item CLOSED). The netlist's "4.7K to +5V" doesn't
  match the measured idle level (on this board R1's top end may not be at 5 V, or the RoboClaws
  load the line) -- cause not investigated.
- Side note: a 2.24 V "idle high" is lowish for 3.3 V logic. The Pi 4 drove AUDACITY fine with
  it; on the Pi 5 watch for RoboClaw read errors / CRC failures at the first real test.
- RoboClaw S1 inputs (pin 8 line) are NOT pulled up (0.245 V undriven).

## Pi 5 board swap with Stormy (details in JHPHELAN/stingray notes/NOTES-2026-12-14-pi5-board-swap-prep.md)
- AUDACITY gets Stormy's GOOD board (serial 8998fe4546fdecc1, Active Cooler on it, EEPROM
  0xf416 NVMe-first); Stormy gets the bad-pin board. UART on AUDACITY stays on pins 8/10 (ribbon
  untouched) -> later add a [pi5] block to AUDACITY's config.txt: dtoverlay=uart0-pi5 +
  enable_uart=1, and roboclaw_params.yaml device "/dev/ttyAMA0" (was "/dev/serial1").
- uart4 pins verified in bcm2712-rpi-5-b.dtb: rp1_uart4_12_13 TX gpio12, RX gpio13 (pull-up).
- Parts ARRIVED ~17:00: Active Cooler (now going on the bad-pin board for Stormy), Geekworm X1001
  + Ediloca EN600 PRO (for AUDACITY, under the good board), MT7921AU dongle(s) (Stormy).
- Evening: Stormy sandwich assembled and mounted; Stormy not powered yet. AUDACITY DISASSEMBLED
  (SD card holds everything done today: key, clones, audacity/jazzy build).
- Wish: 4x M2.5 x 5 mm male/female standoffs to hold the X1001/NVMe while mounting -> SHOPPING-LIST.

## CLOSE-OUT (evening)
### RECAP of the day
1. Fan "Aggie engineered" (idle 62.6 -> ~38 C); 1 Hz temp logger + plot (build peak 50.5 C).
2. Stage 3 started on the Pi 5: GitHub key "AUDACITY Pi5" + git identity; ~/audacity and
   ~/osr_ws/src/osr-rover-code cloned (origin = fork, upstream = nasa-jpl); first Jazzy build
   passes (20 s); launch without hardware runs; 3 fixes (odometry .value, clean Ctrl-C with
   stop_motors guaranteed + 2nd SIGINT ignored, setup.cfg) on NEW branch audacity/jazzy 6316357,
   PUSHED.
3. Bad pins 8/10 on the spare Pi 5 -> OSR netlist read (only pins 8/10 used; R1 4.7K to +5V);
   measured RXD idles ~2.24 V with or without the Pi -> no over-voltage risk.
4. Board swap with Stormy chosen; EEPROM on the bench board set to Stormy's; eth0 netplan by
   name on both robots (+ cloud-init network disabled on AUDACITY).
### NEXT SESSION (AUDACITY side)
- After Stormy is verified: good board + its Active Cooler + X1001/EN600 into AUDACITY; boot the
  SD card, copy SD -> NVMe, boot NVMe; [pi5] uart0-pi5 block + roboclaw_params device
  /dev/ttyAMA0; then the Pi 5 onto the rover and the first real RoboClaw test (watch for read
  errors given the 2.24 V idle level; verify stop_motors() on Ctrl-C).
- Board-bound things found (read-only, both Pis):
  Stormy board serial 8998fe4546fdecc1: EEPROM BOOT_ORDER 0xf416, PCIE_PROBE=1,
    PSU_MAX_CURRENT=5000, BOOT_UART=1; boots /dev/nvme0n1p2. config.txt line 61
    dtoverlay=uart0-pi5, 62 dtoverlay=uart1-pi5, 63 enable_uart=1. eth0 ..96:ac:b2,
    wlan0 ..96:ac:b3, wlxUSB = dongle (MAC moves with the dongle; 10-wlxUSB.link).
  AUDACITY bench board serial 8f731bd2058f3edb: EEPROM BOOT_ORDER 0xf41 only (no PCIE_PROBE, no
    PSU_MAX_CURRENT); boots SD. eth0 ..1f:50:27, wlan0 ..1f:50:28.
  Both: netplan 50-cloud-init.yaml pins eth0 to the board's MAC (-> wired Ethernet would NOT
    come up after a swap). WiFi (NetworkManager netplan) is NOT MAC-pinned.
  Deco DHCP reservations are by MAC: AUDACITY .69 = wlan0 ..1f:50:28; Stormy main .66 =
    dongle (moves with it); Stormy wlan0 fallback .96 = ..96:ac:b3.
  Stormy RoboClaw device_name "/dev/ttyAMA0" in articubot_one robots/stingray/config/
    roboclaw.yaml line 11 AND roboclaw_driver config/motor_driver.yaml line 11 (keep identical).
- AI lesson again: pgrep -af / grep over ps matched my own ssh command line (harmless here, a
  read-only check) -- use the bracket trick on EVERY term or pgrep without -f.
