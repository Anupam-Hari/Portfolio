# Smart Glasses for the Blind

## Overview
An assistive wearable system designed to help visually impaired users detect obstacles, identify hazards, and detect falls. The system integrates multiple sensors and edge AI components to improve reliability and reduce false positives.

The device combines ultrasonic sensing, inertial measurement, embedded machine learning, and computer vision to create a multimodal perception system.

---

## Motivation
Navigation assistance devices often rely on a single sensing modality which leads to unreliable detections and false positives. This project explores a hybrid sensing architecture combining ultrasonic sensing, IMU-based motion detection, and computer vision to improve reliability.

---

## System Architecture

The system is built around an ESP32-based wearable platform.

Core components:

- obstacle detection using ultrasonic sensing
- fall detection using inertial sensing
- embedded ML model for filtering false positives
- camera-based environmental analysis

High level pipeline:

Ultrasonic Sensor → Obstacle Detection  
IMU → Motion Monitoring / Fall Detection  
ESP32 TinyML Model → False Positive Reduction  
ESP32-CAM → Image Capture → Web Server → OpenCV Processing  

---

## Hardware

Processing Unit
- ESP32

Vision Module
- ESP32-CAM

Sensors
- HC-SR04 ultrasonic sensor
- MPU6050 IMU

---

## Features

Obstacle Detection
- detects objects in front of the user using ultrasonic sensing

Fall Detection
- uses IMU motion patterns to detect sudden falls

False Positive Reduction
- TinyML model running on ESP32 filters sensor noise and prevents incorrect alerts

Computer Vision
- ESP32-CAM captures images
- images are transmitted to a web server
- OpenCV performs visual analysis

---

## Software Stack

Languages
- Python
- Embedded C / Arduino

Libraries and Tools
- OpenCV
- TinyML frameworks
- ESP32 development environment

---

## Development Status

Prototype system implemented with working sensor integration and camera streaming.

Further development planned for:

- improved TinyML models
- faster image analysis
- wearable form factor optimization
- additional safety alerts