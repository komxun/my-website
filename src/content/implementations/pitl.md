---
title: "ArduPilot Processor-in-the-Loop (PITL) with Gazebo and Jetson Orin Nano"
description: "A companion-computer-in-the-loop setup connecting ArduPilot and Gazebo SITL to autonomy algorithms running on a Jetson Orin Nano."
language: "ArduPilot | Gazebo | ROS 2 | Jetson"
date: 2026-06-15
tags: ["ardupilot", "pitl", "gazebo", "ros2", "mavros", "companion-computer"]
# github: "https://github.com/komxun/ardupilot-ros2-pitl"
docs: "https://komxun.github.io/ardupilot-ros2-sitl/index/"
featured: true
order: 10
cover:
  src: "/images/software/pitl.png"
---

![ArduPilot Gazebo SITL connected to a Jetson Orin Nano and a separate ground-station laptop](/images/software/pitl.png)

## Overview

This setup extends an ArduPilot and Gazebo software-in-the-loop simulation by
placing a Jetson Orin Nano in the loop as the companion processor. The first
laptop runs the simulated vehicle and ArduPilot SITL, while the Jetson runs
MAVROS and the autonomy algorithms. ROS 2/DDS traffic is carried over a wired
Ethernet link, and a second laptop provides the ground-control station and
Foxglove visualisation over Wi-Fi/TCP.

In other words, the aircraft and autopilot remain simulated, but the companion
computing stack is tested on deployment-like embedded hardware. This makes the
setup a useful intermediate step between pure SITL and testing on a real
vehicle.

## System architecture

- **Simulation laptop** — runs Gazebo and ArduPilot SITL
- **Jetson Orin Nano** — runs MAVROS, sensor-processing nodes and autonomy algorithms
- **Wired Ethernet** — provides the ROS 2/DDS connection between the Jetson and simulation laptop
- **Ground-station laptop** — runs the GCS and Foxglove GUI through the Wi-Fi/TCP link
- **MAVProxy/MAVROS** — expose and route MAVLink telemetry between the simulation, companion computer and operator tools

## What I learned

- How to configure a direct Ethernet connection between the simulation computer and companion computer
- How to assign and manage static IP addresses across multiple machines and network interfaces
- How to use SSH and tmux for remote access, persistent sessions and repeatable startup procedures
- How MAVProxy and MAVROS fit into the telemetry chain between ArduPilot, ROS 2 and the ground station
- How ROS 2/DDS discovery behaves across a multi-machine network
- How separating simulation, autonomy and operator visualisation across machines changes integration and debugging

## Challenges

- Keeping wired and wireless network configuration consistent across three machines
- Understanding which traffic uses MAVLink, ROS 2 topics or DDS discovery
- Integrating Gazebo, ArduPilot SITL, MAVROS and the companion-computer algorithms into one repeatable workflow
- Diagnosing whether a failure originated in the simulator, network, MAVLink connection, ROS 2 graph or autonomy code
- Reproducing the full startup sequence reliably across multiple terminals and machines

## Outcome

The setup demonstrates an end-to-end development pipeline: a simulated aircraft
in Gazebo, ArduPilot telemetry and control, autonomy algorithms executing on
the Jetson, and operator monitoring on a separate ground-station laptop. The
underlying SITL installation steps are documented in the
[ArduPilot SITL guide](https://komxun.github.io/ardupilot-ros2-sitl/index/).

