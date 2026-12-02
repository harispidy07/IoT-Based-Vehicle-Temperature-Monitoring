# IoT-Based Vehicle Temperature Monitoring Using KiwisIoT

## Project Overview

This project demonstrates an IoT-based vehicle temperature monitoring system using the NodeMCU ESP8266 and KiwisIoT platform. It helps monitor temperature conditions inside a vehicle and sends sensor readings to an online dashboard for remote observation.

The ESP8266 collects temperature data from the connected sensor, processes the readings, and transmits the information to KiwisIoT through Wi-Fi.

## Hardware Components

- NodeMCU ESP8266
- Temperature sensor
- Jumper wires
- USB Power supply

## Software Requirements

- Arduino IDE
- ESP8266 Board Package
- Required Temperature Sensor Library
- KiwisIoT Arduino Library
- KiwisIoT Dashboard

## Circuit Connections

Connect the temperature sensor to the NodeMCU ESP8266 according to the hardware configuration used in the project.

## Working Principle

The temperature sensor continuously measures the temperature inside the monitored vehicle environment. The NodeMCU ESP8266 reads the sensor values, processes the data, and sends the temperature readings to the KiwisIoT platform through Wi-Fi.

The online dashboard displays the collected temperature information, allowing users to remotely observe vehicle temperature conditions.

## KiwisIoT Dashboard

- Monitor vehicle temperature remotely.
- View updated temperature readings.
- Visualize temperature data through dashboard widgets.
- Observe changes in vehicle environmental conditions.
- Access monitoring information online.

## Configuration

Update your Wi-Fi credentials and KiwisIoT Topic ID in the Arduino program.

```cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* pass = "YOUR_WIFI_PASSWORD";
const char* topic = "YOUR_TOPIC_ID";
```

## Applications

- Car interior temperature monitoring
- Commercial vehicle monitoring
- Vehicle cabin environment monitoring
- Fleet management systems
- Temperature-sensitive vehicle storage
- Smart transportation systems

## Project Reference

**Hackster.io Project:**
[IoT-Based Vehicle Temperature Monitoring](https://www.hackster.io/harispidy07/iot-based-vehicle-temperature-monitoring-e2c45e)

**KiwisIoT Platform:**
[https://kiwisiot.in/](https://kiwisiot.in/)

**KiwisIoT GitHub Repository:**
[https://github.com/Kiwistron/KiwisIoT-Projects](https://github.com/Kiwistron/KiwisIoT-Projects)

## Author

**Hariprasath S**

GitHub: [https://github.com/harispidy07](https://github.com/harispidy07)

---

_Making vehicle temperature monitoring smarter with IoT technology._
