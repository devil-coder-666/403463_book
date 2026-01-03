---
sidebar_position: 3
---

# Chapter 3: Sensor Simulation

## Learning Objectives

By the end of this chapter, you will:

- Simulate LIDAR sensors in Gazebo
- Create virtual camera and depth sensors
- Model IMU behavior
- Integrate sensor data with ROS 2

## 3.1 LIDAR Simulation

```xml
<!-- lidar.gazebo -->
<gazebo reference="hokuyo_lidar">
  <sensor type="ray" name="hokuyo_sensor">
    <pose>0 0 0 0 0 0</pose>
    <visualize>false</visualize>
    <ray>
      <scan>
        <horizontal>
          <samples>720</samples>
          <resolution>1</resolution>
          <min_angle>-2.35619</min_angle>
          <max_angle>2.35619</max_angle>
        </horizontal>
        <vertical>
          <samples>1</samples>
          <resolution>0.25</resolution>
          <min_angle>0</min_angle>
          <max_angle>0</max_angle>
        </vertical>
      </scan>
      <range>
        <min>0.1</min>
        <max>30.0</max>
        <resolution>0.01</resolution>
      </range>
      <noise>
        <type>gaussian</type>
        <mean>0.0</mean>
        <stddev>0.01</stddev>
      </noise>
    </ray>
    <plugin name="gazebo_ros_hokuyo" filename="libgazebo_ros_laser.so">
      <topic_name>/scan</topic_name>
      <frame_name>hokuyo_link</frame_name>
    </plugin>
  </sensor>
</gazebo>
```

## 3.2 Depth Camera Simulation

```xml
<!-- depth_camera.gazebo -->
<gazebo reference="depth_camera">
  <sensor type="depth" name="depth_camera_sensor">
    <pose>0 0 0 0 0 0</pose>
    <camera>
      <horizontal_fov>1.047</horizontal_fov>
      <image>
        <width>640</width>
        <height>480</height>
        <format>R8G8B8</format>
      </image>
      <clip>
        <near>0.1</near>
        <far>10.0</far>
      </clip>
    </camera>
    <plugin name="gazebo_ros_depth_camera" filename="libgazebo_ros_depth_camera.so">
      <baseline>0.1</baseline>
      <min_distance>0.1</min_distance>
      <max_distance>10.0</max_distance>
      <camera_name>depth_camera</camera_name>
    </plugin>
  </sensor>
</gazebo>
```

## 3.3 IMU Simulation

```xml
<!-- imu.gazebo -->
<gazebo reference="imu_link">
  <sensor type="imu" name="imu_sensor">
    <always_on>true</always_on>
    <update_rate>100</update_rate>
    <imu>
      <noise>
        <type>gaussian</type>
        <rate>
          <mean>0.0</mean>
          <stddev>2e-4</stddev>
        </rate>
        <accel>
          <mean>0.0</mean>
          <stddev>1.7e-3</stddev>
        </accel>
      </noise>
    </imu>
    <plugin name="gazebo_ros_imu" filename="libgazebo_ros_imu.so">
      <topic_name>imu</topic_name>
      <frame_name>imu_link</frame_name>
    </plugin>
  </sensor>
</gazebo>
```

## Summary

Sensor simulation enables testing of perception algorithms without physical hardware.
