# 🚲 Smart Bike Accident Detection & Alert System

An IoT-based accident detection and emergency alert system designed for smart bikes. The system detects a possible accident using motion sensors and sends an emergency alert containing the user's location to a predefined emergency contact.

## 🚀 Features

* 🚨 Automatic Accident Detection
* 📡 ESP32-based Control System
* 📐 MPU6050 Motion Sensor
* 📍 GPS Location Tracking
* 📱 GSM Emergency Communication
* 🆘 Emergency Alert Message
* 🌍 Location Sharing with Emergency Contacts

## 🛠️ Hardware Components

* ESP32
* MPU6050
* GPS Module
* GSM Module
* Breadboard
* Connecting Wires
* Power Supply

## 💻 Technologies

* C++
* Arduino Framework
* ESP32
* MPU6050
* GPS
* GSM

## ⚙️ How It Works

```text
        🚲 Bike Movement
              │
              ▼
        ┌─────────────┐
        │   MPU6050   │
        │Motion Sensor│
        └──────┬──────┘
               │
               ▼
        ┌─────────────┐
        │    ESP32    │
        │   Controller│
        └──────┬──────┘
               │
          Accident?
          /       \
        No         Yes
        │           │
        ▼           ▼
    Continue     Get GPS
    Monitoring   Location
                    │
                    ▼
              ┌───────────┐
              │ GSM Module│
              └─────┬─────┘
                    │
                    ▼
             Emergency Alert
             + Live Location
```

## 🔄 System Workflow

1. The MPU6050 continuously monitors motion and acceleration.
2. ESP32 processes the sensor data.
3. The system checks for conditions indicating a possible accident.
4. When an accident is detected, the GPS module obtains the location.
5. The GSM module sends an emergency alert.
6. The predefined emergency contact receives the alert and location information.

## 📁 Project Files

```text
smart-bike-accident-detection-chip/
│
├── accident.ino.ino
├── accident project.jpeg
├── accident project (2).jpeg
└── README.md
```

## 📸 Project Images

The repository contains images of the implemented hardware prototype.

## 🎯 Project Goal

The goal of this project is to improve road safety by automatically detecting bike accidents and providing emergency contacts with timely location information.

## 🔮 Future Improvements

* 📱 Dedicated mobile application
* ☁️ Cloud-based accident monitoring
* 🗺️ Real-time tracking dashboard
* 🤖 Improved accident detection using machine learning
* 🔋 Better power management
* 📞 Multiple emergency contacts
* 🚑 Integration with emergency services

## 👨‍💻 Author

**Nishi Kant**

GitHub: https://github.com/ItzMeNishikant

---

⭐ If you find this project interesting, consider giving it a star!
