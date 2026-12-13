# AUDACITY shopping list

Started 2026-12-13. Move items to "Have" when they arrive.

## Ordered (2026-12-13, Amazon)

| Item | Link | Why / notes |
|---|---|---|
| Raspberry Pi 5 Active Cooler (official) | https://www.raspberrypi.com/products/active-cooler/ | The Pi 5 hit its soft temperature limit (throttled=0xe0000, 73.6 C) on first boot with no cooler. Check it clears the X1001 HAT. |
| Geekworm X1001 PCIe-to-M.2 HAT | https://www.amazon.com/dp/B0CPPGGDQT | Same as Stormy ($13.90). Check the fit and the PCIe ribbon route on the OSR control board. |
| Ediloca EN600 PRO 256 GB NVMe SSD | https://www.amazon.com/dp/B0C5D6C1YQ | Same as Stormy ($54.99). M.2 2280. Then copy the SD card to it and boot NVMe-first like Stormy (BOOT_ORDER=0xf416). |

## On hold

| Item | Link | Notes |
|---|---|---|
| 52Pi (GeeekPi) PD Power Extension Board for Raspberry Pi 5 | https://52pi.com/collections/raspberry-pi-1/products/52pi-pd-power-extension-adapter-board-for-raspberry-pi-5 | As on Stormy ($22.94): 12-24 V in (the 14.8 V pack and 16 V bench supply both fit), 5 V out to the Pi 5 and an aux 5 V feed (Stormy's OAK-D). Stacks ABOVE the Pi 5, X1001 below, on M2.5 x 18 mm + 6 mm brass standoffs (https://www.amazon.com/dp/B0FP2QGTD4). On Stormy it replaced a buck converter. The OSR PCB's Pololu D24V50F5 (5 V 5 A) works for now: Pi 4 logs show no under-voltage, and the Pi 5 read 5.21 V on the CanaKit supply. |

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
| Raspberry Pi 5, 8 GB | Running Ubuntu 24.04.5 since 2026-12-13. |
| SanDisk Extreme microSD, 256 GB | Boot card until the NVMe arrives. |
| CanaKit official Pi 5 USB-C power supply (27 W, 5 V 5 A) | Bench power. |
| Intel RealSense D455 | Depth camera candidate (the other is Stormy's OAK-D). |
