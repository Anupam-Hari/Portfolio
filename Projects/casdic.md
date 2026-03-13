# DRDO Internship — Radar Emitter Localization

## Overview
Work focused on analyzing radar telemetry data to estimate the location of an emitter using aircraft positional data and orientation information.

The project involved processing real radar datasets and building a simulation environment to test localization algorithms.

---

## Objective
Determine the location of a radar emitter using telemetry data collected from aircraft movement and orientation.

The goal was to convert aircraft positional data into directional rays and compute the intersection point corresponding to the emitter location.

---

## Algorithm Pipeline

Aircraft telemetry data is processed to construct directional rays representing the radar signal direction.

High-level pipeline:

Aircraft Telemetry → Orientation Conversion → Directional Ray Generation → Ray Intersection → Estimated Emitter Coordinates

Telemetry parameters used:

- roll
- pitch
- yaw
- latitude
- longitude
- altitude

---

## Simulation Tool

A MATLAB application was developed to simulate aircraft trajectories.

Inputs:

- starting latitude and longitude
- destination coordinates
- waypoint data

Outputs:

CSV file containing simulated flight telemetry including:

- roll
- pitch
- yaw
- positional coordinates

This dataset was used to validate the localization algorithm.

---

## Results

The localization algorithm achieved an approximate positional accuracy of:

850 meters

While not ideal for precise targeting systems, the results demonstrated the feasibility of the approach within the constraints of the internship.

---

## Tools and Technologies

Languages
- MATLAB
- Python

Techniques
- radar signal analysis
- coordinate transformations
- simulation-based validation

---

## Development Outcome

The internship resulted in:

- a working localization algorithm
- a MATLAB simulation environment
- processing pipeline for radar telemetry data

Further improvements would focus on increasing localization accuracy and incorporating additional sensor inputs.