# HazardScout

A remote controlled educational robot for environmental inspection in controlled indoor test areas

## Overview

HazardScout is a robot project that uses sensors to record information about its surroundings and display data on a dashboard

The robot combines robotics sensor integration computer systems and wireless communication to create a small inspection robot

## Why I made this project

I wanted to build a project that combines CAD electronics and programming and learn how these different parts work together in an actual robot

## Objectives

- Create a remote controlled rover
- Monitor temperature humidity and general gas sensor readings
- Measure distance to nearby objects
- Display sensor readings on a dashboard
- Investigate adding a camera later

## Features and current progress

- Phone based remote control is planned instead of the original FlySky FS-i6 transmitter
- Four BO geared motors and two TB6612FNG motor drivers are connected but still need testing
- DHT11 temperature and humidity sensor and MQ-2 module are connected but still need testing
- HC-SR04 distance sensor and MPU-6050 are planned for integration
- ThingSpeak logging was tested in simulation
- The local dashboard currently uses simulated values
- ESP32-CAM integration is planned for later

Everything in the main rover is intended to be controlled and processed using an ESP32

## Parts

| Part | Purpose |
|---|---|
| ESP32 | Main microcontroller |
| TB6612FNG (2) | Motor control |
| BO geared motors (4) | Robot movement |
| HC-SR04 | Distance measurement |
| DHT11 | Temperature and humidity monitoring |
| MQ-2 | Experimental gas sensing |
| MPU-6050 | Motion and orientation sensing |
| LM2596 | Voltage regulation |
| Battery pack | Proposed power supply subject to safety checks |
| ESP32-CAM | Camera feed (planned) |

## Wokwi Simulation

HazardScout has been created with its initial sensor system using Wokwi

The earlier simulation included an ESP32 ultrasonic sensor temperature and humidity sensor MQ-2 and LED and buzzer alerts

The LED and buzzer have been removed from the current hardware plan but are kept here as part of the project history

## ThingSpeak Dashboard

This is where the sensor data from the simulation was stored and displayed in graphs

- Distance (cm)
- Temperature (°C)
- Humidity (%)
- MQ-2 analog sensor reading

## Local Dashboard

The dashboard is being built using HTML CSS and JavaScript and the next step is to replace simulated readings with actual readings from the ESP32

<!-- Add a real dashboard screenshot here -->

## CAD 
<img width="1470" height="956" alt="Screenshot 2026-11-07 at 3 54 18 PM" src="https://github.com/user-attachments/assets/ce46be4d-70ec-41fe-b2d5-2f2ecb952766" />
<img width="1470" height="956" alt="Screenshot 2026-11-07 at 3 54 11 PM" src="https://github.com/user-attachments/assets/9d80ec3c-cb9a-4e96-97aa-ef942c3e1f03" />
<img width="1470" height="956" alt="Screenshot 2026-11-07 at 3 58 03 PM" src="https://github.com/user-attachments/assets/fdc85809-d4a7-4955-b034-651f9946810c" />
<img width="1470" height="956" alt="Screenshot 2026-11-11 at 2 40 02 AM" src="https://github.com/user-attachments/assets/774f662c-4e94-476a-9b59-09cea5219dd5" />
<img width="1470" height="956" alt="Screenshot 2026-11-11 at 2 40 17 AM" src="https://github.com/user-attachments/assets/f12d9b9d-80c2-43b4-a587-145a55f91b7f" />

## Wiring documentation

The original pin mapping below is kept as a record of the earlier design and is not the wiring guide for the current hardware

The current build uses TB6612FNG drivers instead of BTS7960 drivers and the updated wiring diagram will be added after the connections and power system have been checked with a club mentor

## Pin Connections

| Component | Component pin | ESP32 GPIO |
|-----------|---------------|------------|
| FlySky FS-iA6B Receiver | iBUS Signal | GPIO 36 (UART RX) |
| Left TB6612FNG | PWMA | GPIO 33 |
| | AIN1 | GPIO 26 |
| | AIN2 | GPIO 25 |
| | BIN1 | GPIO 27 |
| | BIN2 | GPIO 14 |
| | PWMB | GPIO 33 |
| | STBY | 3.3V |
| Right TB6612FNG | PWMA | GPIO 4 |
| | AIN1 | GPIO 17 |
| | AIN2 | GPIO 16 |
| | BIN1 | GPIO 18 |
| | BIN2 | GPIO 19 |
| | PWMB | GPIO 4 |
| | STBY | 3.3V |
| HC-SR04 | TRIG | GPIO 32 |
| | ECHO | GPIO 34 (Voltage Divider) |
| DHT11 | DATA | GPIO 23 |
| MQ-2 | AO (Analog Output) | GPIO 35 (Voltage Divider) |
| MPU-6050 | SDA | GPIO 21 |
| | SCL | GPIO 22 |

## Power Connections

| Component | Component Pin | Power Supply |
|---|---|---|
| 3S 18650 Battery Pack | Positive (+) | LM2596 IN+ |
| 3S 18650 Battery Pack | Negative (-) | LM2596 IN- |
| ESP32 DevKit V1 | VIN | LM2596 OUT+ (5V) |
| FlySky FS-iA6B Receiver | VCC | LM2596 OUT+ (5V) |
| Left TB6612FNG | VM | LM2596 OUT+ (5V) |
| Right TB6612FNG | VM | LM2596 OUT+ (5V) |
| Left TB6612FNG | VCC | ESP32 3.3V |
| Right TB6612FNG | VCC | ESP32 3.3V |
| HC-SR04 | VCC | LM2596 OUT+ (5V) |
| DHT11 | VCC | ESP32 3.3V |
| MQ-2 | VCC | LM2596 OUT+ (5V) |
| MPU-6050 | VCC | ESP32 3.3V |
| LM2596 | OUT- | Common Ground |
| All Components | GND | Common Ground |

