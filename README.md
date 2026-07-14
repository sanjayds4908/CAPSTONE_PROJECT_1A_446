# 🌍 Multi-Sensor Environmental Monitoring and Intelligent Servo Control using STM32F446RE

An embedded system project that integrates **multiple sensors, real-time data processing, and intelligent servo control** using the **STM32F446RE microcontroller**.

The system monitors environmental parameters such as **temperature, light intensity, and obstacle distance** and automatically controls a servo motor based on sensor conditions. It supports both **AUTO mode and MANUAL mode** with real-time monitoring through UART communication.

---

# 📌 Project Overview

The **Multi-Sensor Environmental Monitoring and Intelligent Servo Control System** is designed to demonstrate real-time embedded control using STM32F446RE.

The system collects data from:

- DHT11 Temperature Sensor
- LDR Light Sensor
- HC-SR04 Ultrasonic Sensor
- Potentiometer

The STM32F446RE processes sensor inputs and generates intelligent servo control decisions using predefined priority-based logic.

The system provides two operating modes:

- **AUTO Mode** – Servo position is automatically controlled based on environmental conditions.
- **MANUAL Mode** – Servo angle is controlled using a potentiometer.

Real-time system parameters such as mode, temperature, distance, LDR value, and servo angle are transmitted through UART for monitoring. 1

---

# 🚀 Features

## 🌡 Environmental Monitoring

- Temperature measurement using DHT11 sensor
- Light intensity measurement using LDR sensor
- Distance measurement using HC-SR04 ultrasonic sensor
- Analog signal processing using ADC
- Real-time sensor data acquisition

---

## 🤖 Intelligent Servo Control

- PWM-based SG90 servo motor control
- Servo angle control from 0° to 180°
- Intelligent decision-making based on sensor inputs
- Safety override using ultrasonic detection

---

# 🔄 Operating Modes

## 🟢 AUTO Mode

The system automatically controls servo position according to environmental conditions.

Control Priority:

```
1. Ultrasonic Object Detection
          |
          ↓
Distance < 10 cm
          |
          ↓
Servo moves to 90°

-----------------------------

2. LDR Light Detection

Dark Condition
          |
          ↓
Servo moves to 0°

-----------------------------

3. Temperature Monitoring

Temperature ≥ Threshold
          |
          ↓
Servo moves to 180°

-----------------------------

4. Normal Condition

Servo angle calculated using sensor values
```

---

## 🔵 MANUAL Mode

- Servo angle controlled using potentiometer
- Potentiometer ADC value converted into servo angle
- Ultrasonic safety override remains active
- Dark condition protection enabled

---

# 🏗 System Architecture

```
                 Environmental Area

                       |
        -----------------------------------
        |                |                |
      DHT11            LDR            HC-SR04
   Temperature       Light          Distance

        |                |                |

        -----------------------------------

                       |

                STM32F446RE MCU

                       |

        -----------------------------------

        |              |                |

       ADC            PWM             UART

        |              |                |

  Sensor Processing  Servo Motor   PC Terminal

                       |

                  SG90 Servo

```

---

# 🔌 Hardware Components

| Component | Purpose |
|-----------|---------|
| STM32F446RE | Main controller |
| DHT11 | Temperature measurement |
| HC-SR04 | Distance detection |
| LDR Sensor | Light intensity measurement |
| SG90 Servo Motor | Intelligent actuator |
| Potentiometer | Manual servo control |
| Push Button | Mode switching |
| LED | Mode indication |

---

# 🔧 Pin Configuration

| Device | STM32 Pin | Interface |
|--------|-----------|-----------|
| HC-SR04 Trigger | PB1 | GPIO Output |
| HC-SR04 Echo | PA0 | GPIO Input |
| LDR Sensor | PA1 | ADC Input |
| DHT11 Data | PB0 | One Wire |
| Servo Signal | PA6 | PWM Output |
| Potentiometer | PC1 | ADC Input |
| Push Button | PC13 | EXTI |
| LED | PA5 | GPIO Output |
| UART TX | PA2 | UART2 |
| UART RX | PA3 | UART2 |

2

---

# 🛠 Technologies Used

## Hardware

- STM32F446RE Nucleo Board
- DHT11 Temperature Sensor
- HC-SR04 Ultrasonic Sensor
- LDR Module
- SG90 Servo Motor
- Potentiometer
- LED
- Push Button


## Embedded Development

- Embedded C
- STM32CubeIDE
- STM32 HAL Library
- ADC Interfacing
- GPIO Programming
- PWM Generation
- UART Communication
- Interrupt Handling


## Communication Protocols

- UART
- ADC
- PWM
- One Wire Communication


## Development Tools

- STM32CubeIDE
- VS Code
- Git & GitHub

---

# 📂 Project Structure

```
Multi-Sensor-Environmental-Control-STM32/

│
├── STM32_Project/
│
├── Core/
│   ├── Src/
│   │   └── main.c
│   │
│   └── Inc/
│
├── Drivers/
│
├── Documentation/
│
└── README.md

```

---

# ⚙️ Working Principle

1. STM32 initializes all peripherals.

2. Sensors continuously collect environmental data.

3. ADC reads analog values from LDR and potentiometer.

4. DHT11 provides temperature data.

5. HC-SR04 measures obstacle distance.

6. STM32 processes sensor values.

7. Servo position is calculated based on operating mode.

8. PWM signal controls servo motor angle.

9. UART transmits real-time system status.

---

# 📡 UART Monitoring Output

Example:

```
Mode:AUTO
Temp:30 C
Distance:25 cm
LDR:1500
Servo:120 deg

```

---

# 🧪 Testing

## Test 1: Power-On Stability

Expected:

- AUTO mode starts
- Servo reaches stable position


## Test 2: Sensor Response

Expected:

- Servo responds to temperature and light changes


## Test 3: Ultrasonic Priority Test

Condition:

```
Distance < 10 cm
```

Expected:

```
Servo = 90°
```

---

## Test 4: Mode Switching

Using push button:

```
AUTO ↔ MANUAL
```

Expected:

- Mode changes correctly


## Test 5: Manual Control

Expected:

- Potentiometer controls servo angle
- Ultrasonic safety override works

3

---

# 🔮 Future Enhancements

- IoT-based remote monitoring
- Mobile application integration
- Cloud data storage
- AI-based environmental prediction
- Multiple actuator control
- Advanced sensor fusion algorithms

---

# 🎯 Project Objectives

The main objectives of this project are:

- Develop a real-time embedded monitoring system
- Interface multiple sensors with STM32
- Implement intelligent actuator control
- Understand ADC, PWM, UART, and GPIO programming
- Design a reliable sensor-based automation system

---

# 👨‍💻 Developer

**Sanjay D S**

Electronics and Communication Engineering (ECE)

GitHub:

https://github.com/sanjayds4908


---

# ⭐ Support

If you find this project useful, please give a ⭐ to this repository.
