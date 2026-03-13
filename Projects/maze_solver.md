# Micromouse Autonomous Maze Solver

## Overview
A compact autonomous robot designed to navigate and solve maze environments using distance sensors and encoder-based motor control.

The robot was designed under strict size constraints using a custom frame and optimized sensor layout to enable reliable wall detection and navigation.

---

## Motivation
Micromouse robots are widely used for studying autonomous navigation algorithms and embedded robotics. This project focuses on building a fully custom robot platform capable of solving maze environments using onboard sensors and control algorithms.

---

## Hardware

Controller
- ESP32 microcontroller

Motion System
- N20 geared motors with encoders
- TB6612 motor driver

Sensors
- 4 × VL53L0X time-of-flight sensors

Power
- Li-ion battery cells

Additional Components
- I2C multiplexer for integrating multiple identical sensors

---

## Mechanical Design

A custom chassis was designed with dimensions:

8 cm × 8 cm

The compact frame allows the robot to operate within standard micromouse maze constraints while maintaining stable sensor placement.

---

## Sensing System

Wall detection is performed using four VL53L0X time-of-flight sensors.

Sensors are used to detect:

- front wall
- left wall
- right wall
- distance alignment

The sensors communicate through an I2C multiplexer to resolve address conflicts.

---

## Navigation System

The robot uses encoder feedback and sensor data to perform maze navigation.

Core tasks include:

- wall detection
- alignment with maze corridors
- path exploration
- path optimization

---

## Simulation

Before hardware testing, algorithms were validated using an open-source micromouse simulator available on GitHub.

Simulation helped verify:

- navigation logic
- wall detection logic
- movement control strategies

---

## Software Stack

Languages
- C / C++
- Embedded firmware

Frameworks
- ESP32 development framework

---

## Development Status

Hardware platform and sensor integration completed.

Future work includes:

- improved navigation algorithms
- faster maze solving strategies
- path optimization techniques