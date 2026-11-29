# 🌿 SEMS — Smart Environmental Monitoring System

[![Version](https://img.shields.io/badge/version-1.0%20(Beta)-10b981?style=flat-square)](https://github.com/Sharman-MK)
[![Hardware](https://img.shields.io/badge/MCU-ESP32--WROOM--32-38bdf8?style=flat-square)](https://www.espressif.com/)
[![3D Engine](https://img.shields.io/badge/3D%20Model-Three.js-f59e0b?style=flat-square)](https://threejs.org/)
[![Telegram Bot](https://img.shields.io/badge/Telegram-@SemibotSys__Bot-2AABEE?style=flat-square)](https://t.me/SemibotSys_Bot)

An interactive **IoT Digital Twin, 3D Hardware Prototype & Live Environmental Monitoring Dashboard** powered by **ESP32-WROOM-32**, **DHT22**, **MQ-135**, a **128×64 I²C OLED Display**, an **Active Piezo Buzzer**, and real-time **Telegram Bot** alerts.

Designed for construction site safety, industrial facilities, laboratories, and smart infrastructure monitoring.

---

## ✨ Key Features

### 1. Interactive HD 2-Layer PCB Simulation (`System & Dashboard`)
* **Jarvis-Style PCB Portal:** Interactive circuit-door boot screen with synthesized Web Audio startup chimes.
* **Clickable Hardware Modules:** Inspect and manipulate **DHT22**, **MQ-135**, **OLED 128×64**, **ESP32 DevKit (30-Pin)**, and the **Active Buzzer** directly on a zero-crossing animated PCB trace diagram.
* **Exact U8g2 OLED Rendering:** Pixel-accurate HTML5 Canvas simulation of `drawHomeScreen()` from `SEMS_ESP32.ino` (including custom 16×16 XBM temperature and radiation/gas icons).
* **Synthesized GPIO 32 Piezo Buzzer:** Real-time Web Audio API alarm cadence (`tone(BUZZER_PIN, BUZZER_FREQ)`) with acoustic wave animations whenever temperature or gas thresholds are breached.

### 2. Interactive 3D Enclosure Model (`Final: Product`)
* **Real-Time WebGL 3D Hardware Unit:** Built with **Three.js**, featuring a brushed-aluminum CNC enclosure, top-mounted cream DHT22 & stainless-steel mesh MQ-135 sensors, side louver vents, and an underglow status LED bar.
* **Mechanical Exploded View & Assembly Animation:** Drag to orbit 360°, switch camera presets (`3/4 Hero`, `Front`, `Side Vents`, `Top Sensors`), scrub the **Assembly Layer Split** slider (`0%–100%`), or run **Animate Build** to inspect the internal 4-layer ESP32 mainboard and brass standoffs.
* **Live Screen & LED Sync:** The 3D unit's front OLED screen, bottom LED bar, and internal PCB status LED update live with your simulation telemetry.

### 3. Real-Time Telemetry Dashboard & Reporting
* **Color-Coded Semicircular Gauges & Status Cards:** Dynamic severity states (`Normal / Warm / Hot` for Temperature; `Good / Moderate / Poor / Hazardous` for Air Quality) plus calculated Dew Point and Comfort metrics.
* **Live Chart.js Graphs:** Real-time Temperature, Relative Humidity, and Gas Concentration (`ppm` vs threshold limit) trend lines.
* **Environment Threshold Profiles:** One-click presets for **Construction** ($35^\circ\text{C}$ / $1500\text{ ppm}$), **Factory** ($33^\circ\text{C}$ / $1200\text{ ppm}$), **Warehouse** ($30^\circ\text{C}$ / $900\text{ ppm}$), and **Laboratory** ($25^\circ\text{C}$ / $600\text{ ppm}$).
* **Visual Telemetry Report Export:** Generates a standalone, print-ready `SEMS_Telemetry_Report.html` containing embedded chart snapshots and timestamped sensor logs.

### 4. Two-Way Telegram Bot Integration (`@SemibotSys_Bot`)
* **Built-In Bot Console & Live API Push:** Auto-detect your Telegram Chat ID after sending `/start` to `@SemibotSys_Bot` to receive real-time threshold alerts directly on your phone.
* **Remote Bot Commands:**
  * `/status` — Fetch live Temperature, Humidity, Gas PPM, and raw ADC readings.
  * `/limits` — View current Temperature and Gas alarm thresholds.
  * `/setlimit t80 g500` — Remotely update temperature ($^\circ\text{C}$) and gas ($\text{ppm}$) limits in real time.

### 5. Editable ESP32 Firmware & Virtual Flashing (`Code: Page`)
* Edit `WIFI_SSID`, `WIFI_PASSWORD`, `BOT_TOKEN`, `OLED_TITLE`, `BUZZER_FREQ`, thresholds, or loop delay directly in the browser.
* Click **Upload to ESP32 Sim** to validate syntax, simulate `arduino-cli` + `esptool.py` flashing, and hot-reload changes into the running simulation—or click **Download .ino** to flash physical hardware.

---

## 🔌 ESP32 Hardware Pinout (`SEMS_ESP32.ino`)

| Component | Pin / Interface | ESP32 GPIO | Notes |
| :--- | :--- | :--- | :--- |
| **DHT22 Sensor** | `DATA` | **GPIO 26** | Digital temperature ($^\circ\text{C}$) & humidity ($\%\text{ RH}$) |
| **MQ-135 Gas Sensor** | `AO` (Analog Out) | **GPIO 36 (`VP`)** | 12-bit ADC (`0–4095`) converted via $R_s / R_0$ curve to $\text{ppm}$ |
| **Active Piezo Buzzer** | `+` Signal | **GPIO 32** | PWM `tone()` alert on threshold breach |
| **SSD1306 OLED (128×64)** | `SDA` / `SCL` | **GPIO 21** / **GPIO 22** | Hardware I²C (`U8g2lib`) |

---

## 🚀 Getting Started

### Run the Web Simulation Locally
No build tools or package installations are required—the entire simulator runs as a self-contained single-page application:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Sharman-MK/SEMS.git
   cd SEMS
   ```
2. **Open in browser:**
   * Double-click `index.html`, **or** serve it with VS Code Live Server / Python:
     ```bash
     python -m http.server 8080
     ```
   * Visit `http://localhost:8080` and click the central **SEMS Core Logo** to unlock the simulation.

> **Note:** Make sure the `Assets/MVK Electronics.png` file is kept in the `Assets/` directory if you want the footer brand logo to render properly, and ensure an active internet connection for CDN libraries (Tailwind CSS, Chart.js, Lucide Icons, Three.js) and live Telegram Bot API sync.

### Flash to Physical ESP32 Hardware
1. Open the **2. Code: Page** tab inside the web app.
2. Enter your Wi-Fi credentials and Telegram Bot Token, then click **Download .ino**.
3. Open `SEMS_ESP32.ino` in **Arduino IDE**, install the required libraries (`U8g2`, `DHT sensor library`, `UniversalTelegramBot`), select **ESP32 Dev Module**, and upload.

---

## 🛠️ Tech Stack

* **Frontend & Styling:** HTML5, Tailwind CSS, Plus Jakarta Sans & JetBrains Mono
* **3D Rendering & Visualization:** Three.js (WebGL), Chart.js, HTML5 2D Canvas, SVG PCB Animations
* **Audio Synthesis:** Native Web Audio API (Dual-Oscillator Piezo & Boot Chime Synth)
* **Embedded Firmware:** C++ / Arduino Framework for ESP32 (`WiFiClientSecure`, `UniversalTelegramBot`, `U8g2lib`, `DHT`)

---

## 👨‍💻 Author

**Developed by Sharman** — *Founder of MVK*  
GitHub: [@Sharman-MK](https://github.com/Sharman-MK)
