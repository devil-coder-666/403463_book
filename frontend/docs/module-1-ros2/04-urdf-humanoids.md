---
sidebar_position: 4
---

# Chapter 4: URDF for Humanoid Robots

## Learning Objectives

By the end of this chapter, you will:

- Understand the Unified Robot Description Format (URDF)
- Create URDF descriptions for humanoid robot kinematics
- Add visual and collision properties to robot models
- Use Xacro for parameterized and reusable URDF definitions
- Integrate URDF with ROS 2 navigation and control systems

## 4.1 Introduction to URDF

The **Unified Robot Description Format (URDF)** is an XML format for representing robot models in ROS. URDF describes:

- **Kinematic structure**: Joints and links that define how robot parts connect
- **Visual properties**: Geometry, materials, and appearance for rendering
- **Collision properties**: Simplified geometry for collision detection
- **Physical properties**: Mass, inertia, and other physical attributes

### URDF in the ROS 2 Ecosystem

```
┌─────────────────────────────────────────────────────────────────┐
│                      URDF in ROS 2                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌────────┐  │
│   │  URDF    │───▶│  Robot   │───▶│   MoveIt │───▶│ Motion │  │
│   │  File    │    │   State  │    │   2      │    │Planning│  │
│   └──────────┘    │  Publisher│    └──────────┘    └────────┘  │
│                   └──────────┘                                 │
│                         │                                       │
│                         ▼                                       │
│                   ┌──────────┐    ┌──────────┐                 │
│                   │ Navigation│───▶│ Autonomous│                 │
│                   │  Stack    │    │ Navigation│                 │
│                   └──────────┘    └──────────┘                 │
└─────────────────────────────────────────────────────────────────┘
```

## 4.2 Basic URDF Structure

### Links and Joints

```xml
<!-- simple_humanoid.urdf -->
<?xml version="1.0"?>
<robot name="simple_humanoid">

    <!-- ============== LINKS ============== -->

    <!-- Base link (pelvis) -->
    <link name="pelvis">
        <visual>
            <geometry>
                <box size="0.15 0.12 0.08"/>
            </geometry>
            <material name="body_color">
                <color rgba="0.8 0.8 0.8 1.0"/>
            </material>
        </visual>
        <collision>
            <geometry>
                <box size="0.15 0.12 0.08"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="5.0"/>
            <inertia ixx="0.01" ixy="0" ixz="0" iyy="0.01" iyz="0" izz="0.01"/>
        </inertial>
    </link>

    <!-- Torso -->
    <link name="torso">
        <visual>
            <geometry>
                <box size="0.12 0.10 0.25"/>
            </geometry>
            <material name="body_color">
                <color rgba="0.7 0.2 0.2 1.0"/>
            </material>
        </visual>
        <collision>
            <geometry>
                <box size="0.12 0.10 0.25"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="8.0"/>
            <inertia ixx="0.05" ixy="0" ixz="0" iyy="0.05" iyz="0" izz="0.02"/>
        </inertial>
    </link>

    <!-- Head -->
    <link name="head">
        <visual>
            <geometry>
                <sphere radius="0.08"/>
            </geometry>
            <material name="skin_color">
                <color rgba="0.9 0.8 0.7 1.0"/>
            </material>
        </visual>
        <collision>
            <geometry>
                <sphere radius="0.08"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="2.0"/>
            <inertia ixx="0.002" ixy="0" ixz="0" iyy="0.002" iyz="0" izz="0.002"/>
        </inertial>
    </link>

    <!-- ============== JOINTS ============== -->

    <!-- Pelvis to Torso (revolute joint) -->
    <joint name="pelvis_to_torso" type="revolute">
        <parent link="pelvis"/>
        <child link="torso"/>
        <origin xyz="0 0 0.08"/>
        <axis xyz="0 1 0"/>
        <limit lower="-0.5" upper="0.5" effort="50" velocity="2.0"/>
    </joint>

    <!-- Torso to Head (continuous joint) -->
    <joint name="torso_to_head" type="continuous">
        <parent link="torso"/>
        <child link="head"/>
        <origin xyz="0 0 0.17"/>
        <axis xyz="0 1 0"/>
    </joint>

</robot>
```

## 4.3 Complete Humanoid URDF

### Full Body Definition

