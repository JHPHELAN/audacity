# AUDACITY shopping list

Started 2026-12-13. Move items to "Have" when they arrive.

## On hold

| Item | Link | Notes |
|---|---|---|
| 52Pi (GeeekPi) PD Power Extension Board for Raspberry Pi 5 | https://52pi.com/collections/raspberry-pi-1/products/52pi-pd-power-extension-adapter-board-for-raspberry-pi-5 | As on Stormy ($22.94): 12-24 V in (the 14.8 V pack and 16 V bench supply both fit), 5 V out to the Pi 5 and an aux 5 V feed (Stormy's OAK-D). Stacks ABOVE the Pi 5, X1001 below, on M2.5 x 18 mm + 6 mm brass standoffs (https://www.amazon.com/dp/B0FP2QGTD4). On Stormy it replaced a buck converter. The OSR PCB's Pololu D24V50F5 (5 V 5 A) works for now: Pi 4 logs show no under-voltage, and the Pi 5 read 5.21 V on the CanaKit supply. |
| M2.5 brass standoff assortment kit (male/female, several lengths incl. 5 mm) | (any kit) | Small parts are cheaper as a kit than in 4s. Wanted 2026-12-14: 4x M2.5 x 5 mm M/F would have held the X1001/NVMe in place while mounting the Pi stack. Covers Stormy and AUDACITY. |

## To decide, then buy

| Item | Notes |
|---|---|
| GPS receiver | RoboMagellan forbids differential GPS / RTK correction; plain on-board GPS only. |
| IMU | Or use the D455's built-in IMU. |
| Sonar | Close-range obstacles, glass, and cone touching. |
| Fail-safe stop (wireless or tether) | Mandatory: letting go must stop all motion within 3 s. |
| LD19 lidar | Same type as Stormy; check whether a spare is on hand. |

## Have

| Item | Notes |
|---|---|
| Raspberry Pi 5, 8 GB | Running Ubuntu 24.04.5 since 2026-12-13. That board (bad header pins 8/10) went to Stormy on 2026-12-14; AUDACITY gets Stormy's Pi 5 (with its Active Cooler). |
| SanDisk Extreme microSD, 256 GB | Boot card until the NVMe is set up. |
| CanaKit official Pi 5 USB-C power supply (27 W, 5 V 5 A) | Bench power. |
| Intel RealSense D455 | Depth camera candidate (the other is Stormy's OAK-D). |
| Raspberry Pi 5 Active Cooler (https://www.amazon.com/dp/B0CW164TCW) | Arrived 2026-12-14. Fitted to the bad-pin board for Stormy; AUDACITY uses the cooler already on Stormy's old board. |
| Geekworm X1001 PCIe-to-M.2 HAT (https://www.amazon.com/dp/B0CPPGGDQT) | Arrived 2026-12-14. Same as Stormy. Check the fit and the PCIe ribbon route on the OSR control board. |
| Ediloca EN600 PRO 256 GB NVMe SSD (https://www.amazon.com/dp/B0C5D6C1YQ) | Arrived 2026-12-14. Same as Stormy. Copy the SD card to it and boot NVMe-first (the board's EEPROM is already BOOT_ORDER=0xf416). |
