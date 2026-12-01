# Firmware & Software Setup

| Target | Path | Language |
| --- | --- | --- |
| Arduino Mega | firmware/main_mcu/ | C/C++ (Arduino) |
| Raspberry Pi 3B | software/ | Python |

# 1. Arduino Mega

## Requirements: Arduino IDE, plus Sensors.h, HX711.h, & Servo.h libraries

## Flash: 
* 1. Open firmware/main_mcu/main_mcu.ino
* 2. Select Arduino Mega 2560 and the correct port
* 3. Upload, then open Serial Monitor at 115200 baud rate to confirm data is streaming

## Pin Map
* | Sensor | Pin |
* | --- | --- |
* | IR break-beam (movement) | pin 10 |
* | Hall effect sensor (wheel) | pin 2 |
* | KY-037 microphone sensor | pin 13 & pin A0 |
* | Load cell dout & sck | pin 3 (dout) & pin 4 (sck) |
* | SG 90 servo motor | pin 5 |

## Load Cell Calibration 
* Record the tare reading with the platform empty; place a known mass, compute 
calibration_factor = current_factor × displayed_weight / known_weight
* Store the new calibration factors in main_mcu.ino under "variables & timing", and verify with a second mass.

# 2. Raspberry Pi 3B
* Raspberry Pi OS (64-bit), headless SSH enabled

## Login
* Once setup for the Pi has been completed, sign into the Pi using the following commands.
* 
