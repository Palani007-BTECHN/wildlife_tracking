# WildTrack: IoT-Based Smart Animal Tracking & Geofencing System

ESP32 animal tracker with on-device GNSS geofencing, ESP-NOW telemetry, automatic SIM800C SMS fallback alerts, and a local Flask + Leaflet live monitoring dashboard.

---

## Demo Video

<!-- Drag and drop major video.mp4 here in the GitHub web editor to embed it -->

---

## Overview

Human-wildlife conflict (HWC) and straying livestock require tracking systems that keep working where mobile networks are weak or absent. Satellite collars are expensive and require monthly data plans, while GSM-only collars go silent under thick canopy. This project implements a low-cost, hybrid **collar node + edge base station + WildTrack web dashboard** system:

- **On-Collar Geofencing:** Geofence checks run directly on the ESP32 using the **Haversine formula** (for circular fences) and **even-odd ray casting** (for irregular polygons).
- **Dual-Path Alerting:** Primary telemetry travels over connectionless **ESP-NOW (2.4 GHz)** to an edge base station equipped with a 16×2 I²C LCD and active piezo buzzer. If consecutive deliveries fail (`N` misses), the collar automatically wakes the **SIM800C GSM/GPRS** modem to send an SMS alert with the last known fix.
- **Motion-Gated Power Saving:** An SW-420 vibration sensor wakes the ESP32 from deep sleep on movement (1 Hz GNSS polling) and drops polling to 0.05 Hz (one fix every 20 s) when idle, cutting average current draw by about **84%**.
- **Solar Energy Harvesting:** A 5 V monocrystalline solar panel recharges a 3S Li-ion (3×18650) battery pack via a step-up DC-DC charger.

*Note: All tests were carried out on the campus of Jain (Deemed-to-be University), Bengaluru; none involved live animals.*

---

## System Architecture

