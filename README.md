# MiniArm

English | [中文](README_cn.md)

## Product Overview

### About MiniArm

For makers and hobbyists who want to dive into robotics without wrestling with complex software stacks, MiniArm offers the most direct path: pick up the hardware, write some Arduino code, and watch a real robotic arm respond to your commands. No ROS, no Linux, no steep learning curve — just you, your creativity, and a capable 5-axis arm.

The Hiwonder MiniArm is a compact, open-source robotic arm built around the Arduino UNO platform. Powered by a 7.4V lithium battery for untethered mobility, it ships with a 6-channel knob expansion board and a wireless Bluetooth module, so you can start controlling it via physical knobs or a smartphone app the moment it arrives. Reserved IO and IIC expansion interfaces, combined with a sensor expansion pack, unlock a growing ecosystem of interactive projects — from ultrasonic-controlled grippers to computer vision with an ESP32-Cam.

MiniArm is designed for one purpose: to give you a real, programmable robotic arm that grows as fast as your imagination.

### The Core: Simple Hardware, Unlimited Projects

MiniArm's hardware design prioritizes accessibility without sacrificing expandability.

**Arduino UNO at the Heart**: The entire control system runs on the ubiquitous Arduino UNO, meaning the full Arduino ecosystem — libraries, community support, IDE — is immediately at your disposal. No proprietary SDK required.

**Three Control Modes Out of the Box**: The factory firmware supports three seamlessly switchable modes:
- **Knob Mode**: Directly map the six analog knobs to the six servo joints for intuitive, tactile control.
- **App Mode**: Connect via Bluetooth and control the arm in real time from the Hiwonder mobile app, with servo angle sliders for each joint.
- **Action Group Mode**: Record and replay stored motion sequences from onboard EEPROM storage (up to 80 actions), enabling repeatable automated workflows.

**7.4V Lithium Battery Power**: Onboard battery power eliminates desk-tethering. The arm can operate freely without a wall outlet, making it ideal for demos, classroom environments, and portable projects.

**Sensor Expansion via IO & IIC**: Dedicated expansion pins give you immediate access to GPIO and I²C peripherals. Plug in the matching sensor expansion pack to unlock touch control, ultrasonic ranging, IMU gesture control, and more — all without custom wiring.

### The Software Stack: Arduino-Native, Fully Open Source

Every sketch in the MiniArm repository is written in standard Arduino C++ and is fully open source, making the code easy to read, modify, and extend.

**Interactive Application Examples**: The project ships with a rich set of ready-to-run sensor application sketches:

- **Touch Sensor Control** (`MiniArm_touch`): A touch sensor triggers the arm to grasp an object; a second touch places it on the left side — a complete pick-and-place cycle in under 30 lines of task code.
- **Ultrasonic Distance Ranging** (`MiniArm_Ultrasound`): The gripper opening angle is continuously mapped to the distance measured by an ultrasonic sensor — farther away means wider open, closer means tighter grip.
- **Ultrasonic Grab** (`MiniArm_Ultrasound_Grab`): Combines distance sensing with a full pick-and-place action group — the arm detects an object in range, grasps it, and places it aside.
- **IMU Gesture Control** (`MiniArm_IMU`): An MPU6050 6-axis gyroscope/accelerometer module is read over I²C; the arm's pose mirrors the tilt angles of the sensor in real time.
- **Color Tracking** (`MiniArm_color_trace` + `ESP32Cam_color_trace`): An ESP32-Cam module runs a color recognition algorithm and communicates the target position to the UNO over I²C; the arm continuously tracks and follows the detected color.
- **Color Sorting** (`MiniArm_color_clamp` + `ESP32Cam_color_clamp`): Detects blue and green objects via ESP32-Cam and sorts them to opposite sides — a complete computer vision sorting pipeline on an $8 microcontroller combo.
- **Face Detection Greeting** (`MiniArm_face_hello` + `ESP32Cam_face_detect_bin`): When the ESP32-Cam detects a human face over I²C, the arm's gripper opens and closes in a waving greeting gesture.

