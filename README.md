# 🐾 IoT-Based Smart Animal Tracking and Geofencing System

### Using GPS, GSM, ESP32 and ESP-NOW Technology

An IoT-based smart animal tracking system designed to monitor animal movement, detect geofence boundary violations, and provide real-time alerts using wireless communication.

## 📌 Project Overview

Human–wildlife conflict and livestock straying are major challenges in areas near forests and agricultural land.

This project presents a low-cost, solar-assisted animal tracking collar that combines GPS, ESP32, ESP-NOW and GSM technologies to monitor animal locations and detect when an animal crosses a predefined geographical boundary.

The system uses ESP-NOW as its primary communication method and GSM (SIM800C) as a backup alert mechanism when the base station becomes unreachable.

A web-based monitoring dashboard called **WildTrack** displays location information, movement status, geofence alerts and battery information.

## 🎯 Objectives

- Track animal locations using GPS/GNSS technology.
- Detect geofence boundary violations automatically.
- Provide immediate alerts using a buzzer.
- Transmit tracking information using ESP-NOW.
- Send SMS alerts using GSM when the primary connection fails.
- Reduce power consumption through motion-based GPS polling.
- Extend battery life using solar energy harvesting.
- Monitor animal tracking information through a web dashboard.

## 🏗️ System Architecture

The system consists of three major components:

1. **Collar Transmitter Node:** Collects GPS coordinates, detects movement and checks geofence boundaries.
2. **Edge Receiver Base Station:** Receives ESP-NOW packets, displays alerts on an LCD and activates a buzzer.
3. **WildTrack Dashboard:** Displays animal location, movement status, battery information and geofence alerts.

### Communication Architecture

```mermaid
flowchart TD
    A[GPS / GNSS Module] --> B[ESP32 Collar Node]
    C[SW-420 Motion Sensor] --> B
    D[3S Li-ion Battery + Solar] --> B
    B --> E[Geofence Detection]
    E --> F[ESP-NOW Communication]
    F --> G[ESP32 Base Station]
    G --> H[16x2 LCD]
    G --> I[Buzzer Alert]
    G --> J[WildTrack Dashboard]
    B --> K[SIM800C GSM]
    K --> L[SMS Backup Alert]
```

## 🔧 Hardware Components

| Component | Purpose |
|---|---|
| ESP32-WROOM-32 | Main microcontroller |
| Quectel GNSS Module | GPS/GNSS location tracking |
| SIM800C GSM Module | SMS backup alerts |
| SW-420 Vibration Sensor | Motion detection |
| LM393 Comparator | Motion sensor signal conditioning |
| 3 × 18650 Li-ion Cells | Battery power supply |
| 5V Solar Panel | Solar energy harvesting |
| DC-DC Step-up Charger | Solar charging stage |
| Buck Converter | Voltage regulation |
| ESP32 Base Station | Wireless packet reception |
| 16×2 I2C LCD | Status and location display |
| Active Piezo Buzzer | Boundary violation warning |

## 💻 Software and Technologies

- **Embedded C / C++** – ESP32 firmware development.
- **Arduino / ESP32 Environment** – Microcontroller programming.
- **GPS / GNSS** – Location acquisition.
- **ESP-NOW** – Wireless communication.
- **GSM / SIM800C AT Commands** – SMS communication.
- **Python** – Dashboard and serial data processing.
- **Flask** – Web application framework.
- **Leaflet** – Map visualization.
- **UART** – Serial communication.
- **Geofencing Algorithms** – Haversine formula and ray-casting algorithm.

## ⚙️ Working Principle

### 1. Location Tracking

The Quectel GNSS module receives satellite signals and provides latitude, longitude, speed and location validity information to the ESP32.

### 2. Motion Detection

The SW-420 vibration sensor detects movement.

- When movement is detected, GPS updates occur at 1 Hz.
- When the animal is inactive, GPS updates reduce to one fix every 20 seconds.
- The ESP32 sleeps between fixes to reduce power consumption.

### 3. Geofence Detection

The ESP32 checks whether the animal is inside or outside the predefined geographical boundary.

Two algorithms are used:

- **Haversine Formula:** Calculates the geographical distance between two GPS coordinates for circular geofences.
- **Ray-Casting Algorithm:** Determines whether a GPS position is inside or outside a polygon-shaped geofence.

