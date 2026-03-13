# AI Controlled Robot Car

## Overview
An AI-enabled robotic vehicle capable of executing spoken commands and performing visual tasks using onboard computer vision. The system uses a distributed architecture where high-level AI processing runs on a Raspberry Pi while the ESP32 handles real-time motor control and hardware interaction.

The project integrates speech recognition, cloud-based command interpretation, and computer vision to enable autonomous and semi-autonomous behaviors. The system is currently under active development.

---

## Motivation
The objective of this project is to build a low-cost robotic platform capable of combining speech interaction, computer vision, and autonomous motion while maintaining a modular architecture suitable for experimentation with AI-driven robotics.

---

## System Architecture

The robot uses a two-layer architecture.

High-Level Processing  
Raspberry Pi 3 Model B
- speech recognition
- command interpretation
- computer vision
- decision making

Low-Level Control  
ESP32
- motor control
- hardware interaction
- sensor integration

Communication between the Raspberry Pi and ESP32 occurs through WiFi using SSH-based communication.

Command pipeline:

Microphone → VOSK Speech Recognition  
Speech → Text  
Text → Groq API  
Groq → JSON Command  
JSON → ESP32  
ESP32 → Motor Control  

Simultaneously, the Pi Camera performs object detection using OpenCV.

---

## Hardware

Processing Units
- Raspberry Pi 3 Model B
- ESP32 microcontroller

Sensors and Vision
- Pi Camera
- Microphone
- Planned proximity sensor for obstacle detection

Motion System
- 4WD robotic chassis
- Standard RC motors
- TB6612 motor driver

---

## Computer Vision

Object detection is performed using YOLO through OpenCV.

Capabilities currently implemented:
- follow a detected person
- detect specific objects
- obstacle awareness

The camera processes approximately 30–40 FPS, but the system intentionally samples 1 frame per second to reduce computational load and improve overall system stability.

---

## Speech Recognition

Speech commands are processed locally using VOSK.

Example implementation:

from vosk import Model, KaldiRecognizer  
import json  

model = Model("model-small-en")  
rec = KaldiRecognizer(model, 16000)

Characteristics
- lightweight model (~50MB)
- runs entirely offline
- low latency

The current system uses push-to-talk, with plans to implement a wake-word activation system.

---

## Command Interpretation

After speech is converted to text, the command is sent to a Groq API endpoint which interprets the instruction and returns a structured JSON response.

Example response format:

{"action":"LED_ON"}

The ESP32 receives the JSON command and executes the corresponding hardware action.

Current commands implemented
- LED_ON
- LED_OFF
- follow person
- move to detected object

Additional commands will be added as development continues.

---

## Software Stack

Languages
- Python (Raspberry Pi)
- Arduino C/C++ (ESP32)

Libraries and Tools
- OpenCV
- YOLO
- VOSK Speech Recognition
- Groq API

---

## Development Status

Development began approximately 4 weeks ago and is currently ongoing.

Planned improvements
- wake-word speech activation
- additional autonomous behaviors
- proximity sensor integration
- expanded object recognition capabilities

---

## Repository Status

This repository remains private during development. Documentation and selected code may be shared for evaluation when necessary.