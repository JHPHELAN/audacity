# NOTES 2026-12-25 — AUDACITY: OLD X1001 3.3 V through a full power cycle (AD2)

Machine: AI session (Claude) on HankRearden. Continues
notes/NOTES-2026-12-24-x1001-ad2-scope.md. Incremental crash-guard note.

## Setup (user)
- OLD (suspect) X1001 on the longer ribbon, NO SSD.
- New probe point: 2 vias just outside the 1R0, next to the board's "bottom" edge, both read 3.3 V.
  AD2 1+ -> one via; 1- + GND -> Pi header GND pins 6 + 14.
- At the via the 12-24 edge spikes (2.9-3.8 V at the 1R0) are GONE: steady 3.3 V with a tiny
  +0.1 V blip every ~20 us (~50 kHz). Reading: the 12-24 spikes were mostly probe pickup; the blip
  is likely the regulator's light-load burst mode (no SSD = no load).

## WaveForms lessons
- First tries were INVALID: 256 Ki samples at 7.692 MHz = only ~34 ms, and Trigger Auto fires
  anyway -> a snapshot of the steady rail, NOT the power-on (an early "clean power-on" call was
  wrong and retracted). Trigger None does not record in Record mode; Normal waits for the edge.
- Level 1.5 V is not offered; 1 V used. No trigger-position control seen; Record shows from the
  trigger on (trace starts ~2 V).
- Zoomed-out view can hide a 1 us spike -> use Measurements, Channel 1 Maximum, Extent = Capture
  (all samples).
- "Draw while recording" does not really show the trace live; Mode Shift does (slow, for timing only).

## Single-shot power-on (7.692 MHz, Normal, Rising, 1 V)
- Starts ~2 V, rises to ~3.3 V (no overshoot), settles 3.245-3.255 V, later 3.245-3.3 V.

## FULL CYCLE (the real test)
- Record: 200 M samples, 2 MHz (0.5 us), 100 s, Trigger 0%, Normal, Ch1 Edge Either 1 V, Hyst Auto,
  Offset -2 V, 500 mV/div. Off -> power on -> desktop -> shutdown -> unplug.
- Trace: starts 2 V, peak 3.35 V, narrow fuzz at 3.3 V, a little wider later, clean drop to 0 V;
  no excessive spikes or dips.
