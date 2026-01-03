---
sidebar_position: 2
---

# Chapter 2: Physics Simulation in Gazebo

## Learning Objectives

By the end of this chapter, you will:

- Understand Gazebo's physics engine architecture
- Create physics-enabled robot models
- Configure simulation parameters for realistic behavior
- Debug physics simulation issues

## 2.1 Gazebo Overview

Gazebo is a robotics simulator that provides:

- Multiple physics engine backends (ODE, Bullet, DART, Simbody)
- Realistic sensor simulation
- ROS 2 integration via gazebo_ros packages
- Support for complex environments

## 2.2 Creating a Gazebo-Enabled URDF

```xml
<!-- robot.gazebo -->
<?xml version="1.0"?>
<robot name="humanoid_robot">

    <!-- Plugin for robot state publication -->
    <gazebo>
        <plugin filename="libgazebo_ros2_control.so" name="gazebo_ros2_control">
            <parameters>$(find robot_description)/config/controller.yaml</parameters>
        </plugin>
    </gazebo>

    <!-- Torso with physics properties -->
    <link name="torso">
        <gazebo reference="torso">
            <selfCollide>true</selfCollide>
            <gravity>true</gravity>
            <kinematic>false</kinematic>
        </gazebo>
    </link>

    <!-- Visual material -->
    <gazebo reference="torso">
        <material>Gazebo/Blue</material>
    </gazebo>

</robot>
```

## 2.3 World File

```xml
<!-- world.sdf -->
<sdf version="1.6">
  <world name="humanoid_lab">
    <!-- Physics engine -->
    <physics name="default_physics" default="true" type="ode">
      <gravity>0 0 -9.8</gravity>
      <ode>
        <solver>
          <type>quick</type>
          <iters>100</iters>
          <sor>1.0</sor>
        </solver>
        <constraints>
          <cfm>0.0</cfm>
          <erp>0.2</erp>
          <contact_max_correcting_vel>100.0</contact_max_correcting_vel>
          <contact_surface_layer>0.001</contact_surface_layer>
        </constraints>
      </ode>
    </physics>

    <!-- Ground plane -->
    <model name="ground_plane">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
          <material>
            <script>Gazebo/Gray</script>
          </material>
        </visual>
      </link>
    </model>

  </world>
</sdf>
```

## Summary

Gazebo provides a powerful physics simulation environment for robotics development.
