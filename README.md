# AMR Rover (Wave Rover + Raspberry Pi 3B+ + ROS 2 Humble)

Autonomous Mobile Robot project built on the **Waveshare Wave Rover** 4WD chassis with a **Raspberry Pi 3B+** running **Ubuntu Server 22.04 LTS (64-bit)** and **ROS 2 Humble** (bare-metal, headless).

## Hardware Overview
- **Base:** Waveshare Wave Rover chassis + General Driver for Robots (Rev 1.2, ESP32)
- **Compute:** Raspberry Pi 3B+ (1 GB RAM, 2 GB swap) — hostname `rover.local` (MAC `b8:27:eb:c5:b5:2f`)
- **LiDAR:** YDLIDAR T-mini Plus (Model Code `151`, FW `1.2`, `/dev/ydlidar`, `230400` baud)
- **Camera:** OV5647 5MP CSI camera (`/base/soc/i2c0mux/i2c@1/ov5647@36`)

## Current Project Status
| Subsystem | Status | Notes |
| :--- | :--- | :--- |
| Hardware assembly & power | Verified | `vcgencmd get_throttled` = `0x80008` (no undervoltage; 60 °C soft thermal limit active in bay) |
| SSH & NTP time sync | Verified | Use `ssh rover@rover.local` (avoids DHCP IP drift) |
| USB udev rules | Configured | `/dev/ydlidar` & `/dev/rover_base` (see [config/udev/99-wave-rover.rules](config/udev/99-wave-rover.rules)) |
| YDLIDAR T-mini Plus (`/scan`) | Verified | `ydlidar_ros2_driver` (`humble` branch) + `Tmini.yaml` streaming at ~10 Hz |
| OV5647 Camera (`/camera/image_raw`) | Verified | `ros-humble-camera-ros` (`apt`) streaming `640x480` at **~15 Hz** (uncalibrated) |
| Wave Rover ESP32 ROS 2 node | Pending | Next step: test & build `/dev/rover_base` serial bridge |
| Camera calibration | Pending | Harmless missing calibration YAML error until calibrated |

## Repository Layout
```text
amr-rover/
├── .gitignore
├── README.md
├── config/
│   ├── udev/
│   │   └── 99-wave-rover.rules
│   └── ydlidar/
│       └── Tmini.yaml
├── docs/
│   ├── bom.md
│   ├── build_log.md
│   └── hardware_setup.md
└── rover_ws/
    └── src/
```

## Documentation
- [docs/build_log.md](docs/build_log.md) — Chronological engineering log: steps taken, failures, root causes, and fixes
- [docs/bom.md](docs/bom.md) — Bill of Materials
- [docs/hardware_setup.md](docs/hardware_setup.md) — Physical assembly, wiring, power, and udev setup

## Quick Reference Commands (on Pi)
```bash
# Connect
ssh rover@rover.local

# Source ROS 2 workspace
source /opt/ros/humble/setup.bash
source ~/rover_ws/install/setup.bash

# LiDAR
ros2 launch ydlidar_ros2_driver ydlidar_launch.py params_file:=$HOME/rover_ws/src/ydlidar_ros2_driver/params/Tmini.yaml

# Camera (640x480)
ros2 run camera_ros camera_node --ros-args -p width:=640 -p height:=480
```