```xml
<!-- humanoid.urdf - Complete humanoid robot description -->
<?xml version="1.0"?>
<robot name="atlas_humanoid">

    <!-- ============= MATERIALS ============= -->
    <material name="metal">
        <color rgba="0.7 0.7 0.7 1.0"/>
    </material>

    <material name="body_panel">
        <color rgba="0.2 0.4 0.8 1.0"/>
    </material>

    <material name="skin">
        <color rgba="0.9 0.8 0.7 1.0"/>
    </material>

    <!-- ============= CENTRAL LINKS ============= -->

    <link name="base_link"/>

    <!-- Pelvis -->
    <link name="pelvis">
        <visual>
            <geometry>
                <box size="0.18 0.15 0.10"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <collision>
            <geometry>
                <box size="0.18 0.15 0.10"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="5.0"/>
            <origin xyz="0 0 0"/>
            <inertia ixx="0.02" ixy="0" ixz="0" iyy="0.03" iyz="0" izz="0.02"/>
        </inertial>
    </link>

    <!-- Torso -->
    <link name="torso">
        <visual>
            <geometry>
                <box size="0.14 0.12 0.35"/>
            </geometry>
            <material name="body_panel"/>
        </visual>
        <collision>
            <geometry>
                <box size="0.14 0.12 0.35"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="15.0"/>
            <origin xyz="0 0 0.15"/>
            <inertia ixx="0.15" ixy="0" ixz="0" iyy="0.08" iyz="0" izz="0.12"/>
        </inertial>
    </link>

    <!-- Head -->
    <link name="head">
        <visual>
            <geometry>
                <sphere radius="0.10"/>
            </geometry>
            <material name="skin"/>
        </visual>
        <visual>
            <!-- Left eye -->
            <origin xyz="0.035 0.03 0.02"/>
            <geometry>
                <sphere radius="0.015"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <visual>
            <!-- Right eye -->
            <origin xyz="-0.035 0.03 0.02"/>
            <geometry>
                <sphere radius="0.015"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <collision>
            <geometry>
                <sphere radius="0.10"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="3.0"/>
            <origin xyz="0 0 0"/>
            <inertia ixx="0.005" ixy="0" ixz="0" iyy="0.005" iyz="0" izz="0.005"/>
        </inertial>
    </link>

    <!-- ============= ARM LINKS ============= -->

    <!-- Left Upper Arm -->
    <link name="left_upper_arm">
        <visual>
            <geometry>
                <cylinder length="0.25" radius="0.04"/>
            </geometry>
            <material name="body_panel"/>
        </visual>
        <collision>
            <geometry>
                <cylinder length="0.25" radius="0.04"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="2.0"/>
            <origin xyz="0 0 -0.125"/>
            <inertia ixx="0.01" ixy="0" ixz="0" iyy="0.01" iyz="0" izz="0.005"/>
        </inertial>
    </link>

    <!-- Left Lower Arm -->
    <link name="left_lower_arm">
        <visual>
            <geometry>
                <cylinder length="0.22" radius="0.035"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <collision>
            <geometry>
                <cylinder length="0.22" radius="0.035"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="1.5"/>
            <origin xyz="0 0 -0.11"/>
            <inertia ixx="0.008" ixy="0" ixz="0" iyy="0.008" iyz="0" izz="0.003"/>
        </inertial>
    </link>

    <!-- Left Hand -->
    <link name="left_hand">
        <visual>
            <geometry>
                <box size="0.06 0.02 0.10"/>
            </geometry>
            <material name="skin"/>
        </visual>
        <collision>
            <geometry>
                <box size="0.06 0.02 0.10"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="0.5"/>
            <origin xyz="0 0 -0.05"/>
            <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.001"/>
        </inertial>
    </link>

    <!-- Right Upper Arm (mirror of left) -->
    <link name="right_upper_arm">
        <visual>
            <geometry>
                <cylinder length="0.25" radius="0.04"/>
            </geometry>
            <material name="body_panel"/>
        </visual>
        <collision>
            <geometry>
                <cylinder length="0.25" radius="0.04"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="2.0"/>
            <origin xyz="0 0 -0.125"/>
            <inertia ixx="0.01" ixy="0" ixz="0" iyy="0.01" iyz="0" izz="0.005"/>
        </inertial>
    </link>

    <!-- Right Lower Arm -->
    <link name="right_lower_arm">
        <visual>
            <geometry>
                <cylinder length="0.22" radius="0.035"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <collision>
            <geometry>
                <cylinder length="0.22" radius="0.035"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="1.5"/>
            <origin xyz="0 0 -0.11"/>
            <inertia ixx="0.008" ixy="0" ixz="0" iyy="0.008" iyz="0" izz="0.003"/>
        </inertial>
    </link>

    <!-- Right Hand -->
    <link name="right_hand">
        <visual>
            <geometry>
                <box size="0.06 0.02 0.10"/>
            </geometry>
            <material name="skin"/>
        </visual>
        <collision>
            <geometry>
                <box size="0.06 0.02 0.10"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="0.5"/>
            <origin xyz="0 0 -0.05"/>
            <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.001"/>
        </inertial>
    </link>

    <!-- ============= LEG LINKS ============= -->

    <!-- Left Upper Leg -->
    <link name="left_upper_leg">
        <visual>
            <geometry>
                <cylinder length="0.35" radius="0.06"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <collision>
            <geometry>
                <cylinder length="0.35" radius="0.06"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="5.0"/>
            <origin xyz="0 0 -0.175"/>
            <inertia ixx="0.06" ixy="0" ixz="0" iyy="0.06" iyz="0" izz="0.02"/>
        </inertial>
    </link>

    <!-- Left Lower Leg -->
    <link name="left_lower_leg">
        <visual>
            <geometry>
                <cylinder length="0.35" radius="0.05"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <collision>
            <geometry>
                <cylinder length="0.35" radius="0.05"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="3.5"/>
            <origin xyz="0 0 -0.175"/>
            <inertia ixx="0.04" ixy="0" ixz="0" iyy="0.04" iyz="0" izz="0.015"/>
        </inertial>
    </link>

    <!-- Left Foot -->
    <link name="left_foot">
        <visual>
            <geometry>
                <box size="0.08 0.15 0.04"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <collision>
            <geometry>
                <box size="0.08 0.15 0.04"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="1.5"/>
            <origin xyz="0 0 -0.02"/>
            <inertia ixx="0.003" ixy="0" ixz="0" iyy="0.008" iyz="0" izz="0.003"/>
        </inertial>
    </link>

    <!-- Right Upper Leg -->
    <link name="right_upper_leg">
        <visual>
            <geometry>
                <cylinder length="0.35" radius="0.06"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <collision>
            <geometry>
                <cylinder length="0.35" radius="0.06"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="5.0"/>
            <origin xyz="0 0 -0.175"/>
            <inertia ixx="0.06" ixy="0" ixz="0" iyy="0.06" iyz="0" izz="0.02"/>
        </inertial>
    </link>

    <!-- Right Lower Leg -->
    <link name="right_lower_leg">
        <visual>
            <geometry>
                <cylinder length="0.35" radius="0.05"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <collision>
            <geometry>
                <cylinder length="0.35" radius="0.05"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="3.5"/>
            <origin xyz="0 0 -0.175"/>
            <inertia ixx="0.04" ixy="0" ixz="0" iyy="0.04" iyz="0" izz="0.015"/>
        </inertial>
    </link>

    <!-- Right Foot -->
    <link name="right_foot">
        <visual>
            <geometry>
                <box size="0.08 0.15 0.04"/>
            </geometry>
            <material name="metal"/>
        </visual>
        <collision>
            <geometry>
                <box size="0.08 0.15 0.04"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="1.5"/>
            <origin xyz="0 0 -0.02"/>
            <inertia ixx="0.003" ixy="0" ixz="0" iyy="0.008" iyz="0" izz="0.003"/>
        </inertial>
    </link>

    <!-- ============= JOINTS ============= -->

    <!-- Spine Joint: Pelvis to Torso -->
    <joint name="spine_joint" type="revolute">
        <parent link="pelvis"/>
        <child link="torso"/>
        <origin xyz="0 0 0.10"/>
        <axis xyz="0 1 0"/>
        <limit lower="-0.5" upper="0.5" effort="100" velocity="2.0"/>
    </joint>

    <!-- Neck Joint: Torso to Head -->
    <joint name="neck_joint" type="continuous">
        <parent link="torso"/>
        <child link="head"/>
        <origin xyz="0 0 0.25"/>
        <axis xyz="0 1 0"/>
    </joint>

    <!-- Left Shoulder Joint -->
    <joint name="left_shoulder_joint" type="revolute">
        <parent link="torso"/>
        <child link="left_upper_arm"/>
        <origin xyz="0.09 0 0.20"/>
        <axis xyz="0 0 1"/>
        <limit lower="-3.14" upper="3.14" effort="30" velocity="5.0"/>
    </joint>

    <!-- Left Elbow Joint -->
    <joint name="left_elbow_joint" type="revolute">
        <parent link="left_upper_arm"/>
        <child link="left_lower_arm"/>
        <origin xyz="0 0 -0.25"/>
        <axis xyz="1 0 0"/>
        <limit lower="-2.5" upper="2.5" effort="20" velocity="8.0"/>
    </joint>

    <!-- Left Wrist Joint -->
    <joint name="left_wrist_joint" type="continuous">
        <parent link="left_lower_arm"/>
        <child link="left_hand"/>
        <origin xyz="0 0 -0.22"/>
        <axis xyz="0 0 1"/>
    </joint>

    <!-- Right Shoulder Joint -->
    <joint name="right_shoulder_joint" type="revolute">
        <parent link="torso"/>
        <child link="right_upper_arm"/>
        <origin xyz="-0.09 0 0.20"/>
        <axis xyz="0 0 1"/>
        <limit lower="-3.14" upper="3.14" effort="30" velocity="5.0"/>
    </joint>

    <!-- Right Elbow Joint -->
    <joint name="right_elbow_joint" type="revolute">
        <parent link="right_upper_arm"/>
        <child link="right_lower_arm"/>
        <origin xyz="0 0 -0.25"/>
        <axis xyz="1 0 0"/>
        <limit lower="-2.5" upper="2.5" effort="20" velocity="8.0"/>
    </joint>

    <!-- Right Wrist Joint -->
    <joint name="right_wrist_joint" type="continuous">
        <parent link="right_lower_arm"/>
        <child link="right_hand"/>
        <origin xyz="0 0 -0.22"/>
        <axis xyz="0 0 1"/>
    </joint>

    <!-- Left Hip Joint -->
    <joint name="left_hip_joint" type="revolute">
        <parent link="pelvis"/>
        <child link="left_upper_leg"/>
        <origin xyz="0.05 -0.07 0"/>
        <axis xyz="1 0 0"/>
        <limit lower="-2.0" upper="2.0" effort="100" velocity="5.0"/>
    </joint>

    <!-- Left Knee Joint -->
    <joint name="left_knee_joint" type="revolute">
        <parent link="left_upper_leg"/>
        <child link="left_lower_leg"/>
        <origin xyz="0 0 -0.35"/>
        <axis xyz="1 0 0"/>
        <limit lower="-2.5" upper="0" effort="80" velocity="8.0"/>
    </joint>

    <!-- Left Ankle Joint -->
    <joint name="left_ankle_joint" type="revolute">
        <parent link="left_lower_leg"/>
        <child link="left_foot"/>
        <origin xyz="0 0 -0.35"/>
        <axis xyz="1 0 0"/>
        <limit lower="-1.0" upper="1.0" effort="50" velocity="5.0"/>
    </joint>

    <!-- Right Hip Joint -->
    <joint name="right_hip_joint" type="revolute">
        <parent link="pelvis"/>
        <child link="right_upper_leg"/>
        <origin xyz="0.05 0.07 0"/>
        <axis xyz="1 0 0"/>
        <limit lower="-2.0" upper="2.0" effort="100" velocity="5.0"/>
    </joint>

    <!-- Right Knee Joint -->
    <joint name="right_knee_joint" type="revolute">
        <parent link="right_upper_leg"/>
        <child link="right_lower_leg"/>
        <origin xyz="0 0 -0.35"/>
        <axis xyz="1 0 0"/>
        <limit lower="-2.5" upper="0" effort="80" velocity="8.0"/>
    </joint>

    <!-- Right Ankle Joint -->
    <joint name="right_ankle_joint" type="revolute">
        <parent link="right_lower_leg"/>
        <child link="right_foot"/>
        <origin xyz="0 0 -0.35"/>
        <axis xyz="1 0 0"/>
        <limit lower="-1.0" upper="1.0" effort="50" velocity="5.0"/>
    </joint>

</robot>
```

