# Drone PCB, Hardware Assembly & Flight Test Media Showcase
> [!IMPORTANT]
> This repository serves as a high-fidelity visual showroom for custom drone flight controller PCBs, mechanical drone assembly schematics, and actual flight testing videos captured during professional company flight trials.

---

## 🛠️ Section 1: AeroCore-S3 Flight Controller PCB & Mechanical Integration
This section documents the hardware development lifecycle of the **AeroCore-S3 Flight Controller**, a custom ESP32-S3 based flight stack compatible with ArduPilot.

### 📷 Hardware Showcase Gallery

| Board Layout (Top View) | Integrated Drone Chassis |
|:---:|:---:|
| <img src="images/aerocore_board_top.jpg" width="400" alt="PCB Board Top Layout"> | <img src="images/aerocore_drone.jpg" width="400" alt="AeroCore Assembled Drone"> |
| *High-precision BMI270 & BMP581 sensor positioning and logic level shifting circuits.* | *Assembled quadcopter frame with onboard AeroCore-S3 flight controller.* |

### 🔍 Mechanical & Solder Details

| Solder Symmetrical Wiring (Bottom) | Final Power Integration | Side Profile |
|:---:|:---:|:---:|
| <img src="images/aerocore_wiring_bottom.jpg" width="260" alt="Solder wiring bottom view"> | <img src="images/aerocore_final_assembly_power.jpg" width="260" alt="Power assembly distribution"> | <img src="images/aerocore_final_assembly_side.jpg" width="260" alt="Side profile assembly"> |
| *Hand-soldered high-speed data bus symmetry (SPI, I2C, UART).* | *Power distribution unit (PDU) layout and isolation rings.* | *Chassis layers, ESC distribution boards, and shock dampening mounts.* |

---

## 📺 Section 2: Professional Drone Flight Testing & Operations (Company Trials)
Curated collection of flight test records and hardware calibration runs captured during professional development and field testing operations in the drone industry.

### 🛸 Video Telemetry Player Links
GitHub displays MP4 files directly inside the browser. Simply click the links below to stream the flight footage:

#### 1. 🌾 Autonomous Field Flight Trials & Testing
*   **Video file**: `20260405_122154.mp4` (21.9 MB)
*   *Description*: Real-world autonomous flight trial validating trajectory mapping, yaw control loop tracking, and landing target lock.
*   *Link*: [Play autonomous field trial video](videos/20260405_122154.mp4)

#### 2. ⚡ Multi-Rotor Stabilization & Attitude Control Tests
*   **Video files**: 
    *   `VID-20260202-WA0011.mp4` (8.6 MB) — [Play stabilization test run 1](videos/VID-20260202-WA0011.mp4)
    *   `VID-20260202-WA0012.mp4` (17.9 MB) — [Play stabilization test run 2](videos/VID-20260202-WA0012.mp4)
*   *Description*: Flight stabilization runs under dynamic wind loads testing real-time IMU attitude correction and ESC thrust response times.

#### 3. 🛰️ Industrial Avionics Calibration & System Bench Tests
*   **Video files**:
    *   `1000207689.mp4` (24.5 MB) — [Play avionics bench test 1](videos/1000207689.mp4)
    *   `1000207692.mp4` (24.4 MB) — [Play avionics bench test 2](videos/1000207692.mp4)
*   *Description*: High-speed indoor telemetry acquisition, transceiver pairing calibration, and onboard sensor vibration isolation testing.

#### 4. 🛑 Emergency Failsafe Recovery & SITL Avoidance
*   **Video files**:
    *   `vanguard_failsafe_landing_demo.mp4` (361 KB) — [Play failsafe audit landing](videos/vanguard_failsafe_landing_demo.mp4)
    *   `vanguard_takeoff_hover_demo.mp4` (1.4 MB) — [Play stable hover verification](videos/vanguard_takeoff_hover_demo.mp4)
    *   `AirSimNH (64-bit Development PCD3D_SM5) OA.mp4` (19.5 MB) — [Play obstacle avoidance simulation](videos/AirSimNH%20(64-bit%20Development%20PCD3D_SM5)%20OA.mp4)
*   *Description*: Advanced EKF3 state estimate audits, emergency precision landing recovery loops, and simulation-based voxel grid obstacle avoidance runs.
