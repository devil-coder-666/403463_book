---
sidebar_position: 2
---

# Chapter 2: Isaac Sim

## Learning Objectives

By the end of this chapter, you will:

- Create simulations in Isaac Sim
- Add robots and environments
- Generate synthetic data
- Use Isaac Sim with ROS 2

## 2.1 Isaac Sim Overview

Isaac Sim is built on NVIDIA Omniverse and provides:

- Real-time physics simulation
- Photorealistic rendering
- Synthetic data generation
- ROS 2 integration

## 2.2 Creating a Simple Simulation

```python
# python script for Isaac Sim
import omni.isaac.kit as kit
import omni.isaac.core as core

# Initialize simulation
kit = kit.create_isaac_sim()
simulation = core.get_simulation_context()

# Add ground plane
simulation.add_ground_plane("/World/Ground")

# Add lights
light = core.objects.Light(
    "/World/Light",
    light_type="directional",
    intensity=1000
)
simulation.add_object(light)

# Add robot from URDF
robot = core.objects.URDFObject(
    "/World/Robot",
    urdf_path="package://robot_description/urdf/humanoid.urdf",
    translation=(0, 0, 1.0)
)
simulation.add_object(robot)

# Run simulation
simulation.play()
```

## 2.3 Synthetic Data Generation

```python
# Generate synthetic RGB images
from pxr import Usd, UsdGeom, Gf
import omni.kit.commands

# Create render settings for synthetic data
kit.set_setting("/rtx/renderer/dynamicResolution", True)
kit.set_setting("/rtx/PostProcessing/ambientOcclusion/enabled", True)

# Camera setup for data capture
camera = core.objects.Camera(
    "/World/Camera",
    resolution=(640, 480),
    position=(2, 2, 2),
    look_at=(0, 0, 0)
)
```

## Summary

Isaac Sim enables high-fidelity simulation for robotics development and data generation.
