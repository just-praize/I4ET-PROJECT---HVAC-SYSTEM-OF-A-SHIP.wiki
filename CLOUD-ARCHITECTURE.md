# 🚢🌬️ I4ET SMART SHIP HVAC CLOUD ARCHITECTURE 🌬️🚢
This architecture demonstrates a Cloud Computing-based IoT system designed for HVAC monitoring and control using FlowFuse, Node-RED, and MQTT communication. The system integrates IoT sensors to collect environmental data and presents it in a cloud-hosted dashboard for visualization and decision-making. It also supports integration with third-party services for expanded functionality.

<div align="center">
  <img src="https://drive.google.com/uc?export=view&id=1chjOizxByzkfe3Wx1W3Zu8yR6D8_OjHM" alt="Cloud Architecture"/>
</div>

## 🏗️ ARCHITECTURE LAYERS

| Layer               | Components                                            | Description                                                                                                          |
|---------------------|-------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **1. 🛰️ IoT Devices**       | • 🌡️ Temp Sensor<br>• 💧 Humidity Sensor<br>• 🔊 Ultrasound Sensor<br>• ⛽️ Gas Sensor<br>• ⏰  RTC Module  | Physical sensors installed on the ship collect environmental and motion data and publish via MQTT.                   |
| **2. 🔗 Communication**     | • 🌀 MQTT Broker<br>• 🌐 Internet | MQTT handles lightweight publish/subscribe messaging between devices and our cloud.                                             |
| **3. ☁️ Cloud Platform**    | • 🚀 FlowFuse<br>• 🛠️ Node-RED Runtime        | FlowFuse provides the cloud infrastructure for deploying and managing Node-RED instances. It simplifies the deployment of flows and dashboards in the cloud. |
| **4. 📊 Application (Dashboard)** | • 📈 Node-RED Dashboard<br>• 🌡️ Gauges, 💡 LEDs, 🔤 Text | A responsive web UI that visualizes live readings and system status, accessible from any browser.           |
| **5. 🌐 Third-Party Services**   | • ☁️ Mosquitto | This layer enhances the system by providing additional services or data sources. 

## 🚀 HOW IT WORKS
1. **Data Acquisition**  
   - Sensors measure temperature, humidity, occupancy, and CO2 level 
   - ESP8266 firmware publishes JSON payloads via MQTT.
2. **Message Transport**  
   - MQTT Broker (test.mosquitto) routes messages to subscribers.
3. **Cloud Processing**  
   - Node-RED subscribes to sensor topics.  
   - A **Function** node splits the JSON into separate streams for gauges, LEDs, and alerts.
4. **Visualization & Control**  
   - Node-RED Dashboard widgets display live readings.  
   - Operators can view current status (occupied, CO₂ alert, AC/fan/heater state).
5. **Extended Services**  
   - **Mosquitto** provides a public server used for prototyping publish/subscribe messaging.

## 📝 SUMMARY
This modular, cloud-native design leverages managed services (FlowFuse, MQTT, etc.) for scalability and reliability.  By visualizing live data, you get a full-featured smart HVAC system ready for maritime deployment ⛵️🌊.
 