### 4. ESP-NOW Communication

The collar transmits GPS coordinates, speed, movement status, geofence status and battery voltage to the nearby ESP32 base station.

ESP-NOW provides fast, connectionless communication without requiring a Wi-Fi router.

### 5. Alert System

When an animal crosses the predefined boundary:

- The collar identifies the geofence violation.
- The base station receives the alert packet.
- The LCD displays the status.
- The buzzer activates to warn nearby personnel.

If ESP-NOW communication fails repeatedly, the SIM800C GSM module sends an SMS alert containing the last available GPS location.

### 6. WildTrack Dashboard

The Python Flask-based dashboard receives serial data from the base station and displays:

- GPS coordinates and location.
- Animal movement status.
- Geofence status.
- Battery voltage and percentage.
- Serial communication status.

## 📊 Experimental Results

The prototype was tested on the Jain (Deemed-to-be University) campus in Bengaluru.

| Parameter | Measured Result |
|---|---|
| ESP-NOW packet delivery | Above 98% up to 160 m |
| ESP-NOW latency | 3.2 ms |
| Wi-Fi TCP latency | 48.5 ms |
| GSM latency | 1920 ms |
| Mean breach-to-buzzer time | 412 ms |
| SMS backup alert time | 4.8 seconds |
| GNSS error (open ground) | 1.4 ± 0.3 m |
| GNSS error (dense foliage) | 3.8 ± 0.9 m |
| Power consumption reduction | Approximately 84% |

**Important:** These are prototype and campus-testing results. No live animals were involved in the experiments.

## 🔋 Power Management

The collar uses three 18650 Li-ion cells connected in series, providing an 11.1V nominal battery pack.

A 5V solar panel assists in recharging the battery through a DC-DC charging stage.

Motion-based GPS polling reduces unnecessary power consumption.

The measured resting current was approximately 3.4 mA compared with approximately 21 mA during continuous 1 Hz tracking.

## 🌟 Key Features

- GPS-based animal location monitoring.
- Circular and polygon geofencing.
- ESP-NOW wireless communication.
- GSM-based backup SMS alerts.
- Motion-triggered GPS tracking.
- Solar-assisted battery charging.
- LCD and buzzer-based local alerts.
- Flask and Leaflet-based monitoring dashboard.
- Low-power operation.

## ⚠️ Limitations

- Testing was performed on campus rather than with live animals.
- ESP-NOW communication depends on the availability of a nearby base station.
- SIM800C relies on 2G network availability.
- Solar charging performance depends on sunlight and panel orientation.
- Animal comfort, collar weight and long-term durability require further testing.
- Battery voltage mapping requires calibration for accurate battery percentage.

## 🚀 Future Enhancements

- Integration of LTE-M or NB-IoT communication.
- Cloud-based remote monitoring.
- ESP-MESH for extended communication coverage.
- Improved battery management and protection circuitry.
- IP68 waterproof enclosure.
- TinyML-based animal activity and distress detection.
- Real-world livestock and wildlife testing.
- Secure wireless communication.

## 📁 Project Structure

```text
Smart-Animal-Tracking/
│
├── README.md
│
├── docs/
│   ├── IEEE_Paper.pdf
│   └── architecture/
│
├── hardware/
│   ├── circuit_diagrams/
│   └── prototype_images/
│
├── firmware/
│   ├── collar_node/
│   └── base_station/
│
├── dashboard/
│   └── WildTrack/
│
└── results/
    └── experimental_results/
```

*Note: This is a suggested repository organization. Add the corresponding source files and folders as they become available.*

## 👨‍💻 Project Team

**Department of Electronics and Communication Engineering**

Jain (Deemed-to-be University), Bengaluru, Karnataka, India.

- Palani Kumar Reddy
- Madde Pavan
- Jayanth K C

**Faculty Guide:** Dr. Hari Krishna Moorthy

## 📚 Research Publication

**Paper Title:** Design and Development of an IoT-Based Smart Animal Tracking and Geofencing System Using GPS, GSM and ESP-NOW Technology.

**Research Area:** Internet of Things (IoT), Embedded Systems, Wireless Communication and Animal Tracking.

## 📜 License

This project is intended for academic, educational and research purposes. Add an appropriate open-source license before permitting reuse or redistribution.

---

⭐ **If you find this project interesting, consider giving the repository a star!**
