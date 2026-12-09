---
title: "UAS Modelling and Simulation with Simscape"
description: "A Simscape multibody model of a 22 kg octocopter for package-delivery simulation, combining electrical, aerodynamic and control systems."
language: "MATLAB | Simulink | Simscape"
date: 2026-04-10
tags: ["simscape", "multibody", "flight-control", "simulation"]
github: "https://github.com/komxun/CraneAero-Simscape"
# docs: "https://example.com/flight-sim-tools/docs"
featured: true
order: 10
cover:
  src: "/images/software/simscape.png"
---
![BabyCrane octocopter Simscape model and package-delivery visualisation](/images/software/simscape.png)

## What it does

This implementation adapts MathWorks' Quadcopter Drone Model in Simscape
into a heavier **octocopter** for package-delivery simulation.
The model follows a waypoint-defined delivery path while representing the
aircraft as a coupled physical system rather than only a set of equations of
motion.

The Simscape model combines:

- a multibody airframe with eight propulsion units and CAD-based geometry
- motor, propeller and battery models for estimating electrical loading
- aerodynamic drag, wind, ground contact and payload interaction
- cascaded PID control for motor speed, attitude, altitude and position
- waypoint-to-trajectory generation and high-level path-following logic

## Model parameters

The original example was reparameterised for a **22 kg octocopter**. Motor and
propeller behaviour is based on HV6215-210KV test data and 22-inch propellers,
including thrust, torque, current, power, speed and efficiency across throttle
settings. Position, attitude, yaw, altitude and motor-speed controller gains
were retuned for the heavier aircraft.

## What I learned

- How Simscape physical-network modelling differs from deriving and wiring the
  equations manually in ordinary Simulink
- How to combine mechanical, electrical and aerodynamic domains in one model
- How incorrect thrust and torque coefficients can produce misleading controller
  behaviour even when the simulation appears to run correctly
- How much controller tuning must change when moving from a small quadcopter
  example to a much heavier multirotor

## Challenges

- Extracting useful motor and propeller coefficients from manufacturer test data
- Retuning cascaded controllers for higher mass, inertia and payload contact
- Keeping the package pickup and ground-contact behaviour stable without making
  the model unnecessarily stiff or slow to simulate
- Balancing physical fidelity, simulation speed and controller debugging

![Simulink mathematical modelling compared with Simscape physical-network modelling](/images/software/about_simscape.png)

