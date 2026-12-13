# NOTES 2026-12-13 — AUDACITY kickoff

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

## The project (user, 2026-12-13)
- Take the NASA/JPL Open Source Rover v3.1.0
  (https://github.com/nasa-jpl/open-source-rover/tree/v3.1.0) and make it autonomous toward a
  RoboMagellan challenge (http://robogames.net/rules/magellan.php).
- Upgrade the Pi 4 to a Pi 5; OS to Ubuntu 24.04 Noble and ROS 2 Jazzy. HBRC colleagues are
  moving to 26.04 Resolute / Lyrical; the user is not ready for that jump yet.
- Add lidar, GPS, sonar, and either the OAK-D from Stormy or the Intel RealSense D455.
- Proper name AUDACITY ("audacious ambitions vs the OSR"); repo lower case. Official coffee
  Nespresso Odacio.

## Startup survey (all read-only)
- HankRearden had a Host AUDACITY entry but no key on AUDACITY; the user copied HankRearden's
  id_ed25519.pub into AUDACITY ~/.ssh/authorized_keys (password once).
- AUDACITY: Pi 4 Model B Rev 1.1 4 GB, Ubuntu 22.04.4, kernel 5.15.0-1061-raspi, ROS 2
  Humble, 128 GB SD 14% used, eth0 .94 / wlan0 .95. Desktop/SystemConfig.txt = lshw snapshot
  (lists a Movidius MyriadX = an OAK, not plugged in now; depthai ROS packages installed).
- Head (Arduino + LED matrix) omitted -- noncontributory (user).
- Code: ~/osr_ws/src/osr-rover-code cloned from Achllle, branch foxy/nav2 (a85f042) with
  UNCOMMITTED Humble port work (5 modified + 7 untracked files, 2023-11..2024-08). Hash check:
  NOT in the user's fork JHPHELAN/osr-rover-code (Jammy-Humble 417e6f0 and ina260 branches
  differ) -> existed only on the SD card.
- OSR v3.1.0 parts list: 5 RoboClaw 2x7A, Pi 3 (AUDACITY has a Pi 4), Arduino Uno head,
  ServoCity 45 RPM corner motors + US Digital MA3 absolute encoders, 14.8 V 5.2 Ah Li-ion.
- nasa-jpl/osr-rover-code master: very active (12-09: Jazzy + Gazebo Harmonic sim #239,
  wheel-odometry fix #240, drive PID param #238) but now for the NEWER OSR (3 RoboClaws +
  PCA9685 servo steering) -> not drop-in for AUDACITY's RoboClaw corner motors. Base stays the
  user's own Humble code; borrow the sim and odometry fixes later.
- RoboMagellan rules read (summary in context.txt). Key build constraints: < 50 lb, 4x4 ft,
  fail-safe stop within 3 s on release, no DGPS/beacons, must touch cones (not move them),
  off-board computing allowed.
- Findings to fix in the port:
  - rover.py: self.should_calculate_odom = self.get_parameter("enable_odometry") is always
    truthy (Parameter object) -> odometry can't be disabled.
  - Speed scaling ~2x off: joystick asks 0.5 / 1.0 m/s; the user's video estimate is ~1 m/s
    normal, ~2 m/s turbo. osr_params drive_no_load_rpm 31.0 (stock) vs roboclaw gear_ratio
    26.9 (faster motor). Check wheel radius, gear ratio, encoder CPR in Stage 3.
  - sick_lms_5xx.yaml is Achille's (33d8849), not AUDACITY's; *_mod.yaml configs are empty.
  - ~/ydlidar_ros2_ws: old YDLidar test, not used (drive belt broke); still in ~/.bashrc.

## Roadmap (agreed: "Excellent roadmap")
1. Save what exists (code snapshot to GitHub; keep the Pi 4 SD card untouched as fallback).
2. Pi 5 on a fresh SD card: Ubuntu 24.04 + ROS 2 Jazzy (matches Stormy/LinuxBox; Jazzy
   supported to May 2029). Lyrical later.
3. Port the code to Jazzy; joystick driving again.
4. Sensors one at a time: lidar (LD19), GPS, IMU, depth camera (lean D455 -- own IMU, wider
   baseline; Stormy keeps the OAK-D), sonar.
5. Autonomy: GPS waypoints with Nav2, then cone finding/touching.

## Stage 1 -- DONE
- AUDACITY had no git identity and no GitHub credentials. User: "Should we not just create a
  git presence for AUDACITY?" -> yes, like Stormy (Stormy: git JHPHELAN <jhphelan@hal-pc.org>,
  own ed25519 key "ubuntu@Stingray", ssh remotes, gh as https helper).
