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

<!-- Add a verified current wiring diagram here -->

### Earlier ESP32 pin mapping (superseded — not for current wiring)

| Component               | Component pin      | ESP32 GPIO    |
| ----------------------- | ------------------ | ------------- |
| FlySky FS-iA6B receiver | iBUS signal        | GPIO 16 (RX2) |
| Left BTS7960            | RPWM               | GPIO 25       |
|                         | LPWM               | GPIO 26       |
|                         | R_EN               | GPIO 32       |
|                         | L_EN               | GPIO 33       |
| Right BTS7960           | RPWM               | GPIO 27       |
|                         | LPWM               | GPIO 14       |
|                         | R_EN               | GPIO 19       |
|                         | L_EN               | GPIO 23       |
| HC-SR04                 | TRIG               | GPIO 5        |
|                         | ECHO               | GPIO 18       |
| DHT11                   | DATA               | GPIO 4        |
| MQ-2                    | AO (Analog Output) | GPIO 34       |
| MPU-6050                | SDA                | GPIO 21       |
|                         | SCL                | GPIO 22       |

<img width="846" height="372" alt="Screenshot 2026-11-11 at 3 11 21 PM" src="https://github.com/user-attachments/assets/4ad6bee4-adf7-4a48-b704-efddb4d1ed18" />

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

| Item | Quantity | Price | Source |
|---|---:|---:|---|
| ESP32-CAM | 1 | $11.85 | [Amazon](https://amzn.in/d/05ZPeSK8) |
| DHT11 | 1 | $3.19 | [Amazon](https://amzn.in/d/08O5F5yI) |
| MQ-2 | 1 | $2.34 | [Amazon](https://amzn.in/d/07fVO7aY) |
| FlySky FS-i6 Transmitter and Receiver | 1 set | $80.56 | [Amazon](https://amzn.in/d/05y9W2ym) |
| Motor driver module | 2 | $5.43 each | [Amazon](https://amzn.in/d/0a1G5rhU) |
| DC geared motors with wheels | 2 pairs | $4.10 per pair | [Amazon](https://amzn.in/d/038v7Nqz) |
| Battery pack | 1 | $6.18 | [Amazon](https://robomart.com/product/3-7v-3000mah-18650-rechargeable-battery-pack-with-sm-2p-plug/?srsltid=AYCX9vKMwKaT6Ouw3cUH3dxZQUJzi8WPNtV1rf0UDFbKYxyahVaqgqjiaEw) |
| DC-DC voltage regulator | 1 | $7.57 | [Amazon](https://amzn.in/d/0cUM5xeF) |
| Jumper wires | 1 set | $4.10 | [Amazon](https://amzn.in/d/0dcwb0vP) |
| MPU-6050 | 1 | $2.76 | [Amazon](https://amzn.in/d/01SRWWcr) |
| HC-SR04 | 1 | $2.19 | [Amazon](https://amzn.in/d/0eEcQ6Mr) |
| 18650 battery holders | 3 | $2.75 per set | [Robocraze](https://robocraze.com/products/18650-3-cell-holder-charger-without-cover?variant=46868550942944&country=IN&currency=INR&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&utm_source=googleads&utm_medium=ppc&utm_campaign=24421808816&utm_content=_&utm_term=&campaignid=24421808816&adgroupid=&campaign=24421808816&gad_source=1&gad_campaignid=24427506883&gbraid=0AAAAADgHQvbZIqwAFFqlkXswWU7K56cjg&gclid=Cj0KCQiA_bnYBhDcARIsANd3ZIowBs-2tKDRjqFw-xewBpbpX6-3GQm3yDdH7xO8DtdIhNrIZ7m-sgMaAi_kEALw_wcB) |
| Main ESP32 | 1 | $4.86 | [Robocraze](https://robocraze.com/products/esp32-development-board-with-cp2102-wifi-bluetooth-dual-core-30-pin?variant=53806381531360&country=IN&currency=INR&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&utm_source=googleads&utm_medium=ppc&utm_campaign=23882674936&utm_content=_&utm_term=&campaignid=23882674936&adgroupid=&campaign=23882674936&gad_source=4&gad_campaignid=23873099925&gbraid=0AAAAADgHQvZdCXGrO9gD1KzzCwaJhZfMn&gclid=Cj0KCQiA_bnYBhDcARIsANd3ZIqSGmBy8OHajYysARHMPFGkIM5HkaKLftqCyeufK9yGoumJ3K0ZxvAaAqagEALw_wcB) |
| Mounting hardware | 1 set | TBD | [Amazon](https://www.amazon.in/s?k=robotics+standoff+screw+kit) |
| Chassis material and additional components | TBD | TBD | TBD |
| **Total known cost** | | **$147.41** | |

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

Any external code or models used will be credited here with their original sources once confirmed

## Disclaimer

HazardScout is an educational prototype for controlled testing and is not intended for use in actual hazardous environments or emergency response
