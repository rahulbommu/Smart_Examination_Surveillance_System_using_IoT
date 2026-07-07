# 📱 IoT-Based Hidden Electronic Device Detection System

An Arduino-based smart security system designed to detect hidden electronic devices and metallic objects during examinations. The system combines a custom-built EMF detection circuit, a metal detector module, and Bluetooth communication to identify unauthorized electronic devices and transmit real-time alerts to a mobile application.

---

## 📖 Overview

Maintaining the integrity of examinations has become increasingly challenging due to the widespread use of smartphones, smartwatches, wireless earphones, and other concealed electronic devices. Conventional metal detectors alone cannot distinguish communication devices from ordinary metallic objects.

This project addresses this challenge by integrating an **EMF detection circuit** with a **metal detector module** to accurately identify hidden electronic devices while minimizing false detections. Real-time monitoring is enabled through Bluetooth communication between the Arduino microcontroller and a smartphone.

---

## ✨ Features

- 📡 Detects hidden smartphones, smartwatches, and wireless earphones
- ⚡ Custom-designed RLC-based EMF sensor for electromagnetic signal detection
- 🔍 Metal detector module for metallic object detection
- 📲 Bluetooth-based wireless alert transmission
- 💡 LED indication for EMF detection
- 🔔 Buzzer alert for metal detection
- 📱 Real-time monitoring using Android Bluetooth Terminal application
- 🛠 Low-cost and portable prototype

---

# 🏗️ System Architecture

```
Hidden Electronic Device
          │
          ▼
  EMF Detection Circuit
          │
          ▼
     Arduino UNO
          │
 ┌────────┴────────┐
 │                 │
 ▼                 ▼
LED Indicator   Bluetooth HC-05
                     │
                     ▼
             Android Mobile App

Metallic Object
      │
      ▼
 Metal Detector Module
      │
      ▼
    Buzzer Alert
```

---

# ⚙️ Working Principle

1. The EMF antenna continuously monitors electromagnetic radiation emitted by nearby electronic devices.
2. A custom RLC circuit amplifies the detected EMF signals.
3. The Arduino processes analog sensor readings.
4. If the EMF threshold is exceeded:
   - LED is activated
   - Bluetooth alert is sent to the paired mobile device.
5. Simultaneously, the metal detector module detects metallic objects.
6. Upon metal detection, the onboard buzzer generates an audible warning.

---

# 🛠 Hardware Components

| Component | Purpose |
|------------|----------|
| Arduino UNO R3 | Main controller |
| Metal Detector Module | Detects metallic objects |
| Custom RLC EMF Circuit | Detects electromagnetic radiation |
| HC-05 Bluetooth Module | Wireless communication |
| Copper Wire Antenna | EMF signal reception |
| LED | Visual indication |
| Buzzer | Audible alert |
| Breadboard | Circuit prototyping |
| Resistors | Signal conditioning |
| Jumper Wires | Circuit connections |

---

# 💻 Software Used

- Arduino IDE
- Embedded C
- Bluetooth Terminal HC-05 Android App

---

# 📡 Communication Flow

```
Electronic Device
        │
        ▼
 EMF Detection Circuit
        │
        ▼
 Arduino UNO
        │
        ▼
 HC-05 Bluetooth Module
        │
        ▼
 Android Application
```

---

# 🔍 Detection Mechanism

### EMF Detection

The custom-built RLC circuit detects electromagnetic waves emitted by communication devices such as:

- Smartphones
- Smartwatches
- Bluetooth Earphones
- Wireless Gadgets

---

### Metal Detection

The metal detector module identifies:

- Mobile phone chassis
- Electronic circuit boards
- Hidden metallic objects
- Conductive materials

---

# 📲 Bluetooth Monitoring

The HC-05 Bluetooth module enables wireless communication between the Arduino and an Android smartphone.

The mobile application:

- Displays live sensor readings
- Receives real-time alerts
- Enables wireless monitoring

---

# 🚀 Applications

- Examination Hall Security
- Educational Institutions
- Government Examination Centers
- Secure Testing Environments
- Airport Security (Prototype Concept)
- Electronic Device Screening
- Research Laboratories
- Access Control Systems

---

# 📂 Project Structure

```
Hidden-Device-Detection-System/

│
├── Arduino_Code/
│   └── device_detection.ino
│
├── Hardware/
│   ├── Circuit Diagram
│   ├── EMF Circuit
│   └── Component Images
│
├── Images/
│   ├── Prototype
│   └── Working Demo
│
├── Documentation/
│   └── Project_Report.pdf
│
├── README.md
│
└── LICENSE
```

---

# 📈 Project Highlights

- Designed a custom EMF detection circuit using an RLC network.
- Integrated metal detection and EMF sensing for improved detection accuracy.
- Implemented Bluetooth-based wireless alert transmission.
- Developed a portable prototype using Arduino UNO.
- Achieved real-time monitoring through an Android application.

---

# 🔮 Future Enhancements

- Wi-Fi and IoT cloud integration
- ESP32-based implementation
- AI-based device classification
- GSM/SMS alert notifications
- Mobile application with dashboard
- RFID integration
- Multi-sensor fusion for improved accuracy
- Camera-based monitoring using Computer Vision
- Centralized examination monitoring system

---

# 🧪 Testing

The prototype was tested using multiple electronic devices including:

- Smartphones
- Smartwatches
- Bluetooth Earphones
- Metallic Objects

The system successfully detected electromagnetic emissions and metallic components while transmitting alerts over Bluetooth.

---

# 📚 Technologies

- Arduino UNO
- Embedded C
- Bluetooth (HC-05)
- IoT
- RLC Circuit Design
- EMF Detection
- Metal Detection
- Wireless Communication

---

# 👨‍💻 Author

**Bommu Rahul Krishna**

Bachelor of Technology (Electronics and Communication Engineering)

Vellore Institute of Technology, Chennai

---

# 📄 License

This project was developed for academic and educational purposes. It may be freely used, modified, and referenced with appropriate attribution.

---

⭐ If you found this project useful, consider giving the repository a star!
