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

## Decision: meter the OLD X1001 first (user, ~evening)
- User still had the suspect X1001 -> meter it with the LONGER ribbon, NO SSD, then the new one.
- Caveat: a steady 3.3 V does NOT clear the old board (both SSDs died across a power-up/off
  event; a DMM can't see a spike). Bad reading = proven; good reading = still don't use it.
- Stormy shut down for the night (on battery; not needed).

## Old X1001 + longer ribbon, no SSD (up 2 min, read-only)
- User: X1001 blue LED on.
- EXT5V 5.092 V, throttled 0x0, 39.5 C. lspci: bridge + RP1 only. dmesg 0.83 s
  "1000110000.pcie: link down" (expected with no SSD); fast boot.
- User meter (DMM): Pi 5V = 5 V, Pi 3.3V = 3.3 V, X1001 "5V IN" = 5 V.
- M.2 slot 3.3 V pins (70/72/74, the 4-leg row of the short section past the key) are too close
  to probe without shorting -> measure the X1001's 3.3 V regulator output instead (inductor /
  output capacitor; both inductor ends read ~3.3 V DC on a DMM).
- (M.2 layout, user-confirmed: short section = 5 contacts TOP (odd 67-75, mostly GND) + 4 BOTTOM
  (even 68-74; 70/72/74 = 3.3 V) -- 3.3 V touches the SSD's UNDERSIDE.)
- OLD X1001 3.3 V: 3.379 V on BOTH ends of the "1R0" inductor (idle, no SSD) -> within M.2 spec
  3.3 V +/-5% (3.135-3.465). Steady-state OK; does not rule out a power-up/off transient.

## Transient test plan (NOT done yet -- user will set it up another day)
- The DMM's MAX/MIN is far too slow for a power-up/off spike. Use the Analog Discovery 2
  (WaveForms Scope) instead: AD2 GND (black) + 1- (orange/white) -> Pi header pin 6 (GND);
  1+ (orange) -> the OUTPUT end of the X1001's 1R0 inductor (flat ~3.38 V trace; a square wave/fuzz
  = the switching end, move over). Ch1 1 V/div, offset 0.
- Then single-shot captures (edge trigger on Ch1 ~1.5 V): falling = shutdown + unplug, rising =
  power-on. Look for overshoot above ~3.465 V or ringing. OLD X1001 first (the suspect), then the
  NEW one the same way, then compare.

## CLOSE-OUT (2026-12-23)
### RECAP
1. Parts arrived: replacement X1001, EN600 #3, longer PCIe ribbons. EN600 #3 NOT fitted yet.
2. AUDACITY bare stack (Pi 5 29b1c8 + 52Pi + SD) healthy: EXT5V 5.09 V, throttled 0x0.
3. OLD (suspect) X1001 on the longer ribbon, no SSD: blue LED on, boots fast, PCIe link down (no
   device), 5V IN 5 V, 3.3 V = 3.379 V at the 1R0 inductor (in spec at idle).
4. Lesson: M.2 slot pins are too tight to probe; measure the regulator's inductor instead.
5. Stormy shut down for the night (not used).
### NEXT (AUDACITY)
- AD2 transient captures (plan above): old X1001, then the new X1001 (also DMM 3.3 V at its 1R0).
- Only if the NEW X1001 is clean: fit EN600 #3, check link/lspci, then copy SD -> NVMe.
- Old X1001 stays retired whatever it shows (return it with SSD #2).
- Still state at close: AUDACITY powered on with the OLD X1001 fitted, no SSD.