## 4.4 Using Xacro for Parameterized URDF

Xacro allows you to create reusable and parameterized URDF files:

```xml
<!-- humanoid.xacro -->
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="humanoid_robot">

    <!-- ============= PARAMETERS ============= -->
    <xacro:property name="body_color" value="0.2 0.4 0.8 1.0"/>
    <xacro:property name="metal_color" value="0.7 0.7 0.7 1.0"/>
    <xacro:property name="skin_color" value="0.9 0.8 0.7 1.0"/>

    <!-- Mass parameters -->
    <xacro:property name="torso_mass" value="15.0"/>
    <xacro:property name="head_mass" value="3.0"/>
    <xacro:property name="upper_arm_mass" value="2.0"/>
    <xacro:property name="lower_arm_mass" value="1.5"/>
    <xacro:property name="upper_leg_mass" value="5.0"/>
    <xacro:property name="lower_leg_mass" value="3.5"/>

    <!-- ============= MACROS ============= -->

    <!-- Link macro -->
    <xacro:macro name="cylinder_link" params="name length radius mass color">
        <link name="${name}">
            <visual>
                <geometry>
                    <cylinder length="${length}" radius="${radius}"/>
                </geometry>
                <material name="${color}"/>
            </visual>
            <collision>
                <geometry>
                    <cylinder length="${length}" radius="${radius}"/>
                </geometry>
            </collision>
            <inertial>
                <mass value="${mass}"/>
                <origin xyz="0 0 ${-length/2}"/>
                <inertia ixx="${mass * (3*radius*radius + length*length)/12}"
                         iyy="${mass * (3*radius*radius + length*length)/12}"
                         izz="${mass * radius * radius / 2}"/>
            </inertial>
        </link>
    </xacro:macro>

    <!-- Joint macro -->
    <xacro:macro name="revolute_joint" params="name parent child xyz axis lower upper effort velocity">
        <joint name="${name}" type="revolute">
            <parent link="${parent}"/>
            <child link="${child}"/>
            <origin xyz="${xyz}"/>
            <axis xyz="${axis}"/>
            <limit lower="${lower}" upper="${upper}" effort="${effort}" velocity="${velocity}"/>
        </joint>
    </xacro:macro>

    <!-- Arm macro -->
    <xacro:macro name="arm" params="side">
        <xacro:cylinder_link
            name="${side}_upper_arm"
            length="0.25" radius="0.04"
            mass="${upper_arm_mass}"
            color="body_color"/>

        <xacro:cylinder_link
            name="${side}_lower_arm"
            length="0.22" radius="0.035"
            mass="${lower_arm_mass}"
            color="metal_color"/>

        <link name="${side}_hand">
            <visual>
                <geometry>
                    <box size="0.06 0.02 0.10"/>
                </geometry>
                <material name="skin"/>
            </visual>
            <inertial>
                <mass value="0.5"/>
                <origin xyz="0 0 -0.05"/>
            </inertial>
        </link>
    </xacro:macro>

    <!-- Leg macro -->
    <xacro:macro name="leg" params="side">
        <xacro:cylinder_link
            name="${side}_upper_leg"
            length="0.35" radius="0.06"
            mass="${upper_leg_mass}"
            color="metal_color"/>

        <xacro:cylinder_link
            name="${side}_lower_leg"
            length="0.35" radius="0.05"
            mass="${lower_leg_mass}"
            color="metal_color"/>

        <link name="${side}_foot">
            <visual>
                <geometry>
                    <box size="0.08 0.15 0.04"/>
                </geometry>
                <material name="metal"/>
            </visual>
            <inertial>
                <mass value="1.5"/>
                <origin xyz="0 0 -0.02"/>
            </inertial>
        </link>
    </xacro:macro>

    <!-- ============= ROBOT DEFINITION ============= -->

    <link name="base_link"/>

    <link name="torso">
        <visual>
            <geometry>
                <box size="0.14 0.12 0.35"/>
            </geometry>
            <material name="body_color"/>
        </visual>
        <inertial>
            <mass value="${torso_mass}"/>
            <origin xyz="0 0 0.15"/>
        </inertial>
    </link>

    <link name="head">
        <visual>
            <geometry>
                <sphere radius="0.10"/>
            </geometry>
            <material name="skin"/>
        </visual>
        <inertial>
            <mass value="${head_mass}"/>
        </inertial>
    </link>

    <!-- Create arms -->
    <xacro:arm side="left"/>
    <xacro:arm side="right"/>

    <!-- Create legs -->
    <xacro:leg side="left"/>
    <xacro:leg side="right"/>

    <!-- ============= JOINTS ============= -->

    <joint name="spine_joint" type="revolute">
        <parent link="base_link"/>
        <child link="torso"/>
        <origin xyz="0 0 0.05"/>
        <axis xyz="0 1 0"/>
        <limit lower="-0.5" upper="0.5" effort="100" velocity="2.0"/>
    </joint>

    <joint name="neck_joint" type="continuous">
        <parent link="torso"/>
        <child link="head"/>
        <origin xyz="0 0 0.25"/>
        <axis xyz="0 1 0"/>
    </joint>

    <!-- Left arm joints -->
    <joint name="left_shoulder_joint" type="revolute">
        <parent link="torso"/>
        <child link="left_upper_arm"/>
        <origin xyz="0.09 0 0.20"/>
        <axis xyz="0 0 1"/>
        <limit lower="-3.14" upper="3.14" effort="30" velocity="5.0"/>
    </joint>

    <joint name="left_elbow_joint" type="revolute">
        <parent link="left_upper_arm"/>
        <child link="left_lower_arm"/>
        <origin xyz="0 0 -0.25"/>
        <axis xyz="1 0 0"/>
        <limit lower="-2.5" upper="2.5" effort="20" velocity="8.0"/>
    </joint>

    <!-- Right arm joints -->
    <joint name="right_shoulder_joint" type="revolute">
        <parent link="torso"/>
        <child link="right_upper_arm"/>
        <origin xyz="-0.09 0 0.20"/>
        <axis xyz="0 0 1"/>
        <limit lower="-3.14" upper="3.14" effort="30" velocity="5.0"/>
    </joint>

    <joint name="right_elbow_joint" type="revolute">
        <parent link="right_upper_arm"/>
        <child link="right_lower_arm"/>
        <origin xyz="0 0 -0.25"/>
        <axis xyz="1 0 0"/>
        <limit lower="-2.5" upper="2.5" effort="20" velocity="8.0"/>
    </joint>

</robot>
```

