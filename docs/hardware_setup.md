# Hardware Setup Procedure

## Architecture Decision
- **Bare-metal Ubuntu Server 22.04 LTS (64-bit) + `ros-humble-ros-base`** on the Raspberry Pi 3B+ (no Docker, no Desktop GUI) to keep RAM usage low on the 1 GB board.
- **2 GB swapfile** configured on the Pi to avoid OOM during `colcon` / C++ builds.
- Heavy workloads (Nav2, SLAM, RViz, simulation) will be offloaded to the workstation PC.

## Phase 1: Raspberry Pi 3B+ Physical Installation
1. Flip the Raspberry Pi 3B+ **upside down** (component side facing into the chassis bay).
2. Align the Pi's 40-pin male GPIO header with the **40-pin female socket on the left side** of the recessed bay and seat firmly.
   - This header supplies regulated **5 V and GND** from the rover's DC-DC converter (no separate Pi power cable needed).
   - This header does **not** carry ESP32 motor serial control in default firmware.
3. Secure the Pi corners to the four mounting bosses with M2.5 screws.

## Phase 2: Cable Routing
1. **Camera CSI ribbon:** Route smoothly out from under the MicroSD slot toward the front bumper with no sharp 90° creases.
2. **ESP32 serial link:** Connect the short USB cable from the ESP32 driver board's Type-C port to a Pi USB-A port.
3. **LiDAR cable:** Route the LiDAR USB cable through the top chassis cutout to a second Pi USB-A port.

## Phase 3: Upper Mounting Plate (`WAVE_ROVER-EP`)
1. Install four **M2.5 x 20–25 mm** male-to-female standoffs into the outer chassis corner holes.
2. Mount the **YDLIDAR T-mini Plus** over the center circular hole pattern (12/6 o'clock holes or curved slots) with M2.5 x 6–8 mm screws from underneath, orienting the JST connector toward the rear cable cutout.
3. Mount the **OV5647** camera module onto the front bumper slot facing forward and attach the CSI ribbon.
4. Pass cables through the rear cutout and fasten the upper plate onto the four standoffs.

## Phase 4: Power & Thermal Checks
1. Toggle rover power on.
   - OLED Line 1: `AP: UGV`
   - OLED Line 4: Battery voltage (`11.1 V` – `12.6 V`)
   - Pi LEDs: solid RED (5 V rail good), flickering GREEN (SD activity)
2. Verify power/thermals via SSH:
   ```bash
   vcgencmd get_throttled
   vcgencmd measure_temp
   ```
   - `0x0`: ideal.
   - `0x80008`: no undervoltage, soft thermal limit (`60 °C`) active (observed on this build inside the enclosed bay). Consider adding a heatsink/small fan later.

## Phase 5: Persistent USB Serial Rules (udev)
Both USB-UART bridges share `idVendor=10c4` / `idProduct=ea60` (Silicon Labs CP210x), distinguished by unique `ATTRS{serial}` values:

| Device | Chip / Bus | `ATTRS{serial}` | Symlink |
| :--- | :--- | :--- | :--- |
| YDLIDAR T-mini Plus | CP2102 (`usb 1-1.2`) | `0001` | `/dev/ydlidar` |
| Wave Rover ESP32 Base | CP2102N (`usb 1-1.1.3`) | `baaa2131c172ef118e1c784f8fcc3fa0` | `/dev/rover_base` |

Install [config/udev/99-wave-rover.rules](../config/udev/99-wave-rover.rules) on the Pi (keep each rule strictly on its own line, separate from `#` comments):
```bash
sudo cp 99-wave-rover.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=tty
ls -l /dev/ydlidar /dev/rover_base
```

Ensure user permissions include both `dialout` (serial) and `video` (camera):
```bash
groups
# If missing:
sudo usermod -aG dialout,video $USER
```

## Phase 6: Sensor Sanity Checks
1. **LiDAR:** Confirm `/scan` streams at ~10 Hz via `ydlidar_ros2_driver` (`params/Tmini.yaml`).
2. **Camera:** Confirm `/camera/image_raw` streams at ~15 Hz (`640x480`) via `ros-humble-camera-ros`.
3. **Rover Base (ESP32):** Quick manual serial test:
   ```bash
   python3 -m serial.tools.miniterm /dev/rover_base 115200
   # Send: {"T":1}  (exit with Ctrl+])
   ```
