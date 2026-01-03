---
sidebar_position: 1
---

# Chapter 1: ROS 2 Architecture and Philosophy

## Learning Objectives

By the end of this chapter, you will:

- Understand the fundamental design philosophy of ROS 2
- Comprehend the distributed architecture of ROS 2 systems
- Learn about the Data Distribution Service (DDS) and its role in ROS 2
- Understand the differences between ROS 1 and ROS 2

## 1.1 Introduction to ROS 2

The Robot Operating System 2 (ROS 2) is a set of software libraries and tools for building robot applications. It provides hardware abstraction, device drivers, communication infrastructure, tools for visualization, and package management capabilities.

### Key Philosophy

ROS 2 was designed with several core principles in mind:

1. **Decomposition into packages**: ROS 2 applications are organized into packages, which are the fundamental unit for building, testing, and distributing software.

2. **Graph-based communication**: ROS 2 uses a graph model where nodes (computational units) communicate with each other through edges (communication channels).

3. **Language independence**: ROS 2 provides client libraries for multiple programming languages, including C++, Python, and others.

4. **Distributed computing**: ROS 2 supports multi-robot systems and distributed computation across multiple machines.

## 1.2 ROS 2 Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        ROS 2 System                              │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────┐     ┌──────────┐     ┌──────────┐                │
│  │  Node A  │────▶│  Node B  │────▶│  Node C  │                │
│  └──────────┘     └──────────┘     └──────────┘                │
│       │               │               │                         │
│       └───────────────┴───────────────┘                         │
│                       │                                         │
│              ┌────────▼────────┐                                │
│              │  DDS Middleware │                                │
│              └─────────────────┘                                │
│                       │                                         │
│              ┌────────▼────────┐                                │
│              │  Operating      │                                │
│              │  System         │                                │
│              └─────────────────┘                                │
└─────────────────────────────────────────────────────────────────┘
```

### Components

- **Nodes**: Individual computational units that perform specific tasks
- **Topics**: Named buses for asynchronous publish-subscribe communication
- **Services**: Synchronous request-response communication pattern
- **Actions**: Long-running tasks with feedback and preemption capabilities
- **DDS**: The underlying communication middleware

## 1.3 Data Distribution Service (DDS)

ROS 2 uses DDS (Data Distribution Service) as its communication middleware. DDS provides:

- **Publish-subscribe semantics**: Efficient many-to-many communication
- **Quality of Service (QoS) policies**: Control over reliability, durability, and latency
- **Discovery protocol**: Automatic node discovery without central coordination
- **Security**: Built-in authentication, encryption, and access control

### QoS Policies

ROS 2 supports various QoS policies that control message delivery:

```python
# Example: Configure QoS for a publisher
from rclpy.node import Node
from rclpy.qos import QoSProfile, ReliabilityPolicy, DurabilityPolicy

class MyPublisher(Node):
    def __init__(self):
        super().__init__('my_publisher')

        # Create QoS profile with reliable, transient local settings
        qos_profile = QoSProfile(
            reliability=ReliabilityPolicy.RELIABLE,
            durability=DurabilityPolicy.TRANSIENT_LOCAL,
            depth=10
        )

        self.publisher_ = self.create_publisher(
            String,
            'topic',
            qos_profile
        )
```

## 1.4 ROS 1 vs ROS 2

| Feature | ROS 1 | ROS 2 |
|---------|-------|-------|
| Communication | Master-based (roscore) | Decentralized (DDS) |
| Real-time | Limited support | Full support via DDS |
| Security | None | Built-in DDS security |
| Language Support | C++, Python | C++, Python, and more |
| Build System | catkin | colcon +ament |
| Windows Support | Experimental | Official support |

## 1.5 Setting Up a ROS 2 Environment

### Installation

```bash
# Ubuntu 22.04 (Jammy)
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
sudo apt update
sudo apt install ros-humble-ros-base

# Source the environment
source /opt/ros/humble/setup.bash
```

### Creating a Workspace

```bash
# Create workspace
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws

# Initialize workspace
colcon build
source install/setup.bash

# Create a new package
cd src
ros2 pkg create my_robot_pkg --dependencies rclcpp std_msgs
```

## 1.6 Your First ROS 2 Node

Let's create a simple ROS 2 node in Python:

```python
#!/usr/bin/env python3
"""
Minimal ROS 2 Publisher Node
"""

import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class MinimalPublisher(Node):
    """A simple publisher that sends greeting messages."""

    def __init__(self):
        super().__init__('minimal_publisher')

        # Create publisher with QoS depth of 10
        self.publisher_ = self.create_publisher(
            String,
            'greetings',
            10
        )

        # Timer for periodic publishing (every 0.5 seconds)
        self.timer = self.create_timer(0.5, self.timer_callback)
        self.counter = 0

    def timer_callback(self):
        """Callback function called by the timer."""
        msg = String()
        msg.data = f'Hello from ROS 2! Message #{self.counter}'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}"')
        self.counter += 1


def main(args=None):
    """Entry point for the publisher node."""
    rclpy.init(args=args)

    minimal_publisher = MinimalPublisher()

    try:
        rclpy.spin(minimal_publisher)
    except KeyboardInterrupt:
        pass
    finally:
        minimal_publisher.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### Running the Node

```bash
# Terminal 1: Source ROS 2 and run the node
source /opt/ros/humble/setup.bash
ros2 run my_robot_pkg minimal_publisher

# Terminal 2: Listen to the topic
source /opt/ros/humble/setup.bash
ros2 topic echo /greetings
```

## Summary

In this chapter, you learned about:

- The core philosophy and design principles of ROS 2
- The distributed architecture using DDS
- Key differences between ROS 1 and ROS 2
- How to set up a ROS 2 environment
- How to create and run a simple publisher node

## Next Chapter

Proceed to [Chapter 2: Nodes, Topics, Services, and Actions](./nodes-topics-services) to learn about ROS 2's communication patterns.
