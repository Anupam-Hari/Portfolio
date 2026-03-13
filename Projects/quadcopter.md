# Custom Arduino-Based Quadcopter Flight Controller

## Overview
A fully custom quadcopter control system built using low-cost hardware components. The project implements a complete flight controller using an Arduino microcontroller and an MPU6050 IMU for stabilization.

The system includes a custom-built transmitter and receiver using NRF24L01 wireless modules.

---

## Motivation
Commercial drone flight controllers are complex and abstract much of the underlying control system. This project explores the implementation of a flight controller from scratch to better understand stabilization, sensor fusion, and real-time embedded control.

---

## System Architecture

The quadcopter uses a simple embedded control loop.

IMU → Orientation Estimation → PID Controller → Motor Output

The system continuously measures orientation and adjusts motor speeds to maintain stable flight.

---

## Hardware

Controller
- Arduino microcontroller

IMU
- MPU6050 gyroscope and accelerometer

Communication
- NRF24L01 wireless modules

Remote Control
- custom-built transmitter and receiver

Motors
- brushless motors with ESCs

Power
- Li-ion battery pack

---

## Flight Control System

The quadcopter uses a PID-based stabilization system.

Control loops regulate:

- roll
- pitch
- yaw

Sensor data from the MPU6050 is processed to estimate orientation, and the PID controller adjusts motor speeds to stabilize the aircraft.

---

## Communication System

The transmitter sends control commands using NRF24L01 radio modules.

Commands include:

- throttle
- pitch
- roll
- yaw

The receiver interprets the signal and updates the flight controller inputs.

---

## Software

Language
- Arduino C/C++

Features implemented:

- IMU reading and filtering
- PID control loops
- radio communication
- motor signal generation

---

## Development Status

Core flight controller implemented and tested.

Future improvements include:

- improved sensor fusion
- tuning of PID parameters
- improved flight stability