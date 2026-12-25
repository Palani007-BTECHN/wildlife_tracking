# WildTrack: IoT-Based Smart Animal Tracking & Geofencing System

ESP32 animal tracker with on-device GNSS geofencing, ESP-NOW telemetry, automatic SIM800C SMS fallback alerts, and a local Flask + Leaflet live monitoring dashboard.

---

## Demo Video

<!-- Drag and drop major video.mp4 here in the GitHub web editor to embed it -->

---

## Overview

Human-wildlife conflict (HWC) and straying livestock require tracking systems that remain reliable where mobile networks are weak or absent. This project implements a low-cost, hybrid **collar node + edge base station + WildTrack web dashboard** system:

- **On-Collar Geofencing:** Geofence checks run directly on the ESP32 using the **Haversine formula** (for circular fences) and **even-odd ray casting** (for irregular polygons).
- **Dual-Path Alerting:** Primary telemetry travels over connectionless **ESP-NOW (2.4 GHz)** to an edge base station equipped with a 16×2 I²C LCD and piezo buzzer. If consecutive deliveries fail, the collar automatically wakes the **SIM800C GSM/GPRS** modem to send an SMS alert with the last known fix.
- **Motion-Gated Power Saving:** An SW-420 vibration sensor wakes the ESP32 from deep sleep on movement (1 Hz GNSS polling) and drops polling to 0.05 Hz (every 20 s) when idle, cutting average current draw by about **84%**.
- **Solar Energy Harvesting:** A 5 V monocrystalline solar panel recharges a 3S Li-ion (3×18650) battery pack via a step-up DC-DC charger.

*Note: All tests were carried out on the campus of Jain (Deemed-to-be University), Bengaluru; none involved live animals.*

---

## System Architecture

```text
[Collar Node] ──(ESP-NOW, 2.4 GHz)──► [Edge Base Station] ──(USB Serial, 9600 baud)──► [WildTrack Dashboard]
  ESP32, GNSS,                           ESP32, 16x2 LCD,                                Python Flask + Leaflet
  SW-420, SIM800C,                       Active Piezo Buzzer                             (Live Map & Telemetry)
  Solar + 3S Li-ion
        │
        └──(SMS Fallback after N misses)──► [Cellular Network (GSM)] ──► [Warden's Mobile Phone]
