# 🤖 Human Following Robot using Arduino

> An autonomous Arduino-based robot that detects and follows a human target using distance sensing technology. The robot intelligently maintains a safe following distance while avoiding collisions, making it suitable for robotics learning, automation research, and surveillance demonstrations.

![Platform](https://img.shields.io/badge/Platform-Arduino-blue.svg)
![Language](https://img.shields.io/badge/Language-C++-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

---

# 📖 Overview

The **Human Following Robot using Arduino** is an autonomous robotic platform capable of detecting and following a moving person using ultrasonic distance sensing. The Arduino continuously processes sensor data to determine the target's position and controls the robot's motors accordingly.

The robot maintains an adjustable distance from the person while automatically stopping whenever the target is too close or out of range. It serves as an excellent beginner-to-intermediate robotics project demonstrating embedded systems, autonomous navigation, sensor integration, and motor control.

---

# 🎯 Objectives

- Develop a robot capable of autonomously following a person.
- Implement real-time obstacle and distance detection.
- Maintain a predefined safe following distance.
- Demonstrate autonomous movement using Arduino.
- Learn sensor fusion and motor driver integration.
- Create a scalable platform for future AI upgrades.

---

# ❗ Problem Statement

Manual transportation and assistance robots require autonomous tracking capabilities. Existing commercial solutions are expensive and often rely on cameras or LiDAR systems.

This project aims to build a **low-cost human-following robot** using readily available components such as Arduino and ultrasonic sensors while maintaining reliable real-time performance.

---

# 🚀 Features

- ✅ Human Following Capability
- ✅ Real-Time Distance Detection
- ✅ Automatic Forward Motion
- ✅ Automatic Stop Function
- ✅ Left and Right Direction Correction
- ✅ Safe Following Distance
- ✅ Low Cost Design
- ✅ Easy to Build
- ✅ Expandable Architecture
- ✅ Beginner Friendly

---

# 🛠 Components Required

| Component | Quantity |
|------------|----------|
| Arduino Uno/Nano | 1 |
| HC-SR04 Ultrasonic Sensors | 2–3 |
| L298N Motor Driver | 1 |
| DC Geared Motors | 2 |
| Robot Chassis | 1 |
| Wheels | 2 |
| Caster Wheel | 1 |
| 7.4V Li-ion Battery | 1 |
| Battery Holder | 1 |
| Power Switch | 1 |
| Jumper Wires | As Required |

---

# ⚙ Hardware Architecture

```
          Human
             │
      Ultrasonic Sensors
             │
      Arduino Uno/Nano
             │
      L298N Motor Driver
             │
      DC Gear Motors
             │
        Robot Movement
```

---

# 🔄 Working Principle

1. The ultrasonic sensors continuously measure the distance to the nearest object.
2. The Arduino compares the measured distance with predefined thresholds.
3. If the target is within the detection range:
   - The robot starts following.
4. If the person moves left:
   - Left sensor detects higher distance.
   - Robot turns left.
5. If the person moves right:
   - Right sensor detects higher distance.
   - Robot turns right.
6. If the target is directly ahead:
   - Robot moves forward.
7. If the person comes too close:
   - Robot stops.
8. If the target leaves the sensing range:
   - Robot waits until detection resumes.

---

# 📏 Following Logic

| Distance | Robot Action |
|-----------|--------------|
| < 20 cm | Stop |
| 20–40 cm | Follow Slowly |
| 40–100 cm | Move Forward |
| >100 cm | Stop and Search |

---

# 🧠 Algorithm

```
Start

↓

Initialize Arduino

↓

Read Left Sensor

↓

Read Center Sensor

↓

Read Right Sensor

↓

Target Detected?

├── No
│      ↓
│   Stop Robot
│
└── Yes
       ↓
Compare Sensor Values
       ↓
Left Highest?
       ↓
Turn Left

Center Highest?
       ↓
Move Forward

Right Highest?
       ↓
Turn Right

Repeat
```

---

# 🔌 Circuit Connections

## Ultrasonic Sensor (Center)

| Sensor | Arduino |
|----------|----------|
| VCC | 5V |
| GND | GND |
| TRIG | D2 |
| ECHO | D3 |

---

## Left Ultrasonic

| Sensor | Arduino |
|----------|----------|
| TRIG | D4 |
| ECHO | D5 |

---

## Right Ultrasonic

| Sensor | Arduino |
|----------|----------|
| TRIG | D6 |
| ECHO | D7 |

---

## L298N Motor Driver

| L298N | Arduino |
|---------|----------|
| IN1 | D8 |
| IN2 | D9 |
| IN3 | D10 |
| IN4 | D11 |
| ENA | PWM |
| ENB | PWM |

---

## Power

- Battery → L298N
- Arduino powered through VIN or USB
- Common Ground Required

---

# 💻 Software Requirements

- Arduino IDE
- Arduino AVR Boards
- NewPing Library (Optional)

---

# 📂 Project Structure

```
Human-Following-Robot-using-Arduino
│
├── Arduino_Code/
│      ├── Human_Following_Robot.ino
│
├── Circuit_Diagram/
│      └── Wiring.png
│
├── Images/
│      ├── Robot.jpg
│      ├── Prototype.jpg
│
├── Videos/
│      └── Demo.mp4
│
├── Documentation/
│      └── Project_Report.pdf
│
└── README.md
```

---

# ▶ How It Works

```
Power ON

↓

Sensors Scan Environment

↓

Detect Human

↓

Calculate Position

↓

Arduino Processes Data

↓

Motor Driver Receives Commands

↓

Robot Moves

↓

Repeat
```

---

# 📸 Expected Robot Behaviour

| Situation | Robot Action |
|------------|--------------|
| Human Ahead | Move Forward |
| Human Left | Turn Left |
| Human Right | Turn Right |
| Human Very Close | Stop |
| Human Lost | Stop |

---

# 🔋 Power Consumption

| Component | Voltage |
|------------|----------|
| Arduino | 5V |
| Ultrasonic Sensors | 5V |
| L298N | 7–12V |
| Motors | 6–12V |

---

# 🎯 Applications

- Personal Assistant Robots
- Service Robots
- Warehouse Robots
- Educational Robotics
- Industrial Automation
- Human Escort Robots
- Research Platforms
- Autonomous Delivery Robots
- Smart Trolley Systems
- Robotics Competitions

---

# 📈 Advantages

- Low Cost
- Easy to Build
- Beginner Friendly
- Modular Design
- Expandable
- Low Power Consumption
- Real-Time Operation
- Reliable Distance Measurement
- Open Source

---

# ⚠ Limitations

- Cannot identify a specific person.
- Ultrasonic sensors have limited field of view.
- Performance decreases on soft or angled surfaces.
- Limited outdoor performance due to environmental noise.
- Cannot distinguish multiple people.
- Limited sensing range.

---

# 🚀 Future Improvements

- 📷 ESP32-CAM Human Detection
- 🤖 OpenCV Integration
- 🧠 AI-Based Person Recognition
- 👤 Face Recognition
- 🎤 Voice Command Support
- 📡 IoT Monitoring
- 📱 Mobile App Control
- 🛰 GPS Tracking
- 🔋 Automatic Charging Dock
- 🌐 ROS Integration
- 🔄 SLAM Navigation
- 🧭 LiDAR-Based Mapping
- 🚶 Multi-Person Tracking
- 🎯 Gesture Recognition
- ☁ Cloud Connectivity

---

# 📊 Project Outcome

The project successfully demonstrates an autonomous robot capable of detecting and following a human target using ultrasonic sensors and Arduino. The robot performs real-time distance measurement, directional correction, and motor control while maintaining a safe following distance.

The project provides practical exposure to:

- Embedded Systems
- Arduino Programming
- Sensor Interfacing
- Motor Control
- Autonomous Navigation
- Robotics Fundamentals

---

# 🎓 Learning Outcomes

After completing this project, you will understand:

- Arduino Programming
- Ultrasonic Sensor Interfacing
- PWM Motor Control
- Robot Navigation
- Distance Measurement
- Autonomous Robotics
- Embedded System Design
- Hardware Integration
- Sensor Calibration
- Decision-Making Algorithms

---

# 🔮 Possible Upgrades

- ESP32 Version
- Raspberry Pi AI Vision
- TensorFlow Lite
- Edge AI
- YOLO Human Detection
- Bluetooth Control
- WiFi Monitoring
- Voice Assistant
- ROS2 Navigation
- LiDAR Mapping
- AI Object Avoidance
- Cloud Dashboard

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Koushik M**

**BE Mechatronics Engineering**  
The Oxford College of Engineering, Bangalore

**Areas of Interest**

- Robotics
- Embedded Systems
- IoT
- Artificial Intelligence
- Automation
- Computer Vision
- Edge AI

---

## ⭐ Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub to support the project and future developments.

> *"Building intelligent robots one project at a time."*
