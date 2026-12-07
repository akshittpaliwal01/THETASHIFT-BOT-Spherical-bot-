# ROSHAN THETABOT 🤖

## ESP32-Based Bluetooth-Controlled Robot

Roshan Thetabot is a two-wheel-drive robotics project built using ESP32, an L298N motor driver, two DC geared motors and an independently controlled servo mechanism.

The robot uses Bluetooth Classic connectivity for wireless movement and pendulum control.

### Features
- Bluetooth wireless control
- Forward and backward movement
- Left and right turning
- Independent servo-controlled pendulum
- Adjustable motor speed
- Motor safety timeout
- ESP32-based embedded control

### Hardware Components
- ESP32 DevKit V1
- L298N Motor Driver
- 2 DC Geared Motors
- Servo Motor
- LM2596 Buck Converter
- Battery Pack
- Power Switches
- Robot Chassis

### Software
- Arduino IDE
- ESP32 Arduino Core
- ESP32Servo Library
- Bluetooth Classic Serial

### Bluetooth Name
`roshan thetabot`

### Bluetooth Commands
| Command | Function |
|---|---|
| F | Forward |
| B | Backward |
| L | Left |
| R | Right |
| S | Stop |
| Q | Pendulum Left |
| E | Pendulum Right |
| C | Pendulum Center |
| 1–4 | Motor Speed |

### Pin Configuration
| ESP32 | L298N |
|---|---|
| GPIO26 | IN1 |
| GPIO27 | IN2 |
| GPIO14 | IN3 |
| GPIO13 | IN4 |
| GPIO25 | ENA |
| GPIO33 | ENB |
| GND | GND |

Servo signal: GPIO32.

### How to Run
1. Install the ESP32 board package in Arduino IDE.
2. Install the ESP32Servo library.
3. Connect the hardware according to the wiring diagram.
4. Upload `roshan_thetabot.ino`.
5. Pair your phone with `roshan thetabot`.
6. Connect through a Bluetooth Classic serial controller app.
7. Send the corresponding movement commands.

### Safety
Test the robot with wheels lifted before driving. Verify motor polarity, battery voltage and regulated 5V supply before operation.

### Project
Developed as part of a student robotics and technology project.

**Author:** Akshit Paliwal
