# Bill of Materials (BOM)

Extracted from the project build plan and verified against assembled hardware.

| Category | Component / Item | Description / Spec | Role in Robot |
| :--- | :--- | :--- | :--- |
| **Chassis & Drive** | Waveshare Wave Rover Chassis | 4WD metal chassis with 4x geared DC motors, rubber tires, skid-steer setup | Mobile base platform |
| **Embedded Controller** | Waveshare General Driver for Robots (Rev 1.2) | ESP32-based driver with motor H-bridges, IMU, battery management, and female Pi socket | Low-level motor control, telemetry, Wi-Fi AP fallback |
| **Telemetry Display** | 0.91" I2C OLED Display | 128x32 onboard display connected to ESP32 | Shows AP status (`AP: UGV`), IP address, battery voltage |
| **Battery Power** | 3S 18650 Li-ion Battery Pack | ~11.1 V – 12.6 V onboard pack with built-in charger & DC-DC step-down | Powers motors and supplies regulated 5 V to Pi |
| **Onboard Compute** | Raspberry Pi 3B+ | Quad-core ARM Cortex-A53 @ 1.4 GHz, 1 GB LPDDR2 RAM, Wi-Fi (`b8:27:eb:c5:b5:2f`) | Primary ROS 2 hardware bridge (headless) |
| **Storage** | MicroSD Card | 16–64 GB Class 10 / UHS-1 | Hosts Ubuntu Server 22.04 LTS (64-bit) & ROS 2 Humble |
| **LiDAR Sensor** | YDLIDAR T-mini Plus | Model Code `151`, FW `1.2`, Serial `2025042400090062`, 2D 360° scanner (`10 Hz`, `4.00K` sample rate) | Generates `/scan` data for mapping & obstacle avoidance |
| **LiDAR USB Adapter** | YDLIDAR USB-to-UART Adapter | Silicon Labs CP2102 (`10c4:ea60`, `serial=0001`) | Serial data & 5 V power bridge to Pi |
| **Vision Sensor** | OV5647 Camera Module | 5MP CSI sensor (`10-0036`) with 15-pin ribbon cable | Front-facing visual perception |
| **Upper Mounting Plate** | Waveshare `WAVE_ROVER-EP` | Aluminum upper deck with LiDAR circular holes & camera slots | Protects recessed Pi; elevates sensors |
| **Mounting Hardware** | M2.5 x 20–25 mm Standoffs | 4x Male-to-Female brass/nylon standoffs | Suspends upper mounting plate above Pi bay |
| **Fasteners** | M2.5 Screws & Nuts | 4x M2.5 (Pi bay), 2–4x M2.5 x 6/8 mm (LiDAR base) | Secures Pi and LiDAR |
| **Data Cables** | USB Type-C to USB-A Cable | Short cable from ESP32 Type-C port (`CP2102N`, `10c4:ea60`) to Pi USB-A | Serial JSON link for motor commands & telemetry |
| **Data Cables** | LiDAR USB Cable | USB cable from LiDAR adapter to Pi USB-A | Power and data for YDLIDAR |
| **Camera Cable** | 15-pin CSI Ribbon Cable | Flat flex cable from Pi CSI slot to front camera | MIPI CSI camera interface |
