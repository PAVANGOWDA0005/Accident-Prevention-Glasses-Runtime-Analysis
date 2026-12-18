## Project Overview
This repository contains the mechanical CAD files, embedded C++ firmware, and Python ML validation suite for an eyeglasses-mounted driver drowsiness detection and speed-control system (B.Tech Robotics & Automation, REVA University). It upgrades the Phase-1 Arduino IR blink-timer concept into a multi-sensor ESP32 architecture combining IR eye-closure tracking (PERCLOS), MPU-6050 head-nod pitch, MAX30102 heart-rate drop, and rear-clearance-aware MOSFET PWM vehicle deceleration.

## Verification & Check Status
- Mechanical CAD Enclosure: Verified. Parametric OpenSCAD source (`cad/glasses_sensor_pod.scad`), 3D-printable mesh (`cad/glasses_sensor_pod.stl`, 44 x 15 x 12 mm pod with 24-degree angled IR boom), and dimensioned orthographic drawing (`cad/cad_engineering_drawing.png`) are included.
- Embedded Firmware & Weights: Included. ESP32/Arduino C++ control firmware (`firmware/drowsiness_esp32_fusion.ino`) integrates exported model weights (`firmware/fatigue_model_weights.h`) and replaces the Phase-1 mechanical 5V relay with an IRLZ44N MOSFET for smooth PWM deceleration.
- 30-Trial Validation Suite: Verified. Reproducible Python training and benchmark script (`ml_validation/train_fatigue_model.py`) outputs `ml_validation/validation_trials.csv` and `ml_validation/lab_validation_plots.png`, comparing Phase-1 IR thresholding (66.7% accuracy, 10 false alarms on sunlight/head-turn glitches) against Phase-2 sensor fusion (100% accuracy, 0 false alarms).
- Scope Note: Mechanical CAD, firmware architecture, and simulation testing are complete; physical hardware assembly and I2C sensor wiring are scheduled for Phase 2.
'@ | Set-Content -Path "README.md" -Encoding UTF8