### Converting Xacro to URDF

```bash
# Install xacro if needed
sudo apt install ros-humble-xacro

# Convert xacro to urdf
ros2 run xacro xacro -o robot.urdf robot.xacro

# Or use in launch file
# robot_state_publisher loads xacro directly
```

## 4.5 Visualizing URDF in ROS 2

```python
#!/usr/bin/env python3
"""
URDF visualization node using robot_state_publisher and rviz2.
"""

import launch
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():
    """Generate launch description for URDF visualization."""

    urdf_path = LaunchConfiguration('urdf_path')

    return LaunchDescription([
        # Declare arguments
        DeclareLaunchArgument(
            'urdf_path',
            default_value='$(find my_robot_description)/urdf/humanoid.urdf',
            description='Path to URDF file'
        ),

        # Robot state publisher
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            name='robot_state_publisher',
            parameters=[{
                'robot_description': open(urdf_path).read()
            }],
            output='screen'
        ),

        # Joint state publisher (for GUI)
        Node(
            package='joint_state_publisher',
            executable='joint_state_publisher',
            name='joint_state_publisher',
            parameters=[{
                'use_gui': True
            }],
            output='screen'
        ),

        # RViz2
        Node(
            package='rviz2',
            executable='rviz2',
            name='rviz2',
            arguments=['-d', '$(find my_robot_description)/rviz/urdf.rviz'],
            output='screen'
        ),
    ])
```

## Summary

In this chapter, you learned about:

- URDF structure with links and joints
- Creating complete humanoid robot descriptions
- Using Xacro for parameterized URDF files
- Converting Xacro to URDF
- Visualizing URDF in ROS 2

## Module Summary

Congratulations! You have completed Module 1: The Robotic Nervous System (ROS 2). You now understand:

1. ROS 2 architecture and DDS-based communication
2. Nodes, topics, services, and actions
3. Bridging Python AI agents to ROS controllers
4. URDF for humanoid robot descriptions

## Next Module

Proceed to [Module 2: The Digital Twin](../module-2-digital-twin/) to learn about simulation tools for robotics.
