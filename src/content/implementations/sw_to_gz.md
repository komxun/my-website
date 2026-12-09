---
title: "Importing SolidWorks 3D Model to Gazebo and Simulink"
description: "Custom aircraft model conversion from SolidWorks to Gazebo simulation environment."
language: "SolidWorks | Gazebo | Simulink"
date: 2025-02-01
tags: ["solidworks", "gazebo", "simulink"]
github: "https://github.com/komxun/solidworks-to-gazebo"
docs: "https://komxun.github.io/solidworks-to-gazebo/index/"
featured: true
order: 10
cover:
  src: "/images/software/sw2gz.png"
---

![SolidWorks to Gazebo](/images/software/solidwork2urdf.png)

## What I learned
- How to group and separate assembly in SolidWorks to prepare for URDF export
- How to define links and joints and export URDF from SolidWorks
- How to convert URDF to SDF for Gazebo simulation
- How to import the model into Gazebo and Simulink
- How to extend URDF to XACRO format for parameterised models

## Challenges
- Understanding the coordinate system conventions between SolidWorks, URDF, and Gazebo e.g. Z-up vs Y-up
- Properly defining inertial properties for accurate physics simulation
- Handling complex assemblies with many components and joints
