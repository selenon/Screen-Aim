
# Screen Aim

A computer vision-based targeting system that uses screen capture and YOLO object detection to identify targets in real-time.

This is the LITE version of the project, featuring an updated triggerbot and YOLOv12 support.

## Overview

This system captures your screen and processes the frames through YOLO object detection models to identify enemy targets. It then calculates precise coordinates and can simulate mouse inputs for targeting.

**Approach:** Screen capture + object detection only. No memory reading, no code injection.

**Note:** Pre-configured for Fortnite. Other games will require sensitivity and detection tuning.

## Models Supported

- YOLOv8
- YOLOv10  
- YOLOv12

## Installation

Run the installation script:
```bash
install_requirements.bat
```

## Usage

Launch the system:
```bash
start.bat
```

## Premium Version

The premium version (Lunar V2) includes:

- 25+ customizable settings
- Built-in configuration UI
- Improved detection accuracy
- TensorRT support
- Xbox controller integration
- Logitech GHUB mouse input
- Makcu support (UDP)
- AMD and NVIDIA GPU compatibility

## How It Works

1. **Screen Capture**: Continuously captures game footage
2. **Object Detection**: YOLO models process frames to identify targets
3. **Coordinate Calculation**: Determines precise target positions
4. **Input Simulation**: Can optionally simulate mouse movements
