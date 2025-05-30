<div align="center">
  <h1> Welcome to our I4ET-PROJECT Wiki: HVAC System of a Ship 🚢</h1>
</div>

---

## 👩‍💻 **GROUP MEMBERS**
- **OJOR Praise Chidera**  
- **DHAYALAN Hari**  
- **KACI Wassim**

---

## 📝 **PROJECT OVERVIEW**
An **intelligent**, **cloud-connected** HVAC system for ship compartments—built around an **ESP8266 NodeMCU**—that monitors 🌡️ temperature, 💧 humidity, 🚶 occupancy, and 🦠 CO₂ levels to optimize comfort and safety.
Data is published via MQTT for real-time remote monitoring, alerts, and historical logging.

---

## 🛠️ **SYSTEM BREAKDOWN**

| STEP            | WHAT HAPPENS                                                                                                                    |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------|
| **1. MEASURING**   | 🌡️💧DHT11 Temperature and Humidity, 🔊 HC-SR04 occupancy, ⛽️ MQ-7 CO₂, ⏰ DS1307 RTC → sensors read every 5 seconds                                  |
| **2. DECIDING**    | 🤖 Onboard logic applies comfort & safety rules (e.g. T > 25°C & RH > 65% → AC + Fan; T < 16°C & RH < 45% → Heater; if occupied & CO₂ > 900 ppm → alarm) |
| **3. ACTUATING**   | 💡 LEDs indicate AC (🟡), heater (🔴), fan (🟢); 🔊 buzzer & red LED for high CO₂ alerts      |
| **4. PUBLISHING**  | 📤 Every 5 seconds, publish JSON (timestamp, readings, occupancy, actuator states, alerts) to MQTT topic .            |

---

## ✨ **KEY FEATURES**
- **🛡️ Autonomous Control**  
  All decision-making runs on the ESP8266—no external controller needed.
- **☁️ Cloud Connectivity**  
  Wi-Fi + MQTT enable live dashboards, alerts & long-term logging.
- **🚶 Occupancy-Aware CO₂ Alerts**  
  CO₂ checks only when people are present to reduce false alarms.
- **⏰ Real-Time Clock**  
  DS1307 RTC ensures accurate, timestamped data.

---

## 📋 **SENSORS AND ACTUATORS**
| DEVICE                                                     |PURPOSE                                 |
|-------------------------------------------------------------|------------------------------------------|
| 🌡️ DHT11 (Temperature & Humidity)                           | Measure temp & relative humidity         |
| 🔊 HC-SR04 Ultrasonic                                       | Detect presence & occupancy              |
| ⛽️ MQ-7 Gas Sensor                              | Monitor CO₂ levels                       |
| ⏰ DS1307 RTC Module                                         | Provide accurate timestamps              |
| 💡 RGB LEDs (🟡 AC, 🔴 Heater, 🟢 Fan)                        | Visual status indicators                 |
| 🔊 Buzzer + 🔴 LED                                           | Audible & visual alerts for high CO₂     |

---

## 📹 Demo Videos

Below are high-speed overviews so you can see the system come together—and then in action.

1. **Coupling the HVAC System (Time-lapse)**  
   A sped-up walkthrough of how components are assembled and wired.  
   ▶️ [Watch “Coupling the HVAC System”](https://drive.google.com/file/d/1R4oS7PwM0I7sic05TdVitCIvKSrlO42C/preview)

2. **HVAC System in Operation (Time-lapse)**  
   Quick demo of live sensor readings, CO₂ alerts, and MQTT monitoring.  
   ▶️ [Watch “HVAC System in Operation”](https://drive.google.com/file/d/1WJj5vikU7LPZEp8zgA-iuqhJkx37_k3S/preview)

---

<div align="center">
  <em>No switches. No overthinking. Just smart air. ⛴️🌊</em>
</div>
