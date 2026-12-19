# Seraph Zenith Mark 2: Key ArduPilot Parameters

Snapshot from Section 2.5 of the Final Project Report (Team Orbital Bytes, Team ID 10732).

`FORMAT_VERSION,120` is the parameter file format version, not the ArduCopter firmware string. Read the firmware version from the `AUTOPILOT_VERSION` MAVLink message or Mission Planner's status bar.

Usage counters: `STAT_BOOTCNT,468` · `STAT_FLTTIME,35545` s · `STAT_RUNTIME,719646` s

| Group | Parameter | Value | Note |
|---|---|---|---|
| Frame | FRAME_CLASS | 1 | Quad |
| Frame | FRAME_TYPE | 1 | X |
| EKF3 | AHRS_EKF_TYPE | 3 | |
| EKF3 | EK3_ENABLE | 1 | |
| EKF3 | EK3_SRC1_POSXY | 0 | none |
| EKF3 | EK3_SRC1_VELXY | 5 | optical flow |
| EKF3 | EK3_SRC1_POSZ | 2 | rangefinder |
| EKF3 | EK3_SRC1_YAW | 1 | compass |
| EKF3 | EK3_FLOW_USE | 1 | |
| EKF3 | EK3_FLOW_M_NSE | 0.25 | |
| EKF3 | EK3_MAX_FLOW | 2.5 | |
| EKF3 | EK3_RNG_USE_HGT | -1 | |
| EKF3 | EK3_RNG_M_NSE | 0.5 | |
| Optical flow | FLOW_TYPE | 5 | |
| Optical flow | FLOW_FXSCALER | -326 | |
| Optical flow | FLOW_FYSCALER | -245 | |
| Rangefinder | RNGFND1_TYPE | 10 | |
| Rangefinder | RNGFND1_MAX_CM | 600 | |
| Rangefinder | RNGFND1_MIN_CM | 1 | |
| Rangefinder | RNGFND1_ORIENT | 25 | |
| Precision landing | PLND_ENABLED | 1 | |
| Precision landing | PLND_TYPE | 1 | |
| Precision landing | PLND_EST_TYPE | 1 | |
| Precision landing | PLND_ALT_MIN | 0.75 | |
| Precision landing | PLND_ALT_MAX | 8 | |
| Precision landing | PLND_XY_DIST_MAX | 2.5 | |
| Precision landing | PLND_STRICT | 1 | |
| Precision landing | PLND_TIMEOUT | 4 | |
| Attitude/rate | ATC_RAT_RLL_P | 0.135 | same for PIT |
| Attitude/rate | ATC_RAT_RLL_I | 0.135 | same for PIT |
| Attitude/rate | ATC_RAT_RLL_D | 0.0036 | same for PIT |
| Attitude/rate | ATC_RAT_YAW_P | 0.18 | |
| Attitude/rate | ATC_RAT_YAW_I | 0.018 | |
| Attitude/rate | ATC_ANG_RLL_P | 4.5 | |
| Attitude/rate | ATC_ANG_PIT_P | 4.5 | |
| Attitude/rate | ATC_ANG_YAW_P | 4.5 | |
| Position/velocity | PSC_POSXY_P | 1 | |
| Position/velocity | PSC_POSZ_P | 1 | |
| Position/velocity | PSC_VELXY_P | 2 | |
| Position/velocity | PSC_VELXY_I | 1 | |
| Position/velocity | PSC_VELZ_P | 5 | |
| Motor/throttle | MOT_THST_HOVER | 0.4530683 | |
| Motor/throttle | MOT_SPIN_ARM | 0.15 | |
| Motor/throttle | MOT_SPIN_MIN | 0.18 | |
| Motor/throttle | MOT_SPIN_MAX | 0.95 | |
| Motor/throttle | MOT_PWM_TYPE | 6 | DShot |
| Speed/accel | WPNAV_SPEED | 1000 | |
| Speed/accel | WPNAV_SPEED_UP | 150 | |
| Speed/accel | WPNAV_SPEED_DN | 150 | |
| Speed/accel | WPNAV_ACCEL | 250 | |
| Speed/accel | LAND_SPEED | 35 | |
| Speed/accel | PILOT_SPEED_UP | 250 | |
| Battery | BATT_CAPACITY | 5600 | mAh |
| Battery | BATT_LOW_VOLT | 12.8 | |
| Battery | BATT_CRT_VOLT | 12 | |
| Battery | MOT_BAT_VOLT_MIN | 11.2 | |
| Battery | MOT_BAT_VOLT_MAX | 16.8 | |
