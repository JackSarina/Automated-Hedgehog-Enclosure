# System Architecture
* The enclosure uses a split architecture: an Arduino Mega handles timing-sensitive sensors and the servo, whereas the Raspberry Pi 3B handles vision, logging, and the web dashboard. They communicate over USB serial.

## Block Diagram
<img width="3395" height="1370" alt="image" src="https://github.com/user-attachments/assets/49c16299-d8bc-4881-8f2b-aa6af6261ed2" />

## Components

| Layer | Function | Hardware/Software |
| --- | --- | --- | 
| Mega | Wheel Activity | Hall-Effect sensor + 2 magnets on wheel | 
| Mega | Entry/exit detection | IR break-beam pair |
| Mega | Noise level | KY-037 microphone sensor | 
| Mega | Weight | Load cell + amplifier |
| Mega | Feeding | SG90 servo |
| Pi | Vision | Pi camera (wide), YOLOv11n via NCNN | 
| Pi | Logging | Serial parser writing to SQlite; inspected with BD Browser for SQlite |
| Pi | Dashboard | Flask: acoustic, wheel, and charts plus live camera feed |

## Serial Protocol 
* 115200 baud, one text line per message, Mega to Pi; there is no back and forth, only one-way messaging.

| Line from Mega | Stored as (event_type,value) | 
| --- | --- | 
| mic: <n> or sound_detected | mic,level (or 1) |
| rpm: <n>, <n> rpm, or wheel: <n> | wheel, RPM |
| weight: <n> [g|kg] | weight, grams (kg converted) | 
| ACK: FOOD_DISPENSED | feed, dispensed |
| TRANSIT: <text> | transit, text |

* Any other line (debug prints) is ignored. To limit database growth, weight is stored at most every 2s while a plausible reading (50-1500g) is present, and once a minute otherwise. Idle wheel (0 RPM) rows are stored at most every 30s.

## Database 
* Sensor_readings(id, timestamp, event_type, value) holds all events and timestamps them with the Pi's local time (YYYY-MM-DD HH:MM:SS). app_settings(key, value) stores the selected age range.

## Feeding Logic
1. **Current weight:** The median of the last 5 valid readings (50-1500g), used only if they agree within 10g.
2. **Reference weight:** The animal's own 7-day median is the reference weight once at least 500 valid readings exist; otherwise, the target for the selected age range.
3. **Angle:** Begins at 45° minus 1.5° for each percent of deviation beyond a 5% buffer, limited to 10°-90°. Heavier than reference yields a smaller angle, but the gate never fully closes.
4. **Schedule:** Feeding hours 08:00 am and 8:00 pm. The Mega reports "ACK: FOOD_DISPENSED" when the gate closes.

 | Age range | Min (g) | Target (g) | Max (g) |
 | --- | --- | --- | --- | 
 | 3-4 weeks | 75 | 110 | 150 | 
 | 6-8 weeks | 150 | 200 | 250 | 
 | 4-6 months | 250 | 375 | 500 | 
 | 1 year | 300 | 450 | 600 | 
 | 2-4 years + | 300 | 450 | 600 | 

 
 

