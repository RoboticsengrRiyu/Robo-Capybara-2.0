# 🤖🦫 Capybara Robot Project

A fun robotics project inspired by the world's most chill animal, the **Capybara**. This robot combines electronics, programming, and mechanical design to create an interactive robotic companion capable of movement, sensing, and autonomous behaviors.

---

## 📸 Project Overview

The Capybara Robot is designed to:

- Move autonomously
- Avoid obstacles
- Respond to environmental inputs
- Demonstrate robotics and embedded systems concepts
- Provide a fun and educational robotics platform

---

## 🚀 Features

✅ Autonomous navigation

✅ Obstacle detection and avoidance

✅ Distance sensing

✅ Motor control

✅ Programmable behaviors

✅ Expandable hardware design

✅ Beginner-friendly robotics project

---

## 🛠 Hardware Components

| Component | Purpose |
|------------|-----------|
| Arduino / ESP32 | Main controller |
| Motor Driver | Controls DC motors |
| DC Motors | Robot movement |
| Wheels | Mobility |
| Ultrasonic Sensor (HC-SR04) | Obstacle detection |
| Battery Pack | Power supply |
| Chassis Frame | Structural support |
| Servo Motor (Optional) | Sensor scanning |
| LEDs (Optional) | Status indication |

---

## 💻 Software Requirements

- Arduino IDE
- ESP32 Board Package (if using ESP32)
- Required Arduino Libraries:
  - NewPing
  - Servo
  - WiFi (ESP32 only)

---

## 📂 Project Structure

```text
Capybara-Robot/
│
├── code/
│   ├── capybara_robot.ino
│   └── libraries/
│
├── hardware/
│   ├── wiring_diagram.png
│   └── chassis_design.stl
│
├── images/
│   ├── capybara_robot_front.jpg
│   └── capybara_robot_side.jpg
│
├── docs/
│   └── project_report.pdf
│
└── README.md
```

---

## ⚡ Wiring Overview

### Ultrasonic Sensor

| HC-SR04 | Arduino |
|----------|----------|
| VCC | 5V |
| GND | GND |
| TRIG | D9 |
| ECHO | D10 |

### Motor Driver

| Motor Driver | Arduino |
|--------------|----------|
| IN1 | D5 |
| IN2 | D6 |
| IN3 | D7 |
| IN4 | D8 |

---

## 🔧 Installation

1. Clone the repository:

```bash
git clone https://github.com/yourusername/capybara-robot.git
```

2. Open the Arduino IDE.

3. Install required libraries.

4. Connect your Arduino or ESP32 board.

5. Upload the firmware:

```bash
capybara_robot.ino
```

6. Power on the robot.

---

## ▶️ Usage

After powering on:

1. The robot initializes sensors.
2. Scans the surrounding environment.
3. Moves forward when the path is clear.
4. Detects obstacles.
5. Changes direction automatically.

---

## 🧠 Future Improvements

- Line following mode
- Bluetooth control
- Wi-Fi remote control
- Voice commands
- Camera integration
- AI object detection
- Mobile app support
- ROS integration

---

## 📷 Gallery

Add images of your Capybara Robot here.

```markdown
images/capybara_robot_front.jpg
```

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Submit a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Louise**  
Project Lead in Training | Robotics Enthusiast | HCLTech under NVIDIA

---

## 🌟 Inspiration

> "Stay calm, stay curious, stay capybara."

Built with ❤️, robotics, and capybara energy.
          FRONT

      ___________________
     /                   \
    /   CAPYBARA HEAD     \
   /_______________________\
   |   Ultrasonic Sensor   |
   |      (Eyes) 👀        |
   |-----------------------|
   |                       |
   |      ESP32 /          |
   |      Arduino          |
   |                       |
   |   Battery Pack 🔋     |
   |                       |
   |-----------------------|
   | Motor           Motor |
   | Wheel           Wheel |
   |                       |
   | Motor           Motor |
   | Wheel           Wheel |
   \_______________________/

           REAR
               Head
             _________
            /         \
           /  👀 👀    \
          /_____________\
                |
      ______________________
     |      ESP32 Board     |
     |                      |
     |     Battery Pack     |
     |______________________|
       O                O
      Wheel          Wheel
                 CAPYBARA ROBOT

            +----------------+
            |  HC-SR04       |
            | Ultrasonic     |
            +-------+--------+
                    |
                    |
               +----+----+
               | ESP32   |
               |Arduino  |
               +----+----+
                    |
      +-------------+-------------+
      |                           |
      |                           |
 +----+----+                 +----+----+
 |MotorDrv |                 | Servo   |
 |L298N    |                 | SG90    |
 +----+----+                 +----+----+
      |
 +----+----+----+----+
 | Motor|         Motor|
 +------+         +----+

      Battery Pack (7.4V - 12V)
Body:
- Foam board
- 3D printed shell
- Acrylic sheet

Electronics:
- ESP32 Dev Board
- L298N Motor Driver
- 4 DC Gear Motors
- HC-SR04 Sensor
- 18650 Battery Pack

Optional:
- Camera Module
- OLED Display
- Speaker Module
Capybara Robot V2
├── ESP32 Controller
├── OAK-D Camera
├── Computer Vision
├── Face Detection
├── Object Tracking
├── Voice Assistant
└── Autonomous Navigation
markdown


# 🤖 Robo Capybara 2.0

An AI chatbot app for Windows and phones.

## Planned Features

- AI-powered conversations
- Mobile-friendly chat interface
- Installable web app support
- Secure server-side AI connection

## Repository

[View Robo Capybara 2.0 on GitHub](https://github.com/RoboticsengrRiyu/Robo-Capybara-2.0)

## Clone the Repository

```bash
git clone https://github.com/RoboticsengrRiyu/Robo-Capybara-2.0.git
cd Robo-Capybara-2.0
```

## Status

🚧 Under development.