```text
[Collar Node] ──(ESP-NOW, 2.4 GHz)──► [Edge Base Station] ──(USB Serial, 9600 baud)──► [WildTrack Dashboard]
  ESP32, GNSS,                           ESP32, 16x2 LCD,                                Python Flask + LeafletSystem Components & Roles
Component

Model / Rating

Role

Microcontroller

ESP32-WROOM-32 (dual-core 240 MHz)

Geofence logic, ESP-NOW, AT commands

GNSS Module

Quectel (GPS / GLONASS)

NMEA position stream (9600 baud)

Cellular Modem

SIM800C quad-band (GSM/GPRS)

Backup SMS alert

Motion Sensor

SW-420 + LM393 comparator

Rest/active detection, RTC deep-sleep wake-up

Battery Pack

3S Li-ion (3 × 18650)

11.1 V nominal, 12.6 V fully charged

Solar Panel

5 V monocrystalline

Daytime recharging

Step-up Charger

DC-DC (~92% efficiency)

Panel to 3S Li-ion pack

Buck Converter

DC-DC

12 V to 5 V logic rail

Base Display

16×2 I²C LCD

Displays GPS fix and status

Alarm

Active piezo buzzer

Immediate local breach warning

Base Supply

12 V regulated

Edge base station power


Firmware & Mathematical Models
1. Motion-Gated Duty Cycle
Active (Motion detected): GNSS fixes taken at 1 Hz.

Idle (No vibration): Fix rate drops to 0.05 Hz (every 20 s), ESP32 sleeps between fixes.

Fallback Trigger: Uses consecutive failed ESP-NOW deliveries (N misses) rather than distance, so SMS fallback works whether caused by range, terrain, or interference.

2. Geofence Calculation
Circular Fence (Haversine Formula): Computes great-circle distance d between fence centre (φc, λc) and animal position (φa, λa) using mean Earth radius RE ≈ 6371 km. Breach flag B = 0 if d ≤ Rgeo (inside), else B = 1 (breach).

Irregular Pasture (Even-Odd Ray Casting): Casts a ray east from the animal's position and counts polygon edge crossings. Odd = inside, Even = outside.

3. Operating Modes & Current Draw
Mode

Current

Duration

Deep sleep (ESP32)

~15 µA

Between fixes

GNSS fixing

~25 mA

During a fix

ESP-NOW transmit

~120 mA

≤ 4 ms per packet

GSM burst (SMS)

350 to 1850 mA

~2.5 s per alert


Experimental Results (Campus Testing)
GNSS Positioning Accuracy (Quectel Module)
Condition

Mean TTFF (s)

Mean HDOP

Horizontal Error (m)

Open ground

28.4

0.92

1.4 ± 0.3

Light canopy

34.1

1.25

2.1 ± 0.5

Near buildings

39.2

1.44

2.6 ± 0.6

Dense foliage

49.7

1.82

3.8 ± 0.9


Wireless Link Comparison
Parameter

ESP-NOW

Wi-Fi (TCP)

SIM800C GSM

Handshake

None (0 ms)

2.4 s (AP assoc.)

11.2 s (PPP attach)

Latency

3.2 ms

48.5 ms

1920 ms

Peak TX Current

120 mA

220 mA

1850 mA

Max. LOS Range

180–220 m

60–80 m

Cellular coverage

Infrastructure

None (P2P)

Router / AP

Cellular tower


Key Measured Performance
ESP-NOW Packet Delivery: >98% up to 160 m line of sight (no frames received beyond 220 m).

Haversine Calculation Time: <18 µs on ESP32.

Breach-to-Buzzer Latency: 412 ms mean.

SMS Backup Alert Latency: 4.8 s average (depends on cellular network conditions).

Solar Charging (650–800 W/m²): 5 V panel supplies 110–180 mA (~0.55–0.9 W), delivering ~45–75 mA into the 11.1 V pack after 92% conversion efficiency.

Power Autonomy (without sunlight, 2000 mAh pack, 80% usable): ~20 days at rest (3.4 mA avg), ~75 hours at continuous 1 Hz (~21 mA avg), ~8 days at 25% active duty cycle (~7.9 mA avg).

Running the WildTrack Flask Dashboard
1. Prerequisites
Python 3.x

Edge base station connected via USB serial (e.g., COM3 at 9600 baud on Windows, or /dev/ttyUSB0 on Linux)

2. Setup & Launch
Linux / macOS / WSL:

Bash


cp .env.example .env
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
Windows (PowerShell):

PowerShell


Copy-Item .env.example .env
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
Open http://127.0.0.1:5000 in your browser to view the live Leaflet map, motion state (Idle / Active), geofence status (Inside fence / breach alert), battery voltage/percentage, and serial link status.

Limitations & Future Work
Current Limitations
Campus testing only; collar weight, comfort, and animal welfare must be evaluated before field use.

Battery percentage uses simple voltage mapping; pack voltage is the more reliable metric.

SW-420 mechanical switch lacks sensitivity to slow grazing motion.

SIM800C operates on 2G networks, which some operators are retiring.

Cellular path is limited to SMS (no cloud GPRS upload yet).

Future Work
Field trials with livestock under appropriate permissions.

ESP-Mesh for multi-hop coverage across a herd.

GPRS/cloud server telemetry upload for remote dashboard access.

Upgrade from SIM800C (2G) to LTE-M or NB-IoT modem.

3S BMS protection board, ESP-NOW encryption, debouncing at fence boundaries, TinyML distress detection, and IP68 enclosure.

Authors
Dept. of Electronics and Communication Engineering

Jain (Deemed-to-be University), Bengaluru, Karnataka, India

Dr. Hari Krishna Moorthy — hari.moorthy@jainuniversity.ac.in

Palani Kumar Reddy — 23btrec035@jainuniversity.ac.in

Madde Pavan — juug241btech14241@jainuniversity.ac.in

Jayanth K C — 23btrec007@jainuniversity.ac.in


  SW-420, SIM800C,                       Active Piezo Buzzer                             (Live Map & Telemetry)
  Solar + 3S Li-ion
        │
        └──(SMS Fallback after N misses)──► [Cellular Network (GSM)] ──► [Warden's Mobile Phone]
