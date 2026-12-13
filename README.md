# 3H Robot — In-Pipe Inspection Robot

**Bachelor's graduation project · 2023**
Department of Electromechanical Engineering (Oil and Gas Equipment Branch), University of Technology – Iraq

An omnidirectional robot built to travel inside pipes and inspect them, so that problems such as **corrosion and internal holes** are found early, before they lead to pipe failure. The project was designed, built and tested by a team of three students under academic supervision.

<p align="center">
  <img src="images/in-pipe.jpg" alt="3H Robot inside a test pipe" width="420">
</p>

---

## Features

| | |
|---|---|
| 🛞 **Omnidirectional drive** | Four mecanum wheels let the robot move in any direction without turning, which suits the tight space inside a pipe. |
| 📡 **Distance sensing** | Four HC-SR04 ultrasonic sensors measure the distance to the pipe wall on the front, back, left and right. |
| 🎥 **Visual inspection** | A pan-tilt camera and two LED light bars show the inside of the pipe to the operator. |
| 🕹️ **Remote control** | The operator drives the robot with an analog joystick, and an LCD shows the four distances live. |
| 🖨️ **3D-printed body** | The chassis, covers, mounts and mecanum wheels were designed in SOLIDWORKS and 3D-printed. |

## How it works

The system has two parts connected by a cable:

- **Robot (Arduino Mega):** reads the joystick, drives four DC motors through two L298N motor drivers, reads the four ultrasonic sensors and sends the distances to the control unit over serial.
- **Control unit (Arduino Uno):** receives the distances and shows them on a 16×2 I2C LCD (`DF` front, `DB` back, `DL` left, `DR` right).

Power comes from a 12 V DC supply, with 12 V → 9 V and 12 V → 5 V converters for the boards and sensors.

## Build photos

| | | |
|:-:|:-:|:-:|
| <img src="images/front.jpg" width="260"><br>Front panel | <img src="images/side.jpg" width="260"><br>Side view | <img src="images/top-camera.jpg" width="260"><br>Top cover with camera |
| <img src="images/chassis.jpg" width="260"><br>3D-printed chassis | <img src="images/inside.jpg" width="260"><br>Inside the chassis | <img src="images/in-pipe.jpg" width="260"><br>Testing in a pipe |

## Mechanical design (SOLIDWORKS)

Every part was modelled in SOLIDWORKS, including a custom mecanum wheel. The wheel hub shaft was checked with a static stress analysis in SOLIDWORKS Simulation.

| | | |
|:-:|:-:|:-:|
| <img src="images/cad-mecanum-wheel.jpg" width="260"><br>Mecanum wheel assembly | <img src="images/cad-wheel-plate.jpg" width="260"><br>Wheel side plate | <img src="images/cad-roller.jpg" width="260"><br>Roller |
| <img src="images/cad-hub.jpg" width="260"><br>Wheel hub | <img src="images/cad-front-plate.jpg" width="260"><br>Front plate | |

## Electronics

### Components
- Arduino Mega 2560 (robot) and Arduino Uno (control unit)
- 2 × L298N dual H-bridge motor drivers
- 4 × DC gear motors with mecanum wheels
- 4 × HC-SR04 ultrasonic sensors
- Analog joystick module
- 16×2 LCD with I2C adapter
- Pan-tilt camera and 2 × LED light bars
- 12 V DC power supply with 12 V → 9 V and 12 V → 5 V converters

### Wiring diagrams

| Robot (Arduino Mega) | Control unit (Arduino Uno) |
|:-:|:-:|
| <img src="images/wiring-robot.jpg" width="420"> | <img src="images/wiring-controller.jpg" width="420"> |

### Pin map — Arduino Mega (robot)

| Pin | Connected to |
|---|---|
| 22 / 23 | Ultrasonic front — Trig / Echo |
| 24 / 25 | Ultrasonic back — Trig / Echo |
| 26 / 27 | Ultrasonic left — Trig / Echo |
| 28 / 29 | Ultrasonic right — Trig / Echo |
| 6, 14, 15 | L298N (left) — enA, in1, in2 |
| 7, 16, 17 | L298N (left) — enB, in3, in4 |
| 8, 18, 19 | L298N (right) — enA, in1, in2 |
| 9, 20, 21 | L298N (right) — enB, in3, in4 |
| A4 / A5 | Joystick X / Y axis |
| 10 / 11 | Serial link to Arduino Uno |

### Pin map — Arduino Uno (control unit)

| Pin | Connected to |
|---|---|
| A4 / A5 | LCD SDA / SCL |
| 5V / GND | LCD VCC / GND |
| TX / RX | Mega pins 10 / 11 |
| GND | Common ground |

The same pin map is in [`docs/pin-map.xlsx`](docs/pin-map.xlsx).

## Repository structure

```
3H-Robot/
├── code/
│   ├── robot_mega.ino   # Robot: motors, joystick, ultrasonic sensors
│   └── robot_uno.ino    # Control unit: LCD distance display
├── cad/                 # SOLIDWORKS part files (.SLDPRT)
├── docs/
│   └── pin-map.xlsx     # Pin connection table
└── images/              # Photos, renders and wiring diagrams
```

## Running the code

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Install the **LiquidCrystal I2C** library (Sketch → Include Library → Manage Libraries).
3. Upload `code/robot_mega.ino` to the Arduino Mega and `code/robot_uno.ino` to the Arduino Uno.
4. If the LCD stays blank, try the I2C address `0x3F` instead of `0x27` in `robot_uno.ino`.

## CAD files

| File | Part |
|---|---|
| `base.SLDPRT` | Chassis base |
| `front1.SLDPRT` | Front plate (engraved) |
| `front2.SLDPRT` | Back plate |
| `right4.SLDPRT` | Side plate |
| `top4.SLDPRT` | Top cover / camera mount |
| `wheel-plate.SLDPRT` | Mecanum wheel side plate |
| `roller.SLDPRT` | Mecanum wheel roller |
| `roller-bracket.SLDPRT` | Roller bracket |
| `hub-shaft.SLDPRT` | Wheel hub |
| `bolt.SLDPRT` | Roller axle bolt |

---

**Author:** [Humam Younus Luaibi](https://humamluaibi.github.io) · [LinkedIn](https://www.linkedin.com/in/humam-younus-luaibi-a12075201/)
