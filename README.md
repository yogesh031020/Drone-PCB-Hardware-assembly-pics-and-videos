# Drone PCB, Hardware Assembly & Flight Test Media Showcase
> [!IMPORTANT]
> This repository serves as a high-fidelity visual showroom for custom drone flight controller PCBs, mechanical drone assembly schematics, wiring mapping logs, and actual autonomous flight test demonstration videos.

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

## 📺 Section 2: Autonomous Flight Test & Simulation Videos
Interactive flight test records proving failsafe execution under EKF3 audit, and 3D visual obstacle avoidance in simulation.

### 🛸 Video Telemetry Player Links
GitHub displays MP4 files directly inside the browser. Simply click the links below to stream the flight footages:

1.  **Vanguard Failsafe Landing Demo [MP4 Video]**
    *   *Description*: Real flight test demonstrating high-speed attitude control failsafe recovery, EKF3 state estimation audit, and autonomous emergency precision landing.
    *   *Link*: [Play failsafe landing video (raw/main/videos/vanguard_failsafe_landing_demo.mp4)](videos/vanguard_failsafe_landing_demo.mp4)

2.  **Vanguard Take-off & Stable Hover Demo [MP4 Video]**
    *   *Description*: Quadcopter take-off sequences and stable GPS-denied altitude hold hover validation.
    *   *Link*: [Play stable hover video (raw/main/videos/vanguard_takeoff_hover_demo.mp4)](videos/vanguard_takeoff_hover_demo.mp4)

3.  **AirSim 3D Obstacle Avoidance Simulation [MP4 Video]**
    *   *Description*: Autonomy flight stack navigating complex urban environment using vector field histograms and real-time octomap obstacle avoidance.
    *   *Link*: [Play AirSim simulation video (raw/main/videos/AirSimNH%20(64-bit%20Development%20PCD3D_SM5)%20OA.mp4)](videos/AirSimNH%20(64-bit%20Development%20PCD3D_SM5)%20OA.mp4)
