# Drone PCB, Hardware Assembly & Flight Test Media Showcase
> [!IMPORTANT]
> This repository serves as a high-fidelity visual showroom for custom drone flight controller PCBs, mechanical drone assembly prototypes, industrial fleet setups, and actual flight testing videos captured during professional company flight trials.

---

## 🛠️ Section 1: Custom Flight Controller PCB, Perfboard Prototyping & Assembly
This section documents the hands-on hardware development, electrical debugging, and structural assembly lifecycle of custom multi-rotor UAV platforms.

### 📷 1. AeroCore-S3 Perfboard Prototype & Logic Board
*   **Image File**: `images/aerocore_prototype_board.png`
*   *Description*: Close-up of the custom ESP32-S3 flight controller perfboard prototype. Integrates custom voltage regulators, logic level converters, high-precision sensors (BMI270 IMU, BMP581 Baro), filter capacitors, and a FlySky FS-iA6B 2.4GHz 6-channel RC receiver actively paired with glowing telemetry status LEDs.
*   *View*: 
    <br><img src="images/aerocore_prototype_board.png" width="450" alt="AeroCore Perfboard Board Prototype">

### 📷 2. Quadcopter Symmetrical Assembly & Flight Chassis
*   **Image Files**: 
    *   `images/quadcopter_blue_table_assembly.png` (Quadcopter Blue Table Showcase)
    *   `images/quadcopter_top_down_geometry.png` (Top-Down Orthographic Symmetry)
*   *Description*: Symmetrical quadcopter build integrating the custom flight controller stack. Propeller tracking, ESC signal isolation, and aerodynamic balancing are optimized.
*   *Gallery*:
    <table>
      <tr>
        <td align="center"><b>Industrial Presentation Showcase</b></td>
        <td align="center"><b>Top-Down Symmetrical Flight Geometry</b></td>
      </tr>
      <tr>
        <td><img src="images/quadcopter_blue_table_assembly.png" width="400" alt="Quadcopter Assembly on Blue Presentation Stand"></td>
        <td><img src="images/quadcopter_top_down_geometry.png" width="400" alt="Top-Down Orthographic Quadcopter Geometry"></td>
      </tr>
      <tr>
        <td><i>Quadcopter chassis integration showing custom flight controller mounting, signal routing, and receiver layout.</i></td>
        <td><i>Top-down view verifying mechanical motor alignment, balanced 10-inch props, and dynamic training mounts.</i></td>
      </tr>
    </table>

### 📷 3. Dynamic Telemetry & Active Status Floor Test
*   **Image File**: `images/drone_led_stabilization_test.png`
*   *Description*: Active status test run of the quadcopter platform with ground-training stabilizers. High-intensity under-chassis red LEDs active, indicating flight controller boot success, receiver synchronization, and telemetry logging status.
*   *View*:
    <br><img src="images/drone_led_stabilization_test.png" width="400" alt="Drone Active Status Floor Test">

### 📷 4. Folding Drone Teardown & Microcontroller Reverse-Engineering
*   **Image File**: `images/folding_drone_teardown_bench.jpg`
*   *Description*: Detailed teardown and reverse-engineering of a folding drone platform on the electronics workbench. Investigating motor gear assemblies, internal structural linkages, and wiring a custom micro-controller development board to tap motor controllers and analyze sensor bus signals.
*   *View*:
    <br><img src="images/folding_drone_teardown_bench.jpg" width="600" alt="Folding Drone Teardown Workbench">

---

## 🛰️ Section 2: Industrial Multi-UAV Fleets, Ducted Mapping & Micro-Robotics
This section showcases the diverse range of robotic drone platforms, ducted sensor arrays, and micro-swarm flight systems deployed in industrial testing and mapping applications.

### 📷 1. Multi-UAV Fleet Operations Showcase
*   **Image File**: `images/multi_uav_fleet_presentation.png`
*   *Description*: An impressive line-up of professional flight platforms developed during industrial company operations. Includes custom long-endurance quadcopters with telemetry transceivers, commercial copter bodies, and central robotic mapping chassis configurations displayed on an industrial presentation stand.
*   *View*:
    <br><img src="images/multi_uav_fleet_presentation.png" width="600" alt="Multi-UAV Fleet Presentation Showcase">

