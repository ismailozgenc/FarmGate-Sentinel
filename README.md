# FarmGate Sentinel

FarmGate Sentinel is a vision-first IoT monitoring and deterrence system for agricultural gates, corrals, and fence lines. It uses two camera-equipped edge nodes, a Raspberry Pi gateway, cloud storage/alerting, and a mobile application to detect wildlife activity, notify users, and trigger deterrence actions.

The project was developed for **EEE 495 Electrical and Electronics Engineering Design II** at Bilkent University.


## Demo

[![Project Demo](https://img.youtube.com/vi/QesGhgGZja4/maxresdefault.jpg)](https://www.youtube.com/watch?v=QesGhgGZja4)

Click the image above to watch the demo.

## Overview

The system is built around four main layers:

1. **Edge Node**  
   Captures images, reads sensor data, and communicates with the gateway over 2.4 GHz Wi-Fi.

2. **Gateway**  
   Receives frames and metadata from edge nodes, performs AI-based animal detection, buffers data during network outages, and forwards incident data to the cloud.

3. **Cloud Backend**  
   Stores incidents, images, telemetry, and user/device information. It also handles alert delivery and synchronization with the mobile application.

4. **Mobile Application**  
   Allows users to view alerts, inspect captured images, monitor node status, and trigger deterrence actions such as the buzzer.

## Key Features

- ESP32-CAM based edge camera nodes
- Periodic image capture and burst capture mode
- PIR-based motion sensing
- IMU-based displacement/fall detection
- Reed switch based gate state monitoring
- Raspberry Pi 5 gateway for local processing
- YOLO-based animal detection on the gateway
- Local buffering during WAN outages
- Cloud-based incident storage and synchronization
- Mobile app alert feed and remote actuator control
- Audible buzzer deterrence
- Role-based access control for protected actions

## System Architecture

```text
Edge Node(s) ── Wi-Fi ──> Raspberry Pi Gateway ── LTE/Ethernet ──> Cloud Backend ──> Mobile App
     │                         │                                      │
     │                         │                                      └── Alerts, images, status
     │                         └── AI detection, buffering, forwarding
     └── Camera, PIR, IMU, reed switch, buzzer, status LED
```

## Hardware Components

### Edge Node

- ESP32-CAM / ESP32-class module
- OV2640 camera
- PIR motion sensor
- IMU sensor
- Reed switch
- Status LED
- Active buzzer
- microSD storage
- 5 V supply or battery/buck converter depending on deployment configuration

### Gateway

- Raspberry Pi 5
- microSD storage
- USB LTE modem
- 5 V power adapter
- Wi-Fi connection to edge nodes
- LTE or Ethernet connection to cloud services

## Software Components

### Edge Firmware

Responsible for:

- Camera capture
- Sensor reading
- Local status indication
- Buzzer control
- Wi-Fi communication with the gateway
- Sending images and metadata to the gateway

### Gateway Software

Responsible for:

- Receiving images and sensor payloads from edge nodes
- Running YOLO-based animal detection
- Creating incident proposals
- Buffering images during WAN loss
- Uploading detections and metadata to the cloud
- Sending actuator commands back to edge nodes

### Cloud Backend

Responsible for:

- Incident storage
- Image and metadata persistence
- Authentication and authorization
- Push notification triggering
- REST/MQTT/WebSocket communication with gateway and mobile clients

### Mobile Application

Responsible for:

- User login
- Dashboard display
- Incident and notification feed
- Captured image viewing
- Node/gateway status monitoring
- Remote buzzer or deterrence control
- User feedback and configuration controls

## Communication Interfaces

| Link | Protocol / Interface | Purpose |
|---|---|---|
| Edge Node → Gateway | Wi-Fi, TCP/IP, HTTP/REST | Image, audio, and sensor transfer |
| Gateway → Cloud | HTTP/REST, MQTT | Incident upload, telemetry, alert updates |
| Gateway → LTE Modem | USB serial / PPP | Wide-area network connection |
| ESP32 → IMU | I2C | Motion and orientation data |
| ESP32 → Camera | DVP/SPI | Image acquisition |
| ESP32 → Buzzer / LED | GPIO / PWM | Deterrence and status indication |

The system should be verified at subsystem and integration level.

### Edge Node Tests

- Capture schedule and policy update
- Resolution and image transfer verification
- IMU relocation/fall alert
- PIR-based object/motion detection
- Status LED state indication
- Buzzer latency and duration

### Gateway Tests

- Image receipt and detection latency
- YOLO inference correctness
- WAN-down local buffering
- Buffer drain after network restoration

### Communication Tests

- Edge-to-gateway Wi-Fi connectivity
- Gateway-to-cloud LTE/Ethernet connection
- Capture-to-gateway latency
- Node-to-gateway delivery reliability

### Cloud and Mobile Tests

- Incident creation and storage
- Push notification delivery
- Role-based access control
- Mobile dashboard and notification feed
- Remote buzzer command

## Performance Targets

| Metric | Target |
|---|---|
| Baseline edge capture rate | 10 frames/minute |
| Burst capture mode | At least 2 fps for at least 10 s |
| Gateway detection latency | ≤ 2.0 s p85 |
| Alert delivery latency | ≤ 30 s p85 from gateway detection |
| Node-to-gateway delivery reliability | ≥ 90% over 5 minutes |
| WAN recovery buffer drain success | ≥ 85% |
| Incident media retention | At least 7 days |

## Security and Privacy

FarmGate Sentinel is designed for monitored agricultural areas. The system uses cameras for wildlife/security monitoring and does not perform facial recognition. Access-controlled cloud services should be used so that only authorized users can view incidents or trigger control actions.

Recommended security practices:

- Use WPA2-protected Wi-Fi between nodes and gateway
- Use HTTPS for cloud communication
- Store credentials outside source code
- Restrict actuator commands by user role
- Keep cloud API keys and tokens in environment variables
- Avoid committing captured images or private datasets to the repository

## Development Notes

- Keep edge, gateway, cloud, and mobile modules independently runnable.
- Store hardware pin mappings in a single configuration file.
- Keep model files versioned separately from application logic.
- Log timestamps at capture, gateway receipt, detection, upload, and mobile receipt stages.
- Use replay tests for repeatable gateway and cloud validation.
- Keep test data small in the repository and store large datasets externally.

## Team

Developed by Team 2 for Bilkent University EEE 495.

- Muhammed Gölcük — Edge hardware, sensors, ESP32 communication
- Yusuf Semih Gürkök — AI detection and Raspberry Pi gateway inference
- İsmail Özgenç — Cloud infrastructure and inter-platform communication
- Zeynep İrem İpek — Mobile application and notification interface

## License

Add the project license here.

```text
MIT License, Apache-2.0, or private academic use only
```

## Acknowledgements

This project was developed as part of the Electrical and Electronics Engineering Design II course at Bilkent University.
