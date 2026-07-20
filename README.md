# Obstacle-Avoider-robot
# ESP32 Obstacle Avoidance Robot

An autonomous obstacle avoidance robot powered by the ESP32 microcontroller. The robot continuously monitors its surroundings using an HC-SR04 ultrasonic sensor mounted on a servo motor and reacts in real time by navigating around obstacles without any manual control.

---

## Overview

This project demonstrates a simple autonomous navigation system where an ultrasonic sensor scans the environment while mounted on a rotating servo. Based on the measured distance, the robot decides whether to move forward, stop, or reverse to avoid collisions.

---

## Hardware Requirements

| Component | Details |
|-----------|---------|
| Microcontroller | ESP32 Development Board |
| Ultrasonic Sensor | HC-SR04 (Trig: GPIO 4, Echo: GPIO 18) |
| Servo Motor | Standard 5V Servo (Signal: GPIO 19) |
| Motor Driver | TB6612FNG or compatible Dual H-Bridge |
| DC Motors | 2 × TT Gear Motors |
| Chassis | 2-Wheel Robot Chassis |
| Power Supply | 3 × Lithium-Ion Batteries with Holder |
| Voltage Regulation | Buck Converter |
| Power Control | Power Switch |
| Prototyping | Breadboard & Jumper Wires |

---

## Motor Driver Connections

| Motor Driver Pin | ESP32 GPIO |
|------------------|------------|
| AIN1 | 14 |
| AIN2 | 27 |
| PWMA | 26 |
| BIN1 | 33 |
| BIN2 | 25 |
| PWMB | 32 |
| STBY | 13 |

---

## Software Requirements

Install the following library before uploading the project.

- ESP32Servo

The library can be installed directly from the Arduino IDE Library Manager or through PlatformIO.

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/yourusername/ESP32-Obstacle-Avoidance-Robot.git
cd ESP32-Obstacle-Avoidance-Robot
```

### Upload the Program

1. Open the project in Arduino IDE or PlatformIO.
2. Select your ESP32 board.
3. Choose the appropriate COM port.
4. Install the **ESP32Servo** library if it is not already available.
5. Upload the sketch.
6. Open the Serial Monitor at **115200 baud** (optional).

---

## Working Principle

The servo continuously rotates the ultrasonic sensor from left to right while measuring the distance to nearby objects.

Based on the detected distance, the robot performs the following actions:

| Distance | Robot Action |
|----------|--------------|
| Less than 15 cm | Move Backward |
| 15–25 cm | Stop |
| Greater than 25 cm | Move Forward |

The servo scans from **20° to 160°**, allowing the robot to monitor a wider field of view for smoother obstacle detection.

---

## Adjustable Parameters

You can modify these values inside the sketch to customize the robot's behavior.

```cpp
const int SERVO_CENTER = 90;
const int SWEEP_RANGE  = 70;
const int SERVO_STEP   = 1;
const int MOTOR_SPEED  = 120;

int LEFT_SPEED  = 160;
int RIGHT_SPEED = 200;
```

> **Tip:** If the robot does not travel in a straight line, adjust the `LEFT_SPEED` and `RIGHT_SPEED` values until both motors are balanced.

---

## Project Structure

```
ESP32-Obstacle-Avoidance-Robot/
│
├── ObstacleAvoidance.ino
└── README.md
```

---

## Troubleshooting

### Robot Does Not Move

- Confirm the **STBY** pin is connected correctly.
- Make sure `digitalWrite(STBY, HIGH);` is present inside `setup()`.
- Verify that the motor driver receives a proper external power supply.

### Servo Vibrates or Jitters

- Power the servo from a stable **5V** supply.
- Avoid powering the servo directly from the ESP32's 3.3V output.

### Unstable Distance Measurements

- Place a **10–100 µF capacitor** across the HC-SR04 power pins.
- Ensure no object is positioned extremely close to the sensor during startup.

---

## Future Improvements

- PID-based motor speed control
- Bluetooth or Wi-Fi remote control
- ESP-NOW communication
- Camera-assisted navigation
- LiDAR integration for advanced mapping

---

## License

This project is intended for educational and learning purposes.
