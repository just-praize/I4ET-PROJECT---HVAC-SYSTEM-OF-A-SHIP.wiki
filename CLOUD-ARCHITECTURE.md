## OVERVIEW
This architecture demonstrates a Cloud Computing-based IoT system designed for HVAC monitoring and control using FlowFuse, Node-RED, and MQTT communication. The system integrates IoT sensors to collect environmental data and presents it in a cloud-hosted dashboard for visualization and decision-making. It also supports integration with third-party services for expanded functionality.

<div align="center">
  <img src="https://drive.google.com/uc?export=download&id=1uM9hbEdH4V5kNathBQ29Fg2H1pMSqHmk" alt="Cloud Architecture" width="600"/>
</div>

## DESCRIPTION OF LAYERS
### 1. IoT Devices Layer
This is the data acquisition layer where physical IoT devices collect environmental data. It includes the following sensors:
* Temperature Sensor: Measures the ambient temperature in the monitored environment.
* Humidity Sensor: Measures relative humidity levels.
* Ultrasound Sensor: Measures distance, often used to detect motion or monitor fluid levels.

These devices send data via MQTT protocol to the communication layer.
### 2. Communication Layer
This layer transfers data collected by IoT devices to the cloud in real-time and consists of the following components:
* MQTT Broker: This acts as a lightweight messaging server that enables publish/subscribe communication between IoT devices and the cloud system. For this task, Mosquitto (test.mosquitto.org) was used.
* Internet: Provides the transport medium for MQTT messages from the IoT devices to the cloud.
### 3. Cloud Layer
This layer processes, manages, and visualizes incoming sensor data. It consists of the following components:
* Node-RED: A flow-based development tool for integrating data streams, processing sensor data, and triggering actions. It subscribes to the MQTT broker to collect sensor data in real-time.
* FlowFuse: Provides the cloud infrastructure for deploying and managing Node-RED instances. It simplifies the deployment of flows and dashboards in the cloud.
### 4. Application Layer (Dashboard & Visualization)
This layer provides users with a graphical interface to visualize sensor data and interact with the system. Consists of:
* Node-RED Dashboard (Dashboard 2.0): Displays real-time readings from the temperature, humidity, and ultrasound sensors.
* Widgets: Include gauges, charts, and text displays to offer intuitive monitoring of environmental conditions.
### 5. Third-Party Layer (Optional Integration Layer)
This layer enhances the system by providing additional services or data sources. 
* Mosquitto
* Google Cloud Services
 