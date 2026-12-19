# Final Project Report

**Team:** Orbital Bytes  
**Team ID:** 10732  
**Recognition:** Finalist, ISRO IRoC-U 2026

<p align="center">
  <img src="images/drone_assembled_1.jpg" alt="Seraph Zenith Mark 2, fully assembled, view 1" width="49%">
  <img src="images/drone_assembled_2.jpg" alt="Seraph Zenith Mark 2, fully assembled, view 2" width="49%">
  <br>
  <em>Seraph Zenith Mark 2, fully assembled (unlabelled views).</em>
</p>

This repository is the full text and figure set of the team's Final Project Report. The original PDF is included at [`docs/Final_Project_Report.pdf`](docs/Final_Project_Report.pdf).

## Contents

1. [Executive Summary](#1-executive-summary)
2. [System 1: Seraph Zenith Mark 2 (Drone Platform)](#2-system-1-seraph-zenith-mark-2-drone-platform)
   - [2.1 Hardware](#21-hardware)
   - [2.2 Software Stack](#22-software-stack)
   - [2.3 Precision Landing System](#23-precision-landing-system)
   - [2.4 Calibration](#24-calibration)
   - [2.5 Current Configuration](#25-current-configuration)
   - [2.6 Operational Flow](#26-operational-flow)
3. [System 2: ASCENT, Battery Swap Base Station](#3-ascent--battery-swap-base-station)
   - [3.1 Hardware](#31-hardware)
   - [3.2 Operation](#32-operation)
   - [3.3 Current Configuration](#33-current-configuration)
4. [System Integration](#4-system-integration)
5. [Development Summary](#5-development-summary)
6. [Figure Index](#figure-index)
7. [Repository Layout](#repository-layout)

---

## 1. Executive Summary

The project was a finalist entry at the ISRO IRoC-U 2026 competition. It consists of two interconnected systems:

1. **Seraph Zenith Mark 2**: an autonomous drone platform for navigation, object detection, and precision landing.
2. **ASCENT**: an automated battery swap base station. It extends mission duration through autonomous docking and battery exchange.

---

## 2. System 1: Seraph Zenith Mark 2 (Drone Platform)

![Fig. 1: Schematic of Seraph Zenith Mark 2](images/fig1_seraph_zenith_mk2_schematic.png)

*Fig. 1: Schematic of Seraph Zenith Mark 2.*

The schematic shows the power and signal topology:

- The 4S2P Li-ion battery pack feeds two lines. Line 1 goes to the PD power expansion board, which powers the Raspberry Pi 5. Line 2 goes to the Flywoo Goku H743 Pro FC + ESC stack.
- The FC + ESC stack drives Motors 1 to 4 over DShot/PWM and connects to the onboard IMU. It connects to the MTF-02P optical flow sensor over UART and to the RM3100 magnetometer over I2C/SPI.
- The FC talks to the Raspberry Pi 5 over USB/UART telemetry.
- The Raspberry Pi 5 connects over CSI to the IMX296 down-facing global shutter camera and to the front-facing IMX708 Arducam 12MP Camera Module 3.

### 2.1 Hardware

| Category | Component | Spec |
|---|---|---|
| **Frame** | Frame | Mark4 10" v2 Long Range FPV Frame Kit: 10" prop clearance, long-range configuration |
| | Landing legs | Custom PA-CF (carbon-fiber reinforced nylon) |
| **Propulsion** | Motors | DJI 2212, 920KV brushless DC (×4) |
| | ESC | Integrated: Flywoo Goku H743 Pro (AIO FC+ESC) |
| | Propellers | 9443 carbon-fiber, CW/CCW pair, w/ nut, DJI-compatible |
| **Flight Control** | FC/ESC | Flywoo Goku H743 Pro |
| | Firmware | ArduPilot |
| | Magnetometer | PNI RM3100, military-grade compass module |
| | Optical flow | MTF-02P |
| **Compute** | Companion computer | Raspberry Pi 5, 8GB RAM + active cooler |
| | Storage | SanDisk 128GB USB-C OTG pendrive |
| **Vision** | Downward camera | Arducam B0445, IMX296 (Global Shutter) |
| | Forward camera | ArduCam 12MP wide-angle module |
| **Power** | Battery | Pro-Range INR P28A, 14.8V 5600mAh, 13C, 4S2P, XT-60 |
| | Power distribution | PD power expansion board |

### 2.2 Software Stack

1. **`autopilot.py`**: the core flight control program (~3000+ lines). It operates the drone in ArduPilot GUIDED mode via a Python REPL interface.
2. **Object detection**: ORB-based feature detection, offloaded over TCP to a ground station PC (RTX 5060) for real-time inference.
3. **Feature matching**: LightGlue for match verification, and LoFTR (`loftr_core.py`) for dense feature matching.
4. **Ground control dashboard**: `ascend_dashboard.py`, a PyQt5 multi-panel interface for live telemetry, camera feeds, and mission control.
5. **Camera management**: `SharedCam`, a persistent boot-time singleton that arbitrates camera access across the detection and landing pipelines.

### 2.3 Precision Landing System

1. Landing is executed through ArduPilot's native precision landing mode (PLND), using `LANDING_TARGET` MAVLink messages sent from the companion computer to the flight controller.
2. The fiducial marker used is **AprilTag (tag25h9, 100mm)**.
3. Marker pose is computed via `solvePnP`, using calibrated camera intrinsics.
4. The flight controller consumes the target position and drives the final descent autonomously.

### 2.4 Calibration

1. Camera intrinsics are calibrated using **Kalibr**, run inside a ROS Noetic Docker container.
2. Validated intrinsic value: **fx ≈ 1747.5 (IMX296)**, used directly in the `solvePnP` pipeline.
3. Camera-IMU extrinsic calibration is performed for the downward IMX296 + H743 IMU pair, also via Kalibr.
4. State estimation is split by source:
   - ArduPilot's EKF3 fuses optical flow for horizontal position/velocity.
   - IMU data is fused separately through an error-state Kalman filter (MSCKF-style visual-inertial odometry) running in the ROS2 Docker container, using the Kalibr-derived cam-IMU extrinsics.

### 2.5 Current Configuration

![Fig. 2: Seraph Zenith Mark 2, Hardware Component Annotation](images/fig2_seraph_zenith_mk2_hardware_annotation.png)

*Fig. 2: Seraph Zenith Mark 2, hardware component annotation. Top view labels: Motors, PD Power Expansion, Raspberry Pi 5, Telemetry, FC + ESC, Front Facing Camera, Battery. Bottom view labels: Global Shutter camera, Optical flow sensor.*

The full parameter list is also available in [`config/key_flight_params.md`](config/key_flight_params.md).

#### 2.5.1 Firmware / Parameter version

- `FORMAT_VERSION,120`: the parameter file format version. It is **not** the ArduCopter firmware string itself. Pull that from the `AUTOPILOT_VERSION` MAVLink message or Mission Planner's status bar.
- `STAT_BOOTCNT,468` / `STAT_FLTTIME,35545` (s) / `STAT_RUNTIME,719646` (s)

#### 2.5.2 Key flight parameters

**Frame**
- `FRAME_CLASS,1` (Quad) · `FRAME_TYPE,1` (X)

**EKF3 / Navigation source**
- `AHRS_EKF_TYPE,3` · `EK3_ENABLE,1` · `EK3_SRC1_POSXY,0` (none) · `EK3_SRC1_VELXY,5` (optical flow) · `EK3_SRC1_POSZ,2` (rangefinder) · `EK3_SRC1_YAW,1` (compass)
- `EK3_FLOW_USE,1` · `EK3_FLOW_M_NSE,0.25` · `EK3_MAX_FLOW,2.5`
- `EK3_RNG_USE_HGT,-1` · `EK3_RNG_M_NSE,0.5`

**Optical Flow**
- `FLOW_TYPE,5` · `FLOW_FXSCALER,-326` · `FLOW_FYSCALER,-245`

**Rangefinder**
- `RNGFND1_TYPE,10` · `RNGFND1_MAX_CM,600` · `RNGFND1_MIN_CM,1` · `RNGFND1_ORIENT,25`

**Precision Landing**
- `PLND_ENABLED,1` · `PLND_TYPE,1` · `PLND_EST_TYPE,1` · `PLND_ALT_MIN,0.75` · `PLND_ALT_MAX,8` · `PLND_XY_DIST_MAX,2.5` · `PLND_STRICT,1` · `PLND_TIMEOUT,4`

**Attitude/Rate PIDs**
- Roll/Pitch: `ATC_RAT_RLL_P,0.135` / `_I,0.135` / `_D,0.0036` (same for PIT)
- Yaw: `ATC_RAT_YAW_P,0.18` / `_I,0.018`
- `ATC_ANG_RLL_P,4.5` / `ATC_ANG_PIT_P,4.5` / `ATC_ANG_YAW_P,4.5`

**Position/Velocity Controller**
- `PSC_POSXY_P,1` · `PSC_POSZ_P,1` · `PSC_VELXY_P,2` · `PSC_VELXY_I,1` · `PSC_VELZ_P,5`

**Motor/Throttle**
- `MOT_THST_HOVER,0.4530683` · `MOT_SPIN_ARM,0.15` · `MOT_SPIN_MIN,0.18` · `MOT_SPIN_MAX,0.95` · `MOT_PWM_TYPE,6` (DShot)

**Speed/Accel limits**
- `WPNAV_SPEED,1000` · `WPNAV_SPEED_UP,150` · `WPNAV_SPEED_DN,150` · `WPNAV_ACCEL,250` · `LAND_SPEED,35` · `PILOT_SPEED_UP,250`

**Battery**
- `BATT_CAPACITY,5600` mAh · `BATT_LOW_VOLT,12.8` · `BATT_CRT_VOLT,12` · `MOT_BAT_VOLT_MIN,11.2` · `MOT_BAT_VOLT_MAX,16.8`

### 2.6 Operational Flow

<p align="center">
  <img src="images/fig3_operational_flow.png" alt="Fig. 3: Operational flow of Seraph Zenith" width="300">
  <br>
  <em>Fig. 3: Operational flow of Seraph Zenith.</em>
</p>

| Stage | Detail |
|---|---|
| System boot | Pi 5, ArduPilot, camera init |
| Pre-flight checks | Arm and set GUIDED mode |
| Takeoff | Climb in GUIDED mode |
| Mission navigation | Waypoint path execution |
| Vision pipeline | ORB + LightGlue + LoFTR |
| Target acquisition | AprilTag tag25h9 detected |
| Precision landing | PLND via `LANDING_TARGET` |
| Dock at ASCENT | Battery swap sequence |
| Relaunch or complete | Continue mission or land. A relaunch loops back to Takeoff |

---

## 3. ASCENT: Battery Swap Base Station

![Fig. 4: Schematic of ASCENT Base Station](images/fig4_ascent_schematic.png)

*Fig. 4: Schematic of the ASCENT base station.*

The schematic splits the station into three independently powered zones:

- **Zone 1, Core Actuation System:** a 12V SMPS (230V AC to 12V DC) feeds Rail A (5V logic, via a 5V regulator) and Rail B (motor power). The Arduino MEGA drives the CNC Shield V3 (NEMA17 X-axis and Y-axis steppers), the BTS7960 motor driver (linear actuator, the fast battery-swap arm), and the servo latch (dock lock mechanism, PWM).
- **Zone 2, Battery Charging System:** a SkyRC D100 Neo charger charges the swapped-out battery pack. It is monitored and controlled by the base station PC over USB.
- **Zone 3, Drone Communication Bridge:** a D-Link DIR-825 modem/router provides the wireless link to the drone.
- The base station PC (system monitor and controller) talks to the Arduino MEGA over serial/USB.

### 3.1 Hardware

| Category | Component | Spec |
|---|---|---|
| **Structure** | Frame extrusion | 20×40 V-Slot Aluminium Extrusion, SKU 2040 V-BLACK-750, Black, 750mm |
| | Linear rods | 8mm smooth rods, 600mm, for guided linear motion |
| | Linear bearings | LM8UU, 8mm bore |
| | Base plate | Acrylic sheet, 2mm |
| **Actuation: Rotary** | Stepper motors | JK42HS48-1684-01 NEMA17, 4.4 kg-cm holding torque, round shaft |
| | Motor mounts | NEMA17 steel mounting bracket (mild steel) |
| | Shaft coupling | Flexible coupling, 8×8mm |
| **Actuation: Linear** | Linear actuators | 300mm stroke, 50mm/s, 180N thrust, 12V |
| | End-effector | Servo motor with custom-made hook |
| | Battery aligners | Custom PLA+ and PETG (3D printed) |
| **Motor Control** | Main controller | Arduino MEGA |
| | Stepper interface | CNC Shield V3 (A4988/DRV8825 driver expansion) |
| | Stepper drivers | A4988 |
| | Actuator driver | Dual BTS7960, 43A H-Bridge |
| **Power** | Charger | SkyRC D100neo |
| | AC/DC | SMPS TENET 12V 200W 16A |
| **Comms/Compute** | Base station modem | DIR 825 |
| | Laptop | HP OMEN Gaming Laptop 16 |
| **Sensor** | Ultrasonic | HC-SR04 Ultrasonic Range Finder Sensor Module |

### 3.2 Operation

1. The station executes a fully autonomous battery swap sequence: **drone docking detection → latch engagement → battery extraction → fresh battery insertion → latch release → drone release**.
2. A faster linear actuator is being integrated to reduce total swap cycle time.

### 3.3 Current Configuration

![Fig. 5: ASCENT Hardware Component Annotation](images/fig5_ascent_hardware_annotation.png)

*Fig. 5: ASCENT hardware component annotation. Labels: Battery Case, Battery Charger, Linear Actuator, Servo, Ultrasonic sensor, SMPS, Electronics Box, Stepper motor, Aligners.*

#### Key Specs

| Parameter | Value |
|---|---|
| Actuator stroke | 200mm (old) / 300mm (new) |
| Actuator speed | 7mm/s (old) / 50mm/s (new) |
| Actuator time | 28s per move |
| Drone detection | ≤40cm (5 consecutive reads) |
| Detection wait | 10 seconds after confirmed |
| Servo locked pos | 100° (configurable) |
| Servo release pos | 150° (configurable) |
| Z axis direction | auto-detects each cycle |
| Limit switches | 6 (all debounced) |
| Min swap interval | 2 minutes |

#### Swap Cycle Time (Approximation)

| Step | Action | Time |
|---|---|---|
| 1-2 | X+Y forward to home | 5-10s |
| 3-4 | Drone scan + 10s wait | ~10-15s |
| 5-6 | X+Y reverse | ~10s |
| 7 | Z move | 5-10s |
| 8-9 | ACT1 extend + retract | ~45s |
| 10-12 | ACT1.5 + Z reposition | 5-10s |
| 13-14 | ACT2 extend + retract | ~45s |
| 15-16 | Y+X return home | ~10s |
| 17-18 | ACT4 extend + retract | ~60s |
| | **Total full swap cycle** | **~5 minutes** |

---

## 4. System Integration

<p align="center">
  <img src="images/fig6_system_integration.png" alt="Fig. 6: Seraph Zenith Mark-2 and ASCENT integration" width="280">
  <br>
  <em>Fig. 6: Seraph Zenith Mark-2 and ASCENT integration.</em>
</p>

| Step | Side | Action |
|---|---|---|
| 1 | Drone | RTB triggered |
| 2 | Drone | GUIDED approach: Vision/AprilTag PLND, approach range `[FILL]` |
| 3 | Handshake | Drone ↔ ASCENT, link type `[FILL: e.g. MAVLink/serial/RF]` |
| 4 | Drone | Fine alignment over pad: AprilTag lock, tolerance `[FILL: mm/deg]` |
| 5 | Drone | Touchdown + motor disarm |
| 6 | ASCENT | Dock confirm: `[FILL: sensor/ack signal used]` |
| 7 | ASCENT | Swap sequence executes: latch release, actuator, NEMA17 index |
| 8 | ASCENT | Swap complete signal: `[FILL: ack method to drone]` |
| 9 | Drone | Pre-arm checks: battery volt, IMU, vision lock |
| 10 | Drone | Arm + resume mission |

> **Note:** the `[FILL: ...]` fields are placeholders that appear unfilled in the original report's Fig. 6 (approach range, handshake link type, alignment tolerance, dock-confirm signal, swap-complete acknowledgement). They are kept as-is here and should be completed before this report is treated as final.

---

## 5. Development Summary

1. Sensor fusion foundation established using Complementary Filter + Optical Flow + Rangefinder (CF-OFR).
2. Core drone control built as a `pymavlink`-based REPL (`drone_repl.py` / `cli.py`) with a MAVLink mission JSON runner.
3. Vision pipeline built: ORB feature locking with Picamera2 + IMX296.
4. Precision landing implemented using AprilTag detection and ArduPilot-native PLND via `LANDING_TARGET`.
5. Ground control dashboard (PyQt5) and 2D SLAM visualization developed.
6. Camera-IMU calibration performed via Kalibr; intrinsics validated.
7. Storage upgraded to 128GB SanDisk for extended onboard data logging.
8. ASCENT base station designed and built; autonomous swap sequence achieved.
9. Faster actuator integration for ASCENT.

---

## Figure Index

| Figure | Description | File |
|---|---|---|
| Fig. 1 | Schematic of Seraph Zenith Mark 2 | [`images/fig1_seraph_zenith_mk2_schematic.png`](images/fig1_seraph_zenith_mk2_schematic.png) |
| Fig. 2 | Seraph Zenith Mark 2: hardware component annotation | [`images/fig2_seraph_zenith_mk2_hardware_annotation.png`](images/fig2_seraph_zenith_mk2_hardware_annotation.png) |
| Fig. 3 | Operational flow of Seraph Zenith | [`images/fig3_operational_flow.png`](images/fig3_operational_flow.png) |
| Fig. 4 | Schematic of ASCENT base station | [`images/fig4_ascent_schematic.png`](images/fig4_ascent_schematic.png) |
| Fig. 5 | ASCENT hardware component annotation | [`images/fig5_ascent_hardware_annotation.png`](images/fig5_ascent_hardware_annotation.png) |
| Fig. 6 | Seraph Zenith Mark-2 and ASCENT integration | [`images/fig6_system_integration.png`](images/fig6_system_integration.png) |

## Repository Layout

```
Final_Project_Report/
├── README.md                      # Full report text, tables and figures (this file)
├── images/                        # All six report figures, extracted from the PDF
├── config/
│   └── key_flight_params.md       # ArduPilot parameter snapshot (Section 2.5)
└── docs/
    └── Final_Project_Report.pdf   # Original report
```
