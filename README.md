# 🌍 Earthquake & Disaster Detection System using AI and IoT

A real-time AI-powered earthquake detection and monitoring web application. The system collects seismic data from physical sensors (ESP32 + MPU6050), processes it through a machine learning pipeline, and triggers multi-channel alerts when earthquakes are detected — all visualized on a live dashboard.

---

## 🚀 Features

- 🌊 **Live Seismic Waveform** — Real-time P-wave and S-wave visualization
- 🧠 **AI Risk Classification** — 5 levels: Safe → Low → Moderate → High → Critical
- 📡 **6 Sensor Stations** — Across major fault lines
- 🚨 **Multi-Channel Alerts** — SMS, Email, Push, and Local Alarm
- 🔍 **AI Explainability** — SHAP values, CNN feature maps, Attention weights
- 🔌 **Real Hardware Support** — ESP32, Raspberry Pi, Arduino + MPU6050, SW-420
- ☁️ **Cloud Storage** — All events and alerts saved to Supabase in real time

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript + Vite |
| Styling | Tailwind CSS |
| Database | Supabase (PostgreSQL) |
| Hardware | ESP32 + MPU6050 + SW-420 |
| Icons | Lucide React |

---

## ⚙️ Installation & Setup

### Prerequisites
- [Node.js](https://nodejs.org) LTS
- [Supabase](https://supabase.com) account (free)

### 1. Clone the repository
```bash
git clone https://github.com/NIKHITHA-99/Earthquake-Disaster-Detection-System-using-AI-and-IoT-.git
cd Earthquake-Disaster-Detection-System-using-AI-and-IoT-/project
```

### 2. Install dependencies
```bash
npm install
```

### 3. Set up Supabase
1. Create a new project at [supabase.com](https://supabase.com)
2. Go to **SQL Editor** and run:
   ```
   supabase/migrations/20260413134126_earthquake_detection_system.sql
   ```
3. Go to **Settings → API Keys** and copy your URL and anon key

### 4. Create `.env` file
```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

### 5. Start the app
```bash
npm run dev
```
Open **http://localhost:5173** 🎉

---

## 🔌 Hardware Integration

### Components Required

| Component | Model | Purpose |
|---|---|---|
| Microcontroller | ESP32 | WiFi + data transmission |
| MEMS Accelerometer | MPU6050 | X, Y, Z axis vibration sensing |
| Vibration Sensor | SW-420 | Threshold-based vibration detection |
| Helper Controller | Arduino Uno | Additional sensor management |

### Wiring

#### MPU6050 → ESP32
| MPU6050 | ESP32 |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

#### SW-420 → ESP32
| SW-420 | ESP32 |
|---|---|
| VCC | 3.3V |
| GND | GND |
| DO | GPIO 34 |

### ESP32 Code
Upload this via Arduino IDE:

```cpp
#include <Wire.h>
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>

const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";
const char* supabaseUrl = "https://your-project.supabase.co";
const char* supabaseKey = "your-anon-key";

const int MPU = 0x68;
const int vibPin = 34;
float accX, accY, accZ;

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);
  Wire.beginTransmission(MPU);
  Wire.write(0x6B); Wire.write(0);
  Wire.endTransmission(true);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) { delay(500); }
  pinMode(vibPin, INPUT);
}

void readMPU6050() {
  Wire.beginTransmission(MPU);
  Wire.write(0x3B);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU, 6, true);
  accX = (Wire.read() << 8 | Wire.read()) / 16384.0;
  accY = (Wire.read() << 8 | Wire.read()) / 16384.0;
  accZ = (Wire.read() << 8 | Wire.read()) / 16384.0;
}

void sendToSupabase() {
  HTTPClient http;
  http.begin(String(supabaseUrl) + "/rest/v1/sensor_readings");
  http.addHeader("Content-Type", "application/json");
  http.addHeader("apikey", supabaseKey);
  http.addHeader("Authorization", String("Bearer ") + supabaseKey);
  StaticJsonDocument<200> doc;
  doc["station_id"] = "STATION-01";
  doc["x_axis"] = accX;
  doc["y_axis"] = accY;
  doc["z_axis"] = accZ;
  String body; serializeJson(doc, body);
  http.POST(body); http.end();
}

void loop() {
  readMPU6050();
  sendToSupabase();
  delay(1000);
}
```

### Connecting to the App
1. Upload code to ESP32 via Arduino IDE
2. Open app at `http://localhost:5173`
3. Go to **Settings** tab
4. Enter your ESP32's IP address
5. Click **"Connect Hardware"**

---

## 🚨 How Alert System Works

```
MPU6050 detects vibration (X, Y, Z spike)
        ↓
ESP32 sends data to Supabase via WiFi
        ↓
React app reads data in real time
        ↓
AI classifies risk level (0 → 4)
        ↓
If Moderate or above → Alerts triggered!
   📱 Push  📧 Email  💬 SMS  🔔 Alarm
```

---

## 🧠 AI Risk Levels

| Level | Status | Trigger |
|---|---|---|
| 0 | 🟢 Safe | No activity |
| 1 | 🟡 Low | Minor vibrations |
| 2 | 🟠 Moderate | Alerts triggered |
| 3 | 🔴 High | Significant earthquake |
| 4 | 🚨 Critical | Major earthquake |

---

## 🗄️ Database Tables

| Table | Description |
|---|---|
| `sensor_stations` | Sensor device info |
| `seismic_events` | Detected events with ML data |
| `alerts` | All alerts and statuses |
| `sensor_readings` | Raw X, Y, Z accelerometer data |

---

## 📜 Scripts

```bash
npm run dev       # Start development server
npm run build     # Build for production
npm run preview   # Preview production build
npm run lint      # Check for code errors
```

---

## 👩‍💻 Author

**Nikhitha** — [@NIKHITHA-99](https://github.com/NIKHITHA-99)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
