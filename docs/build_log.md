# Project Build Log

Chronological record of steps taken, issues encountered, root causes, fixes, and verification results.

---

## Initial Bringup (prior to 2026-11-07)
- **Physical assembly:** Seated Raspberry Pi 3B+ upside-down onto the Wave Rover's recessed 40-pin female bay socket (Rev 1.2 driver board), routing USB cables for both ESP32 and YDLIDAR plus the OV5647 CSI ribbon.
- **OS & ROS 2:** Installed **Ubuntu Server 22.04 LTS (64-bit, `arm64`)** headless with **2 GB swap** and **`ros-humble-ros-base`** (bare-metal, no Docker to preserve 1 GB RAM).
- **Serial permissions:** Added user `rover` to `dialout` group.
- **USB serial mapping confirmed (by unplug test):**
  - Unplugging YDLIDAR removed `/dev/ttyUSB0` → YDLIDAR serial `0001`, ESP32 base serial `baaa2131c172ef118e1c784f8fcc3fa0`.
- **Issue — udev symlinks didn't appear:**
  - *What happened:* After writing `/etc/udev/rules.d/99-wave-rover.rules` and running `sudo udevadm trigger`, `/dev/ydlidar` and `/dev/rover_base` did not exist.
  - *Root cause:* Pasting into `nano` clumped `# comment` lines onto the same line as the rules (turning the rules into comments), and `udevadm trigger` wasn't scoped with `--subsystem-match=tty`.
  - *Fix:* Put each rule on its own line separate from comments, switched to `KERNEL=="ttyUSB*"`, and ran `sudo udevadm trigger --subsystem-match=tty` (saved in [config/udev/99-wave-rover.rules](../config/udev/99-wave-rover.rules)).

---

## 2026-11-07 — Planning & Repo Structure
- Extracted BOM, hardware setup procedure, and initial Git layout from `Budget AMR Build Plan and Checklist.docx`.

---

## 2026-12-06 — Reconnect, Clock Sync, Kernel Check & LiDAR Verification

### 1. SSH "Connection Refused" (IP Drift)
- **What happened:** `ping 192.168.68.103` succeeded, but `ssh rover@192.168.68.103` returned `Connection refused`.
- **Root cause:** After a long gap, the router reassigned the rover's old DHCP IP (`192.168.68.103`, recorded in `~/.bash_history` and `~/.ssh/known_hosts`) to the Mac's `en0` interface (`a4:83:e7:81:f6:63`). The Mac was pinging itself with Remote Login off.
- **Fix / Result:** Resolved mDNS `rover.local` → **`192.168.68.102`** (Pi MAC `b8:27:eb:c5:b5:2f`), verified TCP port `22` open. Use `ssh rover@rover.local` going forward (and optionally reserve a static DHCP lease or add a `~/.ssh/config` alias).

### 2. Hardware Detection Check (Kernel Level)
- **Camera `video` group & device nodes:**
  - `/dev/video0`, `/dev/video13–16`, `/dev/media3` present alongside standard Pi ISP/codec nodes (`video10–12`, `18`, `20–23`, `31`).
  - `dmesg` initially failed with `Operation not permitted` (requires `sudo` on Ubuntu 22.04).
- **`sudo dmesg | grep -iE "ov5647|unicam|cp210"` confirmed:**
  - `usb 1-1.2`: `CP2102 USB to UART Bridge Controller` → `ttyUSB0` (LiDAR)
  - `usb 1-1.1.3`: `CP2102N USB to UART Bridge Controller` → `ttyUSB1` (Wave Rover ESP32)
  - `ov5647 10-0036`: OmniVision OV5647 detected on I2C bus 10, address `0x36` (benign V4L2 deprecation warning: *"Consider updating driver ov5647 to match on endpoints"*).

### 3. `git clone` TLS Certificate Failure (System Clock)
- **What happened:** `git clone https://github.com/YDLIDAR/YDLidar-SDK.git` failed with:
  `server certificate verification failed. CAfile: none CRLfile: none`.
- **Root cause:** Pi 3B+ has no hardware RTC; system clock was stuck at `Oct 12` (visible in `ls -l /dev/video*` timestamps).
- **Fix / Result:** Applied permanent NTP sync configuration (`systemd-timesyncd` drop-in / `chrony` guidance provided; user confirmed issue fixed).

### 4. Power & Thermal Check
- **`vcgencmd get_throttled`:** returned **`throttled=0x80008`**.
- **Interpretation:**
  - `0x8` (bit 3) + `0x80000` (bit 19): **Soft temperature limit (`60 °C` on Pi 3B+)** active now and occurred since boot. Normal inside the enclosed chassis bay during builds; scales CPU gently from 1.4 GHz to 1.2 GHz.
  - Undervoltage bits (`0x1` / `0x10000`) are **`0`** → 5 V power rail is healthy.
- **Follow-up:** Consider adding a small heatsink or 5 V fan later.