**Action Group System**: Actions are stored as compact records in EEPROM (6 bytes per action, up to 80 steps), making it easy to record custom motion sequences through the app and replay them autonomously.

**RGB LED + Buzzer Feedback**: Every example uses a WS2812 RGB LED and a buzzer to provide clear visual and audio status feedback, making it easy to understand the arm's current state at a glance.

### Extensibility & Learning: Your Robotics Sandbox

MiniArm is designed as a starting point, not an endpoint.

**Simple Action Control** (`mini_action` / `mini_actions_group`): These minimal sketches demonstrate how to define single actions and full action group sequences in code, providing the foundational building blocks for any custom application.

**Read Action Data** (`read_mini` / `read_mini_actions`): Companion sketches that read back EEPROM-stored action data over serial, helping you inspect and debug recorded motion sequences.

**ESP32-Cam Vision Pipeline**: The included ESP32-Cam sketches (`ESP32Cam_color_clamp`, `ESP32Cam_color_trace`, `ESP32Cam_face_detect_bin`) implement full on-device computer vision using LAB color space segmentation and a dedicated face detection firmware binary. The UNO and ESP32-Cam communicate cleanly over I²C, keeping the vision and motion layers clearly separated.

**Structured Learning Path**: Each example is self-contained and progressively introduces new hardware and software concepts — from basic servo control to sensor integration to computer vision — making MiniArm an excellent platform for systematic robotics education.

## Repository Structure

```
MiniArm/
├── MiniArm_factory/            # Factory default firmware: Knob / App / Action Group three-mode control
├── MiniArm_touch/              # Touch sensor control: touch to grasp, touch again to place
├── MiniArm_Ultrasound/         # Ultrasonic ranging: gripper opening mapped to distance
├── MiniArm_Ultrasound_Grab/    # Ultrasonic grab: detect object, grasp, and place aside
├── MiniArm_IMU/                # IMU gesture control: arm pose mirrors MPU6050 tilt angles
├── MiniArm_color_trace/        # Color tracking (UNO side): follows ESP32-Cam color detection
├── MiniArm_color_clamp/        # Color sorting (UNO side): sort blue/green objects to opposite sides
├── MiniArm_face_hello/         # Face greeting (UNO side): wave gripper when face detected
├── ESP32Cam_color_trace/       # Color tracking (ESP32-Cam side): LAB color space detection
├── ESP32Cam_color_clamp/       # Color sorting (ESP32-Cam side): multi-color classification
├── ESP32Cam_face_detect_bin/   # Face detection firmware binary for ESP32-Cam
├── mini_action/                # Basic single-action control example
├── mini_actions_group/         # Action group sequence example
├── read_mini/                  # Read back single action data from EEPROM via serial
└── read_mini_actions/          # Read back action group data from EEPROM via serial
```

## Official Resources

### Official Hiwonder

- **Official Website**: [https://www.hiwonder.com/](https://www.hiwonder.com/)
- **Product Page**: [https://www.hiwonder.com/products/miniarm](https://www.hiwonder.com/products/miniarm)
- **Official Documentation**: [https://docs.hiwonder.com/projects/MiniArm/en/latest/](https://docs.hiwonder.com/projects/MiniArm/en/latest/)
- **Technical Support**: support@hiwonder.com

## Getting Started

### Installation

Refer to the [official documentation](https://docs.hiwonder.com/projects/MiniArm/en/latest/) for detailed installation instructions specific to your hardware platform.

## Community & Support

- **GitHub Issues**: Report bugs and request features
- **Email Support**: support@hiwonder.com
- **Documentation**: Comprehensive guides and tutorials

## License

This project is open-source and available for educational and research purposes.

---

**Hiwonder** - Empowering Innovation in Robotics Education