- On AUDACITY: branch audacity/humble-2024 from the checkout, committed everything as-is
  (0e9b97e, author "James Phelan"); remote jhphelan = git@github.com:JHPHELAN/osr-rover-code.git.
- New key ~/.ssh/id_ed25519 "ubuntu@AUDACITY" (no passphrase); ~/.gitconfig JHPHELAN /
  jhphelan@hal-pc.org. User added the key on GitHub as "AUDACITY Pi4".
- ssh -T git@github.com -> "Hi JHPHELAN!"; pushed audacity/humble-2024 (tracking jhphelan).
  GitHub confirms 0e9b97e. Working files unchanged; AUDACITY now on that branch.
- Side effect (disclosed): an earlier read-only ssh -T test with accept-new added github.com
  to AUDACITY ~/.ssh/known_hosts; user kept it.
- AI permission (user, 12-13): read-only commands without asking; ASK before changing files.

## Notes repo
- Created PUBLIC https://github.com/JHPHELAN/audacity (Apache-2.0), lower case.
  HankRearden: C:\Users\jhphe\OneDrive\Documents\My Downloads\Robotics\AUDACITY\audacity-repo
  (parallel to stingray). First files: README.md, context.txt, .github/copilot-instructions.md,
  this note. Pushed 5f5214e. Cloned on AUDACITY at /home/ubuntu/audacity (5f5214e).
- AI memory (HankRearden Claude) now points sessions opened in the stingray window here for
  AUDACITY work.
- User: crash-guard note commits need no ask; other files and pushes still ask.

## Photo + shopping list (~14:15)
- images/nespresso_odacio.png (the official coffee; from Photos\Audacity Logo\Nespresso
  Odacio.png) shown in README with "Image: Nespresso" credit. The 33 AI-generated AUDACITY
  logos in that folder (Aug 2025): user not happy with any -- not used.
- SHOPPING-LIST.md started. Have: Pi 5 8 GB, SanDisk Extreme 256 GB microSD, RealSense D455.
  Buy: NVMe SSD + under-Pi adapter (may fit on the OSR PCB under the Pi -- check), official
  Active Cooler, 52Pi power board and/or 5 V 5 A+ buck. To decide: GPS, IMU, sonar, fail-safe
  stop, LD19 (spare?).

## Power on the Pi 4 -- no fault found (~14:10)
- vcgencmd get_throttled = 0x0 (this boot, up since 09:30); kernel log has ZERO under-voltage
  messages across all logged boots (2024-09 .. today).
- Today's short boots 09:25:56 (18 s; fully booted, "Startup finished 32 s") and 09:26:29
  (4 min) ended with no shutdown lines = the user cutting power on purpose while unsure of the
  boot (user). The Pi has no RTC: early lines carry the fake "Nov 21" clock until NTP.
- LED confusion explained: Pi 4 solid RED = power LED OK (blinks/off on under-voltage),
  flickering GREEN = SD activity -> healthy. Pi 5 single LED: green running, red off/standby.
- So the PCB's Pololu D24V50F5 (5 V 5 A buck) is not known to be at fault; a no-HDMI-picture
  boot can also be the Pi 4 not detecting a monitor attached after power-on.
- Side effect (disclosed): reading the deprecated /sys/.../get_throttled made the kernel log a
  one-time WARNING stack trace at 14:10:28 -- harmless; use vcgencmd only.

## Stage 2 begins (~14:30)
- Stormy as the template (read 12-13): Ubuntu 24.04.4 DESKTOP (graphical.target), NoMachine
  9.11.7, Jazzy, boots from NVMe EDILOCA EN600Pro 256 GB, EEPROM BOOT_ORDER=0xf416 (NVMe, SD,
  USB), PSU_MAX_CURRENT=5000, usb_max_current_enable=1. Added the EN600Pro to SHOPPING-LIST.md.
- User writing Ubuntu Desktop 24.04.x LTS (64-bit) to the SanDisk Extreme 256 GB with Raspberry
  Pi Imager on HankRearden (no OS customisation -- Desktop runs its own first-boot setup).
  First boot: name James Phelan, computer AUDACITY, user ubuntu, WiFi H0bb1tH0l3.