- Capture MAXIMUM = 3.3426 V (limit 3.465 V; ~120 mV margin).
- Timing (Shift mode): 3.3 V drops at the END OF SHUTDOWN (before the monitor's No Signal),
  well BEFORE the unplug -> the Pi switches the X1001 off itself (probably the PCIe power-enable).

## Verdict
- Old X1001 3.3 V, no SSD: CLEAN through a full cycle. Nothing here explains the dead SSDs.
- Implication: a HUNG shutdown never reaches that power-off step, so the SSD stays powered until
  the plug is pulled = abrupt power loss. SSD #2 died across a hung shutdown -> plausible link, not
  proven (and #1 never worked at all).
- Not tested: the rail under SSD load; the old tight ribbon. Old X1001 stays retired anyway.
- NEXT: NEW X1001 on the longer ribbon, no SSD, same 100 s Record + Capture Maximum; only if clean
  -> EN600 #3.

## NEW X1001, same full-cycle test (longer ribbon, no SSD, same Record settings)
- Same trace shape, LESS fuzz across the ~3.25 V portion; no spikes or dips.
- Capture MAXIMUM = 3.2670 V (old board 3.3426 V; limit 3.465 V). NEW X1001 PASSES.
- Probe point assumed the same 2 vias as on the old board (not re-confirmed).

## NEW X1001 + EN600 #3 fitted (first power-up, recorded; SSD under load)
- Record triggered late (trace starts ~3.15 V = fast rise), levels at 3.253 V, clean drop to 0 V
  at shutdown; no spikes or dips.
- Capture MAXIMUM = 3.2674 V (same as without the SSD) -> rail clean UNDER LOAD.
- Next: boot to the desktop, AI checks read-only (lspci / dmesg link / nvme) that SSD #3 is seen.

## EN600 #3 on NEW X1001 = UP (boots at normal speed; AI read-only checks, up 2 min)
- Board 29b1c83e46869c45. lspci 0000:01:00.0 MAXIO MAP1202 NVMe; dmesg "link up, 5.0 GT/s PCIe x1".
- /dev/nvme0n1 238.5G "EDILOCA EN600Pro 256GB", no filesystem (blank, as expected).
- nvme init OK (8 MiB host memory buffer, 4 queues); NO "Device not ready" past 128 s; 0 nvme
  error/timeout/reset/abort lines.
- Read test (dd 2 GB, iflag=direct, read-only): 469 MB/s (SSD #2 read 446 MB/s on 12-21).
- EXT5V 5.089 V, throttled 0x0. nvme-cli not installed (no SMART read).
- NEXT: copy SD -> NVMe (12-21 plan) -- writes the SSD, needs the user's OK.

## SD -> NVMe copy (user OK "write away"; AI over ssh; user packaging the OLD X1001 for return)
- SD 255.87 GB (p1 512 MiB vfat system-boot, p2 ext4 writable, 14 G used); NVMe 256.06 GB.
- NVMe: sfdisk dos, disk id 0x5cb58267, p1 512 MiB type c bootable (same start/size as SD),
  p2 rest (238 G). mkfs.vfat -F 32 -n NVME-BOOT; mkfs.ext4 -L nvme-root. DISTINCT labels on
  purpose: the SD finds root by LABEL=writable, so duplicate labels could cross-mount on a
  fallback SD boot.
- rsync -aAXHx --numeric-ids / -> NVMe root; rsync -rt /boot/firmware -> NVMe boot. 274 s,
  ~15 GB at ~53 MB/s, no errors.
- NVMe copies ONLY: cmdline.txt root=LABEL=writable -> root=PARTUUID=5cb58267-02; fstab lines 1-2
  LABEL=writable / LABEL=system-boot -> PARTUUID=5cb58267-02 / PARTUUID=5cb58267-01. SD files
  untouched (SD = fallback). Unmounted cleanly.
- Next: reboot (BOOT_ORDER 0xf416 = NVMe first) and verify / = nvme0n1p2.

## BOOTED FROM NVMe (user reboot from the desktop, clean; AI read-only check, up 3 min)
- / = /dev/nvme0n1p2, /boot/firmware = /dev/nvme0n1p1, /proc/cmdline root=PARTUUID=5cb58267-02
  (only the NVMe's cmdline.txt says that -> firmware loaded from the NVMe too).
- 0 nvme error lines, no failed units, EXT5V 5.076 V, throttled 0x0.
- SD still inserted: the desktop auto-mounted it at /media/ubuntu/{system-boot,writable}
  (harmless; it is the untouched fallback).

## SD REMOVED -> boots NVMe alone, BUT cloud-init treated it as a NEW MACHINE (12-26 ~11:40)
- User shut down, removed the SD (kept as "AUDACITY SD backup"), booted: / = nvme0n1p2, no
  /dev/mmcblk0, 0 nvme errors, throttled 0x0. Shutdown/boot were clean.
- ssh then failed: "REMOTE HOST IDENTIFICATION HAS CHANGED" (known_hosts line 26, alias
  192.168.68.69). User read the fingerprint on AUDACITY's own terminal: SHA256:G9Zfqx...P7YW+YDSLk,
  key file dated Dec 26 = MATCHES -> genuine, keys regenerated. (AI then connected with a temp
  known_hosts holding only that verified key; HankRearden's known_hosts NOT changed yet.)
- CAUSE: cloud-init found no seed (with the SD gone the boot partition is NVME-BOOT, not
  system-boot) -> new instance "iid-datasource-none" (old one = "nocloud", 2026-10-15) -> re-ran
  once-per-instance modules: new ssh host keys, AND users_groups ran `passwd -l ubuntu` (log line
  2290, journal 11:40:12 "password for 'ubuntu' changed by 'root'") -> ubuntu password LOCKED
  (shadow "!$y$..."; hash intact underneath). Also rewrote /etc/sudoers.d/90-cloud-init-users.
  Netplan files untouched (dates 12-13/12-14); eth0 .72, wlan0 .73 up.
- LESSON: a cloned Ubuntu-raspi root whose boot partition label changes = cloud-init "new
  machine". Disable cloud-init on a finished machine (touch /etc/cloud/cloud-init.disabled).
- User's PuTTY password logins were REJECTED = effect of the lock, not its cause (failed logins
  don't add "!"; Ubuntu has no default lockout).

## FIX (user OK "Go x 3 & commit", 12-26 ~12:09)
1. AUDACITY: sudo passwd -u ubuntu -> passwd -S "P" (same old password works again).
2. AUDACITY: sudo touch /etc/cloud/cloud-init.disabled (cloud-init OFF for good; netplan files
   are plain files and stay).
3. HankRearden C:\Users\jhphe\.ssh\known_hosts: removed old AUDACITY keys (lines 23 = .73 ed25519,
   24-26 = 192.168.68.69 ed25519/rsa/ecdsa) and added the verified new ed25519 key
   (SHA256:G9Zfqx...P7YW+YDSLk) for BOTH 192.168.68.69 and 192.168.68.73. Plain `ssh AUDACITY`
   works again. (known_hosts.old holds only the state after the first removal.)
   PuTTY keeps its OWN key cache: expect one "host key changed" prompt; accept it only if it shows
   the ...P7YW+YDSLk ed25519 fingerprint.
- VERIFIED: PuTTY into AUDACITY accepted the (old) password (user, 12-26).

## Stack INSTALLED IN THE ROVER, on BENCH 16 V via the PCB take-off (12-26 afternoon)
- User: 52Pi now fed from the OSR PCB's battery take-off (own plug); rover on BENCH 16 V power
  (NOT the battery yet); stack mounted in the rover; powered up OK, PuTTY works. Graceful
  shutdowns before the main switch (user well aware). Rover high-centered on a step stool.
- Mounting (user): the OSR PCB hangs upside down from the hinged lid, 5 RoboClaws between the PCB
  and the lid, hiding the Pi's mounting screws. The GPIO ribbon blocks standoffs in the Pi holes
  beside it -> Pi outermost on short screws; then X1001 + SSD (mid-length ribbon); then the 52Pi
  next to the OSR PCB (its long USB-C cable reaches). The X1001 uses only 3 holes -> the 4th
  standoff stack is shimmed with ONE M2.5 nylon washer (slightly thin; a nut is too thick).
  Mixed M2.5 and 4-40 hardware. Hard to take apart -- avoid.
- AI read-only, up 38 min: board 29b1c83e46869c45, / = nvme0n1p2, MAXIO NVMe on lspci,
  EXT5V 5.079 V, throttled 0x0, 47.7 C, 0 nvme errors, no undervoltage lines, no failed units,
  /dev/ttyAMA0 present (dialout), eth0 .72 + wlan0 .73.
  (12-19 via the OSR PCB 5 V regulator: 4.79 V + undervoltage, 0x50000 -> the 52Pi on the PCB
  take-off fixes it on bench 16 V; still to confirm on the real battery.)

## FIRST RoboClaw contact from the Pi 5 (/dev/ttyAMA0, 115200) -- ALL 5 ANSWER (AI, read-only)
- Driver = the ORIGINAL OSR one (osr-rover-code audacity/jazzy a005955: roboclaw_wrapper.py +
  bundled roboclaw.py), NOT Mike Wimble's roboclaw_driver (Stormy's: one RoboClaw, diff drive).
  scripts/roboclawtest.py is read-only but hard-codes /dev/serial0/1 (absent on the Pi 5) -> used
  an inline python3 with the OSR roboclaw.py instead (reads only; skipped ReadNVM = reloads EEPROM).
- All 5: firmware "USB Roboclaw 2x7a v4.2.8"; logic 4.9-5.1 V; temp 31.7-33.1 C; currents 0 A;
  max current 15 A per motor.
  addr  main V  status      enc modes  vel PID P/I/QPPS (M1 ; M2)             enc M1/M2
  128   16.3    0x80058000  32/32      3.7121/0.6307/4312 ; 3.7121/0.6736/4312   0 / 0
  129   15.7    0x40068000  32/96      3.7121/0.6410/4312 ; 3.8178/0.6646/4125   0 / 0
  130   16.0    0x80058000  64/96      3.7121/0.6393/4500 ; 3.7121/0.6290/4687   0 / 0
  131   16.0    0x40068000  33/33      corners: pos PID P 8, M1 160..1300, M2 100..1265   680 / 648
  132   15.9    0x80058000  33/1       corners: pos PID P 8, M1 320..1460, M2 190..1350  1043 / 807
- Open questions for Motion Studio: (1) status words 0x80058000 / 0x40068000 (Stormy's 4.2.8 shows
  0x80058000 briefly at power-up) -- read the decoded text; (2) main-battery min/max limits read
  0.0..0.0 via the library (real, or a library/firmware quirk?); (3) encoder-mode bits differ:
  132 M2 = 1 (absolute only) while the other corners are 33 (absolute + reverse motor); drives
  mix 32/64/96 (reverse motor / encoder) -- confirm intended per wiring.
- NEXT: user calibrates in Motion Studio.

## Motion Studio session (user, 12-26/27) + AI re-read (read-only)
- 128-131 tested + autotuned (drives: velocity; corners 131: PD), settings written.
- 132 PROBLEM: M2 (left front corner) encoder moves with the wheel, autotunes OK. M1 (left rear
  corner) encoder reads ~1043 REGARDLESS of position; its autotune FREEZES Motion Studio.
  Unplugged encoder reads 4-5. Swapping the two encoder cables -> the fault FOLLOWS the cable/
  encoder (not the RoboClaw input). User: the ~$70 US Digital MA3 has died before.
- ALL 5 SILENT on ttyAMA0 for a while (several reads, also with USB unplugged; multi-unit mode
  confirmed ON for all). They answered again after THREE changes at once: 40-pin ribbon reseated,
  reboot, and PCB/RoboClaw power (on a SEPARATE supply from the Pi stack for testing)
  CONSOLIDATED. Cause NOT isolated; most likely the RESEAT (loose/misaligned ribbon breaks TX/RX
  pins 8/10). (An AI "no common ground" theory was WRONG: the ribbon carries 8 GND pins, so a
  seated ribbon joins the grounds regardless of supplies.)
- Re-read after (up 6 min, EXT5V 5.081 V, 0x0), all v4.2.8, main 15.8-16.3 V:
  addr  status      vel PID P / I / QPPS  (M1 ; M2)            enc M1 / M2
  128   0x80058000  3.7121/0.6547/4125 ; 4.0513/0.7746/4125      0 / 0
  129   0x40068000  3.7121/0.6994/3562 ; 4.1809/0.8613/2625      0 / 0
  130   0xC0048000  3.9306/0.7806/3187 ; 3.8178/0.7247/3375      0 / 0
  131   0xC0048000  pos PD M1 P 17.56 D 365.2 (160..1300); M2 P 16.36 D 371.5 (100..1265)  748 / 737
  132   0x00078000  pos M1 P 8 D 0 (320..1460); M2 P 8 D 0 (190..1350) = UNCHANGED      1044 / 710
- Flags: (1) 132 M1 encoder STUCK at 1043-1044 over 5 s (matches user). (2) 132 shows the OLD
  P 8 / D 0 on BOTH motors -> the M2 autotune did not reach the RoboClaw's memory (Motion Studio
  froze on M1?). (3) drive QPPS (no-load top speed) spread 2625..4125: 129 M2 (left back) 2625 =
  ~36% below 128's 4125 (was 4125 before the retune) -> check for binding / a weak motor.
  CORRECTION: WRONG -- 2625 was a single-run outlier; autotune QPPS scatters ~+/-10% per run, and
  the 10-run warm averages below put all 6 drives within ~3.5%.
  (4) 132 M2 encoder mode still 1 vs 33 on the other corners. (5) main V limits still read 0..0.

## 132 M1 encoder: shaft DOES turn with the wheel (user) -> coupling ruled out
- Steady ~1043 while powered (a broken signal wire would read 4-5 like unplugged) -> the US Digital
  MA3 itself most likely DEAD. REPLACEMENT ORDERED/awaited. Optional proof: meter its signal pin
  while turning the corner. Do NOT autotune / position-command 132 M1 until replaced.

## FINAL TUNES = 10-run AVERAGES (user; warm-up first), written to each RoboClaw + saved to file
- Method: warm the motors up, autotune x10 per motor, average, write to device + save a settings
  file per RoboClaw. Trial data: HankRearden ...\Robotics\Parallax\Stingray\MotionStudioPID.csv
  (+ .qpw). First 129 x10 (no warm-up): M2 started slow (QPPS 3562-3750) and its I fell
  0.755 -> 0.665 over the runs = warming/loosening -> warm-up adopted. (A leading space made one
  cell text, so the sheet's average skipped it; fixed by the user.) AI recomputed every average:
  all match.
- Read back over ttyAMA0 (AI, read-only) after the user fixed 2 typos it caught (128 M1 P 3.8855
  -> 3.7755; 131 M2 D 4,019,067 -> 375.73, which would have made that corner violent):
  drives, velocity P / I / QPPS:
    128  M1 3.7755 / 0.65474 / 4331    M2 3.86292 / 0.68599 / 4219
    129  M1 3.75499 / 0.65961 / 4200   M2 3.74379 / 0.65874 / 4275
    130  M1 3.78606 / 0.68512 / 4181   M2 3.74379 / 0.67676 / 4256
  corner 131, position PD (I 0): M1 P 20.080 D 401.855 (160..1300, QPPS 4725);
    M2 P 16.992 D 375.734 (100..1265, QPPS 4969).
  132: NOT tuned (old P 8 / D 0 both motors, QPPS 5250) -- waits for the M1 encoder.
- Speed: slowest drive avg = 130 M1 4181 QPPS; 90% = ~3760 QPPS = ~2.35 m/s (28 ticks x 26.9
  gear, r 0.075 m) at 16 V bench -> software top speed should stay under the SLOWEST motor's
  ~90%. This also points at the open "rover ~2x the joystick's speed" item: drive_no_load_rpm 31
  is the stock-motor value -- revisit the OSR speed config after tuning.
- QPPS meaning: on the RoboClaw = feed-forward scale (use the warm average or a bit under, never
  above); the 90% cap belongs in the software max speed.

## BACK BURNER (user): compare AUDACITY's RoboClaw safety settings with Stormy's
- Max current (all 15 A now = the 2x7A peak), serial timeout, acceleration (OSR config 0.5 / 0.8),
  main-battery V limits (read 0..0), others set on Stormy. Stormy: articubot_one roboclaw.yaml +
  roboclaw_driver motor_driver.yaml; AUDACITY: live read over ttyAMA0.

## CLOSE-OUT (2026-12-27, end of the night)
### RECAP
1. X1001s: both clean on the AD2 (old max 3.343 V, new 3.267 V; with EN600 #3 3.267 V). Old X1001
   + SSD #2 going back.
2. EN600 #3 up on the new X1001 (Gen 2 x1, 469 MB/s); SD copied to NVMe; AUDACITY boots the NVMe
   alone; SD kept as backup.
3. cloud-init new-instance (SD removed) -> new host keys + locked password -> fixed (unlock,
   cloud-init disabled, known_hosts).
4. Stack in the rover, 52Pi on the OSR PCB's battery take-off (bench 16 V): EXT5V 5.08 V, 0x0.
5. First Pi 5 <-> RoboClaw contact on /dev/ttyAMA0: all 5 answer. A silent spell ended after a
   ribbon reseat + reboot + power consolidation.
6. 128-131 tuned (10-run warm averages) and verified on the devices; 132 waits for an MA3 encoder.
### NEXT
- New MA3 for 132 M1 -> tune 132 (both motors) the same way, read back.
- Back burner: safety settings vs Stormy; OSR speed config (drive_no_load_rpm etc.).
- First ROS drive test (roboclaw_wrapper) on the step stool, wheels free -- after 132.
- git pull ~/audacity on the rover (behind GitHub).