### 📷 2. Ducted Cinewhoop Stereo-Mapping UAV
*   **Image File**: `images/cinewhoop_ducted_stereo_mapping.png`
*   *Description*: Custom ducted cinewhoop platform engineered for indoor mapping and inspection. Equipped with a stereoscopic dual-camera visual tracking sensor on the nose, enabling real-time Visual Inertial Odometry (VIO), high-density spatial voxel grid mapping (Octomap), and robust GPS-denied obstacle avoidance in narrow spaces.
*   *View*:
    <br><img src="images/cinewhoop_ducted_stereo_mapping.png" width="450" alt="Ducted Cinewhoop Stereo-Mapping UAV">

### 📷 3. Pluto Micro-UAV Swarm Robotics Platform
*   **Image File**: `images/micro_drone_esp8266_pcb.png`
*   *Description*: Top-down layout of a micro quadcopter platform equipped with prop guard rings and an integrated logic mainboard. Features an onboard ESP8266 Wi-Fi microcontroller core and PCB antenna, designed for swarm coordination tests, peer-to-peer localized mesh networks, and micro-aerial vehicle (MAV) controls validation.
*   *View*:
    <br><img src="images/micro_drone_esp8266_pcb.png" width="400" alt="Pluto Micro-UAV ESP8266 PCB Layout">

---

## 📺 Section 3: Professional Drone Flight Testing & Operations (Company Trials)
Curated collection of flight test records and hardware calibration runs captured during professional development and field testing operations in the drone industry.

### 🛸 Video Telemetry Player Links
GitHub displays MP4 files directly inside the browser. Simply click the links below to stream the flight footage:

#### 1. 🌾 Autonomous Field Flight Trials & Testing
*   **Video file**: `videos/20260405_122154.mp4` (21.9 MB)
*   *Description*: Real-world autonomous flight trial validating trajectory mapping, yaw control loop tracking, and landing target lock.
*   *Link*: [Play autonomous field trial video](videos/20260405_122154.mp4)

#### 2. ⚡ Multi-Rotor Stabilization & Attitude Control Tests
*   **Video files**: 
    *   `videos/VID-20260202-WA0011.mp4` (8.6 MB) — [Play stabilization test run 1](videos/VID-20260202-WA0011.mp4)
    *   `videos/VID-20260202-WA0012.mp4` (17.9 MB) — [Play stabilization test run 2](videos/VID-20260202-WA0012.mp4)
*   *Description*: Flight stabilization runs under dynamic wind loads testing real-time IMU attitude correction and ESC thrust response times.

#### 3. 🛰️ Industrial Avionics Calibration & System Bench Tests
*   **Video files**:
    *   `videos/1000207689.mp4` (24.5 MB) — [Play avionics bench test 1](videos/1000207689.mp4)
    *   `videos/1000207692.mp4` (24.4 MB) — [Play avionics bench test 2](videos/1000207692.mp4)
*   *Description*: High-speed indoor telemetry acquisition, transceiver pairing calibration, and onboard sensor vibration isolation testing.

#### 4. 🛑 Emergency Failsafe Recovery & SITL Avoidance
*   **Video files**:
    *   `videos/vanguard_failsafe_landing_demo.mp4` (361 KB) — [Play failsafe audit landing](videos/vanguard_failsafe_landing_demo.mp4)
    *   `videos/vanguard_takeoff_hover_demo.mp4` (1.4 MB) — [Play stable hover verification](videos/vanguard_takeoff_hover_demo.mp4)
    *   `videos/AirSimNH (64-bit Development PCD3D_SM5) OA.mp4` (19.5 MB) — [Play obstacle avoidance simulation](videos/AirSimNH%20(64-bit%20Development%20PCD3D_SM5)%20OA.mp4)
*   *Description*: Advanced EKF3 state estimate audits, emergency precision landing recovery loops, and simulation-based voxel grid obstacle avoidance runs.
