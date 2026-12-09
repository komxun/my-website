---
title: "Point Cloud Data Processing | Clustering & Shape Fitting"
description: "A ROS 2 pipeline for converting depth-camera point clouds into clustered obstacle representations for guidance."
language: "ROS 2 | PCL | RealSense"
date: 2026-09-15
tags: ["ros2", "pcl", "depth-camera", "pointcloud", "perception"]
# github: "https://github.com/komxun/ardupilot-ros2-pitl"
featured: true
order: 10
cover:
  src: "/images/software/pointcloud_cover.png"
---

## Overview

This implementation explores how depth-camera point clouds can be converted
from dense, noisy sensor data into compact obstacle representations that are
more useful for autonomous guidance. The work combines ROS 2 sensor transport,
point-cloud filtering, clustering and simple shape fitting, with experiments
in both indoor RealSense setups and Gazebo simulation.

The aim is not just to visualise the environment, but to reduce it into a
small number of meaningful obstacle objects that a guidance or
collision-avoidance module could consume.

## Processing pipeline

![Depth camera pipeline for point cloud processing](/images/software/depth_camera_pipeline.png)

The pipeline starts with the depth camera's original point cloud, RGB image
and post-processed depth data. A ROS 2 wrapper handles the sensor stream while
keeping bandwidth within practical limits. The processing chain then applies:

- down-sampling to reduce computational load
- outlier removal to reject isolated noise points
- clustering to group nearby returns into distinct obstacle candidates
- ground removal so terrain or floor points do not dominate the obstacle set
- shape fitting to approximate clusters with compact geometric primitives

These parameters are scenario-dependent. Indoor obstacles, outdoor objects and
terrain require different resolutions, distance thresholds and cluster-size
limits.

## Indoor RealSense experiments

![Indoor RealSense shape-fitting and clustering experiments](/images/software/shape_fitting_indoor.png)

Indoor tests used an Intel RealSense D435i over USB 2.1, configured at
480×270 and 60 Hz. The visualisations compare dense point-cloud clustering
with shape-fitted obstacle representations in RViz.

The fitted cylinders and boxes are much cheaper to represent than the raw
point cloud and closer to the form needed by a planner. However, fitting simple
shapes also introduces abstraction error: thin structures, irregular surfaces
and partially observed objects may not be represented accurately.

## Tuning for small objects

![Fine-tuned indoor point-cloud configuration for small-object detection](/images/software/pointcloud_small_obj.png)

One indoor configuration was retuned specifically to detect smaller objects:

- voxel size reduced from 0.5 m to 0.1 m
- cluster tolerance reduced from 2.5 m to 0.2 m
- minimum cluster size reduced from 50 to 10 points
- maximum cluster size reduced from 100,000 to 1,000 points

The finer voxel size preserves more detail, while the smaller cluster tolerance
helps separate nearby objects. At the same time, these settings increase
sensitivity to noise and can fragment large surfaces into multiple clusters.
This illustrates the central trade-off between detection sensitivity, robustness
and computational cost.

## Gazebo validation

![Point-cloud clustering and 3D shape fitting in a Gazebo outdoor scenario](/images/software/shape_fitting_gazebo.png)

The same processing concept was then exercised in Gazebo with obstacles placed
approximately 4–10 m away at the same altitude or above the vehicle. The test
scene includes objects with very different shapes and sizes, such as people,
vegetation, vehicles and structures.

Clustering separates the scene into obstacle candidates, while shape fitting
approximates them with cylinders and boxes. This provides a much smaller input
for downstream obstacle avoidance than using every point in the cloud.

![Point-cloud processing alongside ArduPilot and Gazebo terrain simulation](/images/software/shape_fitting_terrain_gazebo.png)

The pipeline was also visualised alongside an ArduPilot/Gazebo simulation,
with RViz showing the fitted obstacle shapes while QGroundControl and the
simulator show the aircraft and terrain environment. This is a useful step
toward closed-loop guidance integration, although the images themselves
demonstrate perception and visualisation rather than a completed autonomous
avoidance loop.

## What I learned

- How depth resolution, frame rate and USB/ROS 2 bandwidth constrain point-cloud quality
- How voxel size and cluster tolerance affect the balance between sensitivity and fragmentation
- Why ground removal is essential before clustering in vehicle-navigation scenarios
- How simple geometric primitives can make obstacle data more useful for guidance
- Why point-cloud parameters cannot be transferred directly between indoor, outdoor and terrain environments

## Challenges

- Preserving small obstacles without making the pipeline too noisy or computationally expensive
- Separating nearby objects without splitting one object into several clusters
- Handling sparse, incomplete or obstructed point-cloud returns
- Removing ground and background structure while retaining relevant obstacles
- Validating that compact shape representations are sufficient for safe guidance decisions

