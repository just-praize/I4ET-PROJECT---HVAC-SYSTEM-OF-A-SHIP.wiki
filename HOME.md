**Welcome to the I4ET-PROJECT---HVAC-SYSTEM-OF-A-SHIP wiki!**

## **GROUP MEMBERS**
* OJOR Praise Chidera
* DHAYALAN Hari
* KACI Wassim

## **📝 BRIEF DESCRIPTION OF PROJECT**
The goal is to design and implement an intelligent, cloud-connected HVAC (Heating, Ventilation, and Air Conditioning) system for ship compartments. Built around an ESP8266 NodeMCU, it monitors temperature, humidity, occupancy, and CO₂ levels to optimize comfort, safety, and energy efficiency. Data and alerts are published to an MQTT broker for real-time remote monitoring and historical logging.

## **🛠️ BREAKDOWN OF SYSTEM**
This system controls a compartment’s climate by:

1. **MEASURING**
   - **Temperature** & **Humidity** (DHT11)
   - **Occupancy** (HC-SR04 ultrasonic)
   - **CO₂ levels** (MQ-series gas sensor)
   - **Real Time** (DS3231 RTC)

2. **DECIDING** (onboard logic)
   - Keep **T < 25 °C** & **RH < 65 %**
   - If **T > 25 °C** & **RH > 65 %** → **AC + Fan**
   - If **T < 16 °C** & **RH < 45 %** → **Heater**
   - If **T > 25 °C** & **RH < 45 %** → **AC**
   - If **T < 16 °C** & **RH > 65 %** → **Heater + Fan**
   - Else → **Fan only**
   - If occupied & **CO₂ > 600 ppm** → **Buzzer + CO₂ LED**

3. **ACTUATING**
   - **Relays** to switch AC, Heater, and Fan
   - **RGB LEDs** for visual status (Blue = AC, Red = Heater, Green = Fan)
   - **Red LED + Buzzer** for high CO₂ alerts

4. **PUBLISHING**
   - Periodically (every 5 s) publishes JSON to MQTT
   - Includes timestamp, sensor readings, occupancy, actuator states, and CO₂ alerts

## ✨ FEATURES

- **Autonomous Decision Making**  
  All control logic runs on the ESP8266 — No external controller needed.

- **Cloud Connectivity**  
  Wi-Fi + MQTT for remote monitoring, data logging, and alerting.

- **Occupancy-Aware CO₂ Alerts**  
  Only checks CO₂ when people are present → reduces false alarms.

- **Real-Time Clock (RTC)**  
  Timestamped data for accurate historical records.


## **📋 REQUIRED SENSORS AND ACTUATORS**
1. DHT11 Temperature & Humidity Sensor
2. HC-SR04 Ultrasonic Sensor          
3. MQ-135 (or MQ-7) Gas Sensor       
4. DS3231 RTC Module  
5. LEDs (Blue, Green, Red)          
6. Buzzer
7. Push Button
