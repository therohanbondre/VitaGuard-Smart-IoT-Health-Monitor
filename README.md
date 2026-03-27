# VitaGuard: Smart IoT Health Monitor

![circuit diagram](https://user-images.githubusercontent.com/84971685/235306615-afbf38ad-ce7c-4fb2-b8c5-8e77b4800ce4.png)

## Overview
The **VitaGuard: Smart IoT Health Monitor** is an advanced system giving medical equipment internet connectivity, capable of measuring critical health parameters—such as heartbeat, body temperature, blood pressure, ECG, and steps—of a connected patient. This system records, transmits, and alerts stakeholders in the event of an abrupt change in the patient’s health.

This project allows remote monitoring, meaning a patient can stay at home while doctors or health experts monitor their health from a different location. Based on real-time data, immediate preventative action can be taken during emergencies.

## Key Features
- **Real-Time Monitoring**: Tracks crucial health parameters (heart rate, body temperature, etc.) continuously.
- **Remote Access via ThingSpeak**: Utilizes the open-source ThingSpeak IoT platform to collect, analyze, and visualize data remotely.
- **Alerts & Notifications**: Designed to alert caregivers upon detecting abnormal readings.
- **Data Visualization**: Charts and graphs representing health patterns for easy tracking over time.

## How It Works
The system integrates various sensors to an ESP8266/ESP32 Wi-Fi module, which transmits data to a ThingSpeak channel. The data collected from sensors (e.g., Pulse Sensor, DS18B20 Temperature Sensor) is sent securely to the cloud. Wearables or dedicated health tracking units can communicate through this framework to provide a personalized health assessment.

## Technologies & Components
- **Hardware Controller**: Arduino and ESP module
- **Sensors**: Pulse Sensor, DS18B20 Temperature Sensor
- **Display**: 16x2 LCD Display
- **Platform**: ThingSpeak IoT Platform
- **Programming Language**: C/C++ (Arduino IDE)

## Setup & Installation
1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/yourusername/VitaGuard-IoT-Health-Monitor.git
   ```
2. Open `code.ino` in the Arduino IDE.
3. Install necessary libraries (`LiquidCrystal`, `SoftwareSerial`, `OneWire`, `DallasTemperature`, `PulseSensorPlayground`).
4. Ensure your circuit connections match the provided diagram.
5. Compile and upload the sketch to your Arduino board.

## Author
Developed by **Rohan Bondre**

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