- Pi 4 home inventory before shutdown: nothing important outside git. Reference copies
  (NOT in the repo -- bash history may hold secrets) on HankRearden
  C:\Users\jhphe\claude-probe\audacity-pi4\: .bash_history, .bashrc, .bash_aliases,
  Services.txt, dev.after, SystemConfig.txt, Pictures/, apt-manual.txt (148),
  ros-humble-packages.txt (308), pip3-list.txt (236). Pi 4 aliases: c = clear,
  scram = sudo shutdown -h now. The 128 GB Pi 4 card is kept untouched as the fallback.

## Pi 5 first boot (~15:30)
- Pi 4 shut down (scram), card out. Pi 5 8 GB on the CanaKit official 27 W USB-C supply,
  micro-HDMI, keyboard, mouse. Imager wrote Ubuntu Desktop 24.04 to the SanDisk 256 GB.
- First-boot setup: AUDACITY / ubuntu. User installed openssh-server at the console.
  wlan0 192.168.68.69 (RESERVED in the Deco app), eth0 192.168.68.60 (bench cable; not listed
  for reservation). The name AUDACITY / AUDACITY.local does NOT resolve from HankRearden.
- HankRearden: removed the Pi 4's 3 "audacity" known_hosts lines (user, Notepad); ~/.ssh/config
  Host AUDACITY -> HostName 192.168.68.69 (user; a 102 typo fixed). Pi 5 host key ED25519
  SHA256:N0WQp38Ixz4IfNG0U2DBHF6SPy6UTyr8fYAtVVjCN18.
- Key copy via `type ... | ssh` from the conda "(base) PS" PowerShell wrote a UTF-8 BOM
  (EF BB BF, shows as M-oM-;M-? in cat -A) + CRLF into authorized_keys -> sshd ignored the key.
  Fixed at the console: sed -i '1s/^\xEF\xBB\xBF//; s/\r$//' ~/.ssh/authorized_keys.
  LESSON: check authorized_keys with cat -A after a Windows pipe.
- AI lesson (user): always say WHICH machine and WHICH window/shell, and write the command for
  that shell (PowerShell $env:USERPROFILE vs cmd %USERPROFILE%).
- Pi 5 state: Ubuntu 24.04.5 LTS, kernel 6.8.0-1064-raspi, 7.7 GiB, card 238 GB 4% used,
  372 updates pending, no ROS. sudo needs a password (no NOPASSWD yet); ubuntu not in video
  (vcgencmd fails: /dev/vcio) or dialout (RoboClaw serial).

## Pi 5 setup (~15:45-16:10)
- User at the console: /etc/sudoers.d/90-ubuntu-nopasswd (ubuntu NOPASSWD, like LinuxBox) +
  usermod -aG dialout,video ubuntu. Verified sudo -n OK.
- Power/heat before updates: EXT5V 5.21 V (CanaKit OK); temp 73.6 C, throttled=0xe0000 =
  soft temp limit + throttling occurred since boot, NO under-voltage -> heat (no cooler yet).
- Upgrade 15:52-16:00 (detached script, log ~/upgrade-20261213.log, confold): apt full-upgrade
  OK (APT_RC=0); bootloader EEPROM 2023-12-06 -> 2025-12-08 flashed + VERIFY SUCCESS. Temp
  39-48 C during the upgrade. Reboot required -- user DECLINED my reboot for now; pending.
