# WildTrack — Wildlife Tracking Flask Application

A Flask + SQLite web application for a GPS-based wildlife tracking prototype.

## Features

- Project home page and responsive UI
- User registration, login and logout
- SQLite database with hashed passwords
- Live serial telemetry reader (pyserial)
- Live values for GPS, movement, geofencing, voltage and battery percentage
- Live Leaflet map for device GPS points
- Browser geolocation fallback shown as a separate marker
- Historical tracking sessions and Folium route maps
- CSV export for each session

## Serial data format

The application expects this order:

```text
latitude,longitude,movement,geofencing,voltage,battery_percentage
```

Example:

```text
0.000000,0.000000,1,0,11.95,86
```

The parser accepts either six fields or a trailing comma (seven split tokens). It strips CR/LF and ignores malformed lines.

### Values displayed

| Field | Values | Meaning |
|---|---|---|
| Latitude / longitude | `0,0` | Device GPS fix unavailable |
| Movement | `0` / `1` | Idle / Movement detected |
| Geofencing | `0` / `2` / `3` | Not initialized / Outside / Inside |
| Voltage | e.g. `11.95` | Battery voltage |
| Battery percentage | `0–100` | Percentage sent by device |

**Important GPS fallback behaviour:** if the device reports `0,0`, the browser may request the computer/phone's location after the user clicks **Use browser location**. This is labelled *Browser location only* and is not treated as the animal's GPS position. It is not saved as an animal tracking point. Browser geolocation generally requires HTTPS or `localhost`.

## Setup — Windows

1. Install Python 3.10 or newer.
2. Connect the ESP32/receiver to USB. Close Arduino Serial Monitor and any other program using the same COM port.
3. Open this folder in Command Prompt.
4. Run:

   ```bat
   run_windows.bat
   ```

5. If your board uses another port, edit `SERIAL_PORT` in `run_windows.bat` or set it before running:

   ```bat
   set SERIAL_PORT=COM5
   python app.py
   ```

6. Open `http://127.0.0.1:5000`.
7. Register, sign in, open **Live Monitor**, then click **Start tracking**.

## Setup — Linux

```bash
chmod +x run_linux.sh
./run_linux.sh
```

Change `/dev/ttyUSB0` to your actual port (often `/dev/ttyACM0`). Your user may need permission to access the serial device (for example, membership in the `dialout` group). Log out and back in after changing group membership.

## Manual setup

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Set serial port and start:

```bash
# Windows
set SERIAL_PORT=COM3
set BAUD_RATE=9600
python app.py
```

```bash
# Linux/macOS
export SERIAL_PORT=/dev/ttyUSB0
export BAUD_RATE=9600
python app.py
```

## How tracking history works

- Sign in and click **Start tracking** to create a database session.
- Valid serial samples are saved while that session is active.
- Click **Stop session** to close it.
- The dashboard lists the signed-in user's sessions.
- **View map** opens a Folium map with valid device GPS coordinates only.
- **CSV** exports the raw tracking measurements.

The serial port is a shared physical resource for one running Flask process. This starter implementation allows one active tracking session at a time on that device. Run one Flask process only; do not use multiple WSGI workers with the built-in serial thread.

## Important implementation notes

- The serial reader starts in a background daemon thread and reconnects every 3 seconds if the port is unavailable.
- The Flask development server is started with `use_reloader=False` to avoid starting duplicate serial-reader threads.
- The SQLite file `wildlife_tracking.db` is created automatically.
- Passwords are stored as Werkzeug password hashes, never as plain text.
- For deployment beyond a local prototype, set a strong `SECRET_KEY`, use HTTPS, add CSRF protection and use a production deployment design for the serial reader.
- Leaflet/OpenStreetMap tiles and Google Fonts are loaded from the internet.

## Project structure

```text
wildlife_tracking_flask/
├── app.py
├── requirements.txt
├── .env.example
├── README.md
├── run_windows.bat
├── run_linux.sh
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── auth.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── live.html
│   ├── tracking_map.html
│   └── 404.html
└── static/
    ├── css/style.css
    └── js/live.js
```
