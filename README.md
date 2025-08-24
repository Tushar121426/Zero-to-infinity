# Smart Textile — Temp & Humidity Dashboard

This project is a **web-based frontend** for an ESP32-powered smart textile system.  
It allows you to monitor fabric sensor readings (DS18B20 & DHT22), control a Peltier module via relay, manage auto thresholds, and view/export stored weather data.

---

## 🚀 Features

- **Dashboard Overview**
  - Displays current temperature, humidity, and relay status.
- **Monitoring**
  - Real-time readings from DS18B20 (temperature) and DHT22 (temperature + humidity).
  - Line chart history (powered by Chart.js).
- **Control Panel**
  - Manual relay control for the Peltier module.
  - Auto-control thresholds (temperature & humidity).
  - Save thresholds to device or use client-side fallback.
- **Weather Data Center**
  - Refresh and view stored data.
  - Export readings as CSV.
- **Mock Mode**
  - If no ESP32 backend is configured, demo data is generated locally.

---

## 📂 Project Structure
---

## ⚙️ Setup Instructions

1. **Clone or download** this repository.
2. Open `index.html` in any modern browser.  
   - By default, it runs in **mock mode** (randomized readings).
3. To connect with your ESP32 server:
   - Open `app.js` (at the top) and set your ESP32 API URL:
     ```js
     const API_URL = "http://<ESP32-IP-ADDRESS>";
     ```
   - Example:
     ```js
     const API_URL = "http://192.168.1.50";
     ```
4. Ensure your ESP32 backend serves endpoints:
   - `GET /readings` → `{timestamp, ds18b20, dhtTemp, dhtHum, relay, history}`
   - `POST /relay` → `{relay:true/false}`
   - `POST /thresholds` → `{temp:<number>, hum:<number>}`
   - `GET /stored` → `[ {timestamp, ds18b20, dhtTemp, dhtHum}, ... ]`
   - `GET /export` → CSV response

---

## 📊 Example UI

- **Home Page:** Current sensor readings and relay status.  
- **Monitoring:** Line chart with live updates every 5 seconds.  
- **Control:** Manual relay buttons & threshold-based auto control.  
- **Data Center:** Stored data viewer + CSV export.

---

## 🛠️ Technologies Used

- **Frontend:** HTML, CSS, JavaScript (Vanilla)
- **Charts:** [Chart.js](https://www.chartjs.org/)
- **Device Backend:** ESP32 with sensor integration (DS18B20, DHT22, Relay module)

---

## 📱 Mobile Friendly

- Responsive design using CSS flexbox.
- Works well on phones, tablets, and desktops.

---

## 📌 Notes

- If no `API_URL` is provided, the app runs in **demo/mock mode** with fake sensor data.
- Polls the ESP32 backend every **5 seconds** for new data.
- Auto-updates the data center every **60 seconds**.

---

## 🧑‍💻 Author

**Smart Textile Project — ESP32 + Web UI**  
Created for monitoring and controlling smart fabric environments.