### 5. YDLIDAR T-mini Plus Bringup & Verification
- **Built:** `YDLidar-SDK` (`1.2.20`) with `make -j2` + `sudo make install && sudo ldconfig`.
- **Cloned:** `ydlidar_ros2_driver` (`humble` branch, driver version `1.0.1`) into `~/rover_ws/src`.
- **Issue — `Fail to get baseplate device information!` + `Timeout count: 1..3`:**
  - *Log showed:* `Lidar successfully connected [/dev/ydlidar:115200]`.
  - *Root cause:* Installed `~/rover_ws/install/ydlidar_ros2_driver/share/ydlidar_ros2_driver/params/ydlidar.yaml` still had `baudrate: 115200` and `support_motor_dtr: true`, whereas T-mini Plus requires `baudrate: 230400` and `support_motor_dtr: false`.
  - *Discovery:* The cloned `humble` branch already includes `params/Tmini.yaml` (`lidar_type: 1`, `intensity_bit: 8`) and `params/Tmini-Plus-SH.yaml` (`lidar_type: 0`, `intensity_bit: 16`).
- **Testing both presets (with `port: /dev/ydlidar`):**
  - Identified hardware: **Model Code `151`**, **`Model: Tmini Plus`**, Firmware `1.2`, Hardware `1`, Serial `2025042400090062`, `10.00 Hz`, Fixed Size `430`, Sample Rate `4.00K`.
  - `Tmini-Plus-SH.yaml` triggered `[info] The intensity has been automatically adjusted to[8]bit`, confirming **`Tmini.yaml`** (`lidar_type: 1`, `intensity_bit: 8`) is the exact preset (saved in [config/ydlidar/Tmini.yaml](../config/ydlidar/Tmini.yaml)).
- **Startup checksum error explained:**
  - Saw one `[error] Checksum error` + `[warn] Real points 432 > fixed points 430` right at startup, then clean operation for 33 seconds until `Ctrl+C`. Normal startup partial-packet transient while motor locks speed.
- **Verification:** Confirmed live `/scan` data streaming cleanly (~10 Hz).
- **Pending confirmation:** Confirm whether `Tmini.yaml` was copied over `ydlidar.yaml` and `ydlidar_ros2_driver` rebuilt on the Pi so `ydlidar_launch.py` defaults to it without needing `params_file:=...`.

### 6. Camera Prerequisite Install Blocked by `unattended-upgrades`
- **What happened:** `sudo apt install -y libcamera-dev libcamera-tools ...` hung waiting on `/var/lib/dpkg/lock-frontend` held by `unattended-upgr` (PID `2449`).
- **Root cause:** Once the clock synced from Oct 12 to Dec 6, Ubuntu's automatic background updater triggered.
- **Fix:** Waited for `unattended-upgr` to exit cleanly (with optional recommendation to disable `unattended-upgrades` on the 1 GB Pi so it doesn't spike CPU/SD I/O during ROS runs).

---

## 2026-12-28 — OV5647 Camera Verification & Repo Initialization

### 1. `cam -l` Segmentation Fault
- **What happened:** Running `cam -l` crashed with `Segmentation fault (core dumped)`.
- **Root cause:** `dpkg -l | grep libcamera` revealed Ubuntu 22.04's apt repository had installed a June 2020 snapshot:
  `libcamera-dev` / `libcamera-tools` / `libcamera0` version **`0~git20200629+e7aa92a-9`**, which is incompatible with modern Pi unicam kernels.
- **What worked:**
  1. Purged the broken 2020 packages (`sudo apt purge -y libcamera-dev libcamera-tools libcamera0 && sudo apt autoremove -y`).
  2. Installed **`ros-humble-camera-ros`** via `apt` (pulls in a newer compatible `ros-humble-libcamera` without a 30–45 minute source compile on the 1 GB Pi 3B+).
  3. Launched `ros2 run camera_ros camera_node --ros-args -p width:=640 -p height:=480`.
- **Harmless warning noted:**
  `[ERROR] [camera_calibration_parsers]: Unable to open camera calibration file [/home/rover/.ros/camera_info/ov5647__base_soc_i2c0mux_i2c_1_ov5647_36_640x480.yaml]`
  — Expected until checkerboard calibration is performed; confirms sensor path `/base/soc/i2c0mux/i2c@1/ov5647@36` is active at `640x480`.
- **Verification:** Confirmed `/camera/image_raw` streaming at **~15 Hz**.

### 2. Packaging Decision
- Keeping unmodified upstream `ros-humble-camera-ros` + `ros-humble-libcamera` installed via `apt` (standard ROS 2 practice, saves RAM/SD wear/build time). Custom robot packages, launch files, YAML configs, and calibration files will live in `rover_ws/src` and this Git repository.

### 3. Git Repository Initialized
- Created local repository at `~/Documents/amr-rover` with BOM, hardware setup guide, build log, udev rules, and verified `Tmini.yaml`.

---

## Next Steps
1. Verify on Pi that `Tmini.yaml` is set as default `ydlidar.yaml` (and check whether `unattended-upgrades` should be disabled).
2. Test ESP32 Wave Rover base communication over `/dev/rover_base` (`115200` baud, JSON `{"T":1}` heartbeat/telemetry).
3. Create custom ROS 2 package(s) inside `rover_ws/src` (`wave_rover_serial` / `rover_bringup` / `rover_description` URDF + TF tree).
4. Optional: Calibrate OV5647 camera and store the YAML in `config/camera/`.
5. Push repository to GitHub/GitLab remote and clone/sync config to the Pi.
