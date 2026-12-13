# AUDACITY

AUDACITY is a NASA/JPL Open Source Rover (OSR), built from the
[v3.1.0 design](https://github.com/nasa-jpl/open-source-rover/tree/v3.1.0), with audacious
ambitions beyond the stock rover: to drive herself through a
[RoboMagellan](http://robogames.net/rules/magellan.php) course, finding and touching orange
traffic cones at GPS waypoints, outdoors, with no help from a human.

Official coffee: [Nespresso Odacio](https://www.nespresso.com/us/en/order/capsules/vertuo/odacio-vertuo-coffee-pods).

<img src="images/nespresso_odacio.png" alt="Nespresso Odacio Vertuo coffee: sleeve, glass and capsule" width="400">

<sub>Image: Nespresso.</sub>

## What is in this repository

This repo holds the notes and orientation for the project, not the robot code.

- `context.txt`: the stable facts about AUDACITY (hardware, software, network, rules, how
  sessions are run). Read this first.
- `notes/NOTES-YYYY-MM-DD-*.md`: one write-up per work session, newest last.
- `.github/copilot-instructions.md`: the start/stop routine for AI assistants working on her.

The robot code is the ROS 2 workspace on AUDACITY at `/home/ubuntu/osr_ws/src/osr-rover-code`,
a fork of the OSR software:
[JHPHELAN/osr-rover-code](https://github.com/JHPHELAN/osr-rover-code).

## Where she is headed

1. Save the existing Pi 4 / Ubuntu 22.04 / ROS 2 Humble code (done 2026-12-13, branch
   `audacity/humble-2024`).
2. Raspberry Pi 5 with Ubuntu 24.04 and ROS 2 Jazzy (done 2026-12-13, on SD card; NVMe next).
3. Port the driving code to Jazzy; joystick driving again.
4. Sensors: LD19 lidar, GPS, IMU, depth camera (OAK-D or Intel RealSense D455), sonar.
5. Autonomy: GPS waypoint navigation with Nav2, then cone finding and touching.

## License

Apache-2.0, see `LICENSE`.
