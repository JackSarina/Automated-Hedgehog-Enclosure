# Automated Bioactive Hedgehog Rehabilitation Enclosure (In Progress)

> A low-cost (~$200), low-stress, smart bioactive enclosure for hedgehog recovery, featuring automated environmental monitoring and non-invasive computer vision tracking.

![Final Build](docs/photos/final_build.png)

---

## Project Overview
Wild or recovering hedgehogs experience high stress in traditional clinical setups. This project provides an automated, low-intervention bioactive enclosure that tracks activity, weight, and movement patterns while keeping human disruption to an absolute minimum.

---

## Quick Navigation
* [System Architecture](./docs/system_architecture.md)
* [Mechanical Design & Prototype](./docs/mechanical_design.md)
* [Firmware & Software Setup](./docs/software_setup.md)
* [Bill of Materials (BOM) & Wiring](#-bill-of-materials--hardware)

---

## Bill of Materials & Hardware

| Component | Quantity | Purpose | 

- | **Raspberry Pi 3 Model B** | 1 | Camera server, Web UI, Data logging |
- | **Arduino Mega MCU** | 1 | Sensor data processing & motor control | 
- | **Raspberry Pi Camera Module (Wide View)** | 1 | Overhead visual tracking | 
- | **IR Break-Beam Sensors** | 1 pair | Entry/exit monitoring | 
- | **Hall-Effect Sensor Module** | 1 | Running wheel revolution counting | 
- | **SG90 Servo Motor** | 1 | Food/treat dispenser actuation | 
- | **Substrate** | Quantity based on enclosure size | Bioactive habitat structure |
- | **KY-037 Microphone Sensor** | 1 | Noise monitoring |
- | **Hampster Running Wheel** | 1 | Allows for activity tracking using hall effect Sensor |
- | **Neodymium Magnets** | 2 | Attached to running wheel for hall effect sensor |

---

## System Architecture & Wiring

The system utilizes a split-architecture design:
1. **Low-Level Layer (Arduino):** Handles millisecond-sensitive hardware pulses (break beams, wheel rotation, load cells) and communicates via USB Serial.
2. **High-Level Layer (Raspberry Pi 3B):** Runs the camera module, processes frames via lightweight YOLOv11n + NCNN inference, and hosts the local web dashboard via Flask.

![Wiring Schematic](hardware/wiring_schematic.png)

---

## Getting Started & Repository Layout

* **`/firmware/`**: Contains C code for the Arduino microcontroller.
* **`/software/`**: Contains Python scripts for the Raspberry Pi (camera stream, YOLOv5 inference, and serial parsing).
* **`/hardware/`**: Contains mechanical design notes, CAD mockups, and layout schematics.
* **`/docs/`**: Comprehensive documentation guides.

---

##  Authors & Contributions
* **Project Team:** Jack Sarina / Jackson Adams, Jawei Zou, Jackie White
* **Open Source:** Contributions, forks, and suggestions are welcome! Please open an issue if you have questions.

## References
* [1]ada L. IR breakbeam sensors. Adafruit Learning System 2014. https://learn.adafruit.com/ir-breakbeam-sensors/arduino (accessed November 30, 2026).
* [2]Direct IM. Wiring load cell and servo motor on Arduino Uno: HX711 guide. Industrial Monitor Direct 2026. https://industrialmonitordirect.com/blogs/knowledgebase/wiring-load-cell-and-servo-motor-on-arduino-uno-hx711-guide (accessed November 30, 2026).
* [3]Hrisko J. Arduino weighing scale with load cell and HX711. Maker Portal 2019. https://makersportal.com/blog/2019/5/12/arduino-weighing-scale-with-load-cell-and-hx711 (accessed November 30, 2026).
* [4]Instructables. RPM measurement using hall sensor and Arduino. Instructables 2016. https://www.instructables.com/RPM-Measurement-Using-Hall-Sensor-and-Arduino/ (accessed November 30, 2026).
* [5]Instructables. Arduino hall effect sensor with interrupts. Instructables 2019. https://www.instructables.com/Arduino-Hall-Effect-Sensor-With-Interrupts/ (accessed November 30, 2026).
* [6]kit40 S. KY-038 microphone sound sensor - SensorKit. Sensorkitjoy-Itnet n.d. https://sensorkit.joy-it.net/en/sensors/ky-038 (accessed November 30, 2026).
* [7]Portal M. Arduino tachometer - using a hall effect sensor (A3144) to measure rotations from a fan. Maker Portal n.d. https://makersportal.com/blog/2018/10/3/arduino-tachometer-using-a-hall-effect-sensor-to-measure-rotations-from-a-fan (accessed November 30, 2026).
* [8]PyTorch. Wwwpytorchorg n.d. https://pytorch.org/hub/ultralytics_yolov5/ (accessed November 30, 2026).
* [9]wagiminator. ATtiny412-HamsterTracker: Simple fitness monitoring device for your pet hamster. GitHub 2022. https://github.com/wagiminator/ATtiny412-HamsterTracker (accessed November 30, 2026).
* [10]Nazmus Nasir. How to turn your Raspberry Pi into a Flask App Server. YouTube; 2019.