- Pushed audacity main 5f5214e..2dc0d29 (photo now shows on GitHub).
- Orders (user ~16:15): Amazon cart ordered -- Active Cooler + NVMe setup on the way; 52Pi
  PD power board ON HOLD. Stormy's parts (stingray BOM): 52Pi PD Power Extension Board
  ($22.94, 12-24 V in, stacks ABOVE the Pi 5, replaced Stormy's buck converter), Geekworm
  X1001 PCIe HAT ($13.90, BELOW the 52Pi), Ediloca EN600 PRO 256 GB ($54.99), M2.5 18 mm + 6 mm
  brass standoffs. Stormy's BOM lists no cooler.
- SHOPPING-LIST.md updated: Ordered = Active Cooler (amazon B0CW164TCW, confirmed by user),
  Geekworm X1001 (B0CPPGGDQT), Ediloca EN600 PRO 256 GB (B0C5D6C1YQ) -- same NVMe as Stormy;
  52Pi on hold (buck line dropped; on Stormy the 52Pi replaced the buck).
- User rebooted the Pi 5 at the console (16:26). After: kernel 6.8.0-1068-raspi, bootloader
  2025-12-08 "up to date", BOOT_ORDER 0xf41 (SD first), throttled=0x0, 62.6 C idle (no cooler),
  EXT5V 5.22 V, usb_max_current_enable=1 (CanaKit seen as 5 A), groups incl. dialout + video,
  0 updates pending.

## ROS 2 Jazzy installed (16:47-16:58) -- Stage 2 software done
- Stormy for comparison: ros-jazzy-desktop + navigation2 + nav2-bringup + robot-localization
  + ros2-control + rmw-cyclonedds-cpp, 578 ros-jazzy pkgs, ros-dev-tools; Stormy is on the
  ros2-TESTING channel. AUDACITY uses the STABLE channel.
- Detached script /tmp/rosinst.sh, log ~/ros-jazzy-install-20261213.log: universe + curl;
  ros2-apt-source 1.3.0 (packages.ros.org/ros2/ubuntu noble main = stable); apt install
  ros-jazzy-desktop ros-dev-tools ros-jazzy-rmw-cyclonedds-cpp (1136 packages, 299
  ros-jazzy); rosdep init + update; ~/.bashrc += source /opt/ros/jazzy/setup.bash.
  ALL_OK, ROS_DISTRO=jazzy, card 12 GB / 6%. Temp peak 75.2 C, never throttled (0x0).
- Smoke test by the user at AUDACITY's console (two fresh terminals): demo_nodes_cpp talker +
  demo_nodes_py listener -> WORKING.
- Not yet: Nav2/robot_localization (Stage 5), CycloneDDS unicast config (when AUDACITY talks
  to LinuxBox), NoMachine, NVMe move (parts ordered).

## CLOSE-OUT (Recap, Remember, Push) ~17:20
### RECAP of the day
1. New project AUDACITY: NASA/JPL OSR v3.1.0 -> autonomous RoboMagellan. Surveyed the Pi 4
   (Humble), the OSR v3.1.0 parts, upstream osr-rover-code (now for the servo-steered OSR) and
   the RoboMagellan rules. Roadmap of 5 stages agreed.
2. Stage 1 DONE: the user's Humble port (uncommitted, only on the SD card) saved to
   JHPHELAN/osr-rover-code branch audacity/humble-2024 (0e9b97e). AUDACITY got its own GitHub
   key ("AUDACITY Pi4") and git identity, like Stormy.
3. New public repo JHPHELAN/audacity (README with the official coffee, context.txt, notes,
   copilot-instructions, SHOPPING-LIST.md), cloned on HankRearden and on the Pi 4 card.
4. Pi 4 power: no fault (never an under-voltage; LED colours misread). Pi 4 shut down; its
   card is the Humble fallback; dotfiles/package lists copied to claude-probe\audacity-pi4.
5. Stage 2 software DONE: Pi 5 8 GB, Ubuntu 24.04.5 Desktop, full upgrade, bootloader
   2025-12-08, kernel 1068, NOPASSWD sudo + dialout/video, ROS 2 Jazzy (stable channel),
   talker/listener OK. wlan0 .69 reserved; ssh via IP.
6. Ordered: Active Cooler, Geekworm X1001, Ediloca EN600 PRO 256 GB. 52Pi PD board on hold.
7. Lessons: Windows-pipe BOM breaks authorized_keys (cat -A); say which machine/shell for
   every command; never read /sys get_throttled; the Pi 5 needs a cooler.

### NEXT SESSION
- Stage 3 start on the Pi 5: GitHub key "AUDACITY Pi5" (user pastes it on GitHub) + git
  identity; clone this repo to /home/ubuntu/audacity; create ~/osr_ws and clone
  JHPHELAN/osr-rover-code branch audacity/humble-2024; colcon build on Jazzy and fix what
  breaks (rover.py enable_odometry bug; speed scaling ~2x; drive_no_load_rpm).
- Before driving: config.txt UART for the RoboClaws (Pi 5 UART naming differs from the Pi 4),
  dialout already done; the Pi 5 must go onto the rover's power (OSR PCB 5 V or 52Pi).
- When parts arrive: fit the Active Cooler; X1001 + EN600 PRO -> copy the SD card to NVMe,
  BOOT_ORDER 0xf416.
