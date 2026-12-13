# AUDACITY shopping list

Started 2026-12-13. Move items to "Have" when they arrive.

## To buy

| Item | Why | Notes |
|---|---|---|
| NVMe SSD + Pi 5 NVMe adapter | Faster and more shake-proof than a microSD card on a bouncing rover | Adapter that mounts UNDER the Pi (e.g. Pimoroni NVMe Base) may fit on the OSR PCB under the Pi -- check clearance and the PCIe ribbon route first. 256-512 GB; M.2 length (2230 .. 2280) must suit the adapter. Known good on Stormy: EDILOCA EN600Pro 256 GB. Then set the boot order NVMe-first like Stormy (BOOT_ORDER=0xf416). |
| Raspberry Pi 5 Active Cooler (official) | Pi 5 throttles under ROS load, worse outdoors in the sun | If an NVMe adapter goes on TOP of the Pi instead, check the cooler fits under it. |
| 52Pi power board (as on Stormy) and/or a 5 V 5 A+ buck converter | Pi 5 wants 5 V at 5 A to give USB its full 1.6 A (lidar, camera, GPS on USB) | The OSR PCB's Pololu D24V50F5 is already a 5 V 5 A step-down (buck) regulator. The Pi 4 logs show NO under-voltage ever (12-13), so this is about Pi 5 headroom and wiring, not a known fault. |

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
| Raspberry Pi 5, 8 GB | For the Pi 4 -> Pi 5 upgrade. |
| SanDisk Extreme microSD, 256 GB | For Ubuntu 24.04 + ROS 2 Jazzy until an NVMe arrives. |
| Intel RealSense D455 | Depth camera candidate (the other is Stormy's OAK-D). |
