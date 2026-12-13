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
  this note. To clone on AUDACITY at /home/ubuntu/audacity.
