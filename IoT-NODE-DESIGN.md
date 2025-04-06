# OVERVIEW
This section documents the complete hardware design of our ESP8266-based HVAC IoT node, which integrates Temperature/Humidity sensing and Motion detection via MQTT.
### COMPONENTS USED:
1. ESP8266 (NodeMCU)

2. DHT11 Sensor (Temperature & Humidity)

3. HC-SR04 Ultrasonic Sensor (Motion detection via distance)

4. Breadboard, jumper wires

## 1. BREADBOARD VIEW
Fritzing design for each IoT node with all sensors and actuators wired to the ESP8266.
<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1JjWgZc1-vD6pQ8L4SVMYeu17aNl8Tjsf" width="600"/>
</p>

## 2. SCHEMATIC VIEW
Logical diagram representing the electrical connections between the ESP8266 and the sensors.
<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1E0WsZnR1CBkx8WK1nzrg7pFqqVlji7KV" width="600"/>
</p>

## 3. PCB VIEW
Printed Circuit Board view of the node, ready for production. Auto-routing was used to optimize trace placement.
<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1ydmuI9yl-F5xUbhNhmLKyV9zGhdcebAn" width="600"/>
</p>