All components share a common ground to ensure stable signal communication.

The LM2596 buck converter regulates the 3S battery output to 5V and supplies the electronics and motor drivers.

The TB6612FNG drivers receive 5V at their VM pins to operate the 3–6V BO motors.

The 3.3V logic supply is provided by the ESP32 to the TB6612FNG VCC pins and compatible sensors.

## Motor Connections

| Motor Driver | Output Pins | Motor |
|--------------|-------------|-------|
| Left TB6612FNG | AO1, AO2 | Front Left BO Motor |
| | BO1, BO2 | Rear Left BO Motor |
| Right TB6612FNG | AO1, AO2 | Front Right BO Motor |
| | BO1, BO2 | Rear Right BO Motor |

## Voltage Dividers

| Component | R1 (Signal to GPIO) | R2 (GPIO to GND) |
|-----------|---------------------|------------------|
| HC-SR04 ECHO | 1 kΩ | 1.8 kΩ |
| MQ-2 AO | 10 kΩ | 18 kΩ |

<img width="778" height="576" alt="Screenshot 2026-12-28 at 6 29 15 PM" src="https://github.com/user-attachments/assets/cb0688e2-2d66-429e-b523-ff1c2f2d4b0f" />



### ESP32-CAM reference (planned integration)

| Camera signal | ESP32-CAM GPIO |
| ------------- | -------------- |
| PWDN          | 32             |
| RESET         | -1             |
| XCLK          | 0              |
| SIOD          | 26             |
| SIOC          | 27             |
| Y9            | 35             |
| Y8            | 34             |
| Y7            | 39             |
| Y6            | 36             |
| Y5            | 21             |
| Y4            | 19             |
| Y3            | 18             |
| Y2            | 5              |
| VSYNC         | 25             |
| HREF          | 23             |
| PCLK          | 22             |
| Flash LED     | 4              |

<img width="431" height="370" alt="Screenshot 2026-11-11 at 3 17 36 PM" src="https://github.com/user-attachments/assets/4410a5ae-31f8-4707-9ce4-dd79d3bd0a53" />

## Assembly plan

1. Finish the CAD assembly and check that the mounting points fit the components
2. Mount the mechanical parts and wheels
3. Ask the club mentor to verify the electronics and power system before powering the rover
4. Test the sensor readings on a supervised bench setup
5. Test the software and dashboard with simulated readings before integrating hardware
6. Document the final assembly with actual photos

## Flashing the firmware

1. Install Arduino IDE and the ESP32 board package
2. Open the sensor test sketch from the project firmware when available
3. Install the libraries specified by the sketch
4. Select the matching ESP32 board and serial port
5. With the motor power disconnected upload the sensor test sketch over USB
6. Open Serial Monitor to check the output

The final firmware filename and library versions still need to be documented

## Bill of materials

## Bill of Materials (BOM)

| Item | Quantity | Unit Price (USD) | Total Price (USD) | Source |
|---|---:|---:|---:|---|
| ESP32-CAM | 1 | $11.85 | $11.85 | [Amazon](https://amzn.in/d/05ZPeSK8) |
| ESP32 DevKit | 1 | $6.03 | $6.03 | [Amazon](https://amzn.in/d/0cCCtQW4) |
| DHT11 temperature and humidity sensor | 1 | $3.19 | $3.19 | [Amazon](https://amzn.in/d/08O5F5yI) |
| MQ-2 gas sensor module | 1 | $2.34 | $2.34 | [Amazon](https://amzn.in/d/07fVO7aY) |
| FlySky FS-i6 transmitter with receiver | 1 | $80.56 | $80.56 | [Amazon](https://amzn.in/d/05y9W2ym) |
| TB6612FNG motor driver module | 2 | $5.43 | $10.86 | [Amazon](https://amzn.in/d/0a1G5rhU) |
| DC geared motors with wheels | 1 | $4.10 | $4.10 | [Amazon](https://amzn.in/d/038v7Nqz) |
| Battery pack | 1 | $6.18 | $6.18 | [Amazon](https://amzn.in/d/0dhKI8e7) |
| DC-DC voltage regulator | 1 | $7.57 | $7.57 | [Amazon](https://amzn.in/d/0cUM5xeF) |
| Jumper wires (set) | 1 | $4.10 | $4.10 | [Amazon](https://amzn.in/d/0dcwb0vP) |
| Mounting hardware (set) | 1 | $1.80 | $1.80 | [Amazon](https://www.amazon.in/s?k=robotics+standoff+screw+kit) |
| MPU-6050 | 1 | $2.76 | $2.76 | [Amazon](https://amzn.in/d/01SRWWcr) |
| HC-SR04 ultrasonic sensor | 1 | $2.19 | $2.19 | [Amazon](https://amzn.in/d/0eEcQ6Mr) |
| 18650 lithium-ion battery holders (pack of 3) | 1 | $2.75 | $2.75 | [Amazon](https://amzn.in/d/00JDpUF2) |
| **TOTAL** | | | **$150.38** | |


## Known issues

- Motor driver and power supply ratings have not been verified
- Sensor voltage compatibility and calibration still need checking
- The dashboard has not yet been connected to live hardware readings
- Camera integration is incomplete
- The MQ-2 is not a certified gas safety detector
- The final wiring diagram and full assembly photos still need to be added

## Credits

- Wokwi for simulation
- ThingSpeak for sensor data logging
- Arduino and ESP32 documentation for firmware development
- Fusion 360 for CAD modelling

