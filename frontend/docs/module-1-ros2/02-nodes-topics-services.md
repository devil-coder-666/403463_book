---
sidebar_position: 2
---

# Chapter 2: Nodes, Topics, Services, and Actions

## Learning Objectives

By the end of this chapter, you will:

- Understand the concept of ROS 2 nodes and how to create them
- Master topic-based communication (publish-subscribe)
- Learn service-based communication (request-response)
- Understand actions for long-running tasks
- Know when to use each communication pattern

## 2.1 Understanding ROS 2 Nodes

A **node** is a fundamental computational unit in ROS 2. Each node should be responsible for a single module of functionality (e.g., controlling wheel motors, processing laser scanner data).

### Node Characteristics

- **Lightweight**: Nodes can be simple or complex, but should be focused
- **Executable**: Nodes are typically run as separate processes
- **Discoverable**: Nodes can find each other through DDS discovery
- **Configurable**: Nodes can be configured via parameters

### Creating a Node

```python
#!/usr/bin/env python3
"""
Example node demonstrating various ROS 2 concepts.
"""

import rclpy
from rclpy.node import Node
from rclpy.parameter import Parameter
from std_msgs.msg import String
from std_srvs.srv import Trigger
from geometry_msgs.msg import Twist
import time


class RobotController(Node):
    """
    A comprehensive robot controller node demonstrating
    topics, services, and actions.
    """

    def __init__(self):
        super().__init__('robot_controller')

        # Parameters
        self.declare_parameter('max_speed', 1.0)
        self.max_speed = self.get_parameter('max_speed').value

        # Topic: Publisher (publishing velocity commands)
        self.cmd_vel_publisher = self.create_publisher(
            Twist,
            'cmd_vel',
            10
        )

        # Topic: Subscriber (listening to sensor data)
        self.sensor_subscription = self.create_subscription(
            String,
            'sensor_data',
            self.sensor_callback,
            10
        )

        # Service: Server (provide services to other nodes)
        self.emergency_stop_srv = self.create_service(
            Trigger,
            'emergency_stop',
            self.handle_emergency_stop
        )

        # Service: Client (call services from other nodes)
        self.get_status_client = self.create_client(
            Trigger,
            'get_robot_status'
        )

        # Timer for periodic tasks
        self.timer = self.create_timer(0.1, self.timer_callback)

        # State variables
        self.is_emergency_stopped = False
        self.message_count = 0

        self.get_logger().info('Robot Controller initialized')

    def sensor_callback(self, msg):
        """Callback for processing incoming sensor data."""
        self.message_count += 1
        self.get_logger().debug(f'Received sensor data: {msg.data}')

    def handle_emergency_stop(self, request, response):
        """Handle emergency stop service requests."""
        self.is_emergency_stopped = True
        response.success = True
        response.message = 'Emergency stop activated'
        self.get_logger().warning('Emergency stop activated!')
        return response

    def timer_callback(self):
        """Periodic callback for sending commands."""
        if not self.is_emergency_stopped:
            cmd = Twist()
            cmd.linear.x = self.max_speed * 0.5
            cmd.angular.z = 0.0
            self.cmd_vel_publisher.publish(cmd)

    def call_status_service(self):
        """Call the get_robot_status service."""
        if not self.get_status_client.wait_for_service(timeout_sec=1.0):
            self.get_logger().error('Status service not available')
            return

        request = Trigger.Request()
        future = self.get_status_client.call_async(request)
        rclpy.spin_until_future_complete(self, future)

        if future.result().success:
            self.get_logger().info(f'Robot status: {future.result().message}')


def main(args=None):
    """Main entry point for the robot controller node."""
    rclpy.init(args=args)

    controller = RobotController()

    try:
        rclpy.spin(controller)
    except KeyboardInterrupt:
        pass
    finally:
        controller.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

## 2.2 Topics (Publish-Subscribe)

Topics are the primary communication mechanism in ROS 2. They implement a **publish-subscribe** pattern where:

- **Publishers** send messages to a topic
- **Subscribers** receive messages from a topic
- Multiple publishers and subscribers can use the same topic

### When to Use Topics

- Continuous data streams (sensor data, odometry)
- Many-to-many communication
- Real-time data distribution
- When decoupled communication is needed

### Topic Communication Example

```python
# Publisher Node
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
from sensor_msgs.msg import JointState

class SensorPublisher(Node):
    def __init__(self):
        super().__init__('sensor_publisher')
        self.publisher_ = self.create_publisher(
            JointState,
            'joint_states',
            10
        )
        self.timer = self.create_timer(0.01, self.publish_joint_states)

    def publish_joint_states(self):
        msg = JointState()
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.name = ['joint1', 'joint2', 'joint3']
        msg.position = [0.0, 0.0, 0.0]
        msg.velocity = [0.0, 0.0, 0.0]
        self.publisher_.publish(msg)


# Subscriber Node
class SensorSubscriber(Node):
    def __init__(self):
        super().__init__('sensor_subscriber')
        self.subscription = self.create_subscription(
            JointState,
            'joint_states',
            self.listener_callback,
            10
        )

    def listener_callback(self, msg):
        self.get_logger().info(f'Joint positions: {msg.position}')
```

### Topic Command Line Tools

```bash
# List all active topics
ros2 topic list

# Get topic type
ros2 topic type /joint_states

# Echo topic messages
ros2 topic echo /joint_states

# Publish to a topic
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"

# Get topic information
ros2 topic info /joint_states
```

## 2.3 Services (Request-Response)

Services implement a **synchronous request-response** pattern. Unlike topics, services are:

- **Bidirectional**: Client sends request, server responds
- **Blocking**: Client waits for response
- **One-to-one**: One service call, one response

### When to Use Services

- Query operations (get robot status, check sensor health)
- Configuration changes (set parameters, change modes)
- One-time operations (calibrate sensor, save data)
- When you need a response

### Service Definition (`.srv` file)

```yaml
# GetRobotStatus.srv
---
bool success
string status_message
string current_mode
float32 battery_level
geometry_msgs/PoseStamped current_pose
```

### Service Server and Client

```python
# Service Server
from robot_control.srv import GetRobotStatus
from geometry_msgs.msg import PoseStamped

class StatusService(Node):
    def __init__(self):
        super().__init__('status_service')
        self.srv = self.create_service(
            GetRobotStatus,
            'get_robot_status',
            self.handle_status_request
        )

    def handle_status_request(self, request, response):
        response.success = True
        response.status_message = 'Robot operational'
        response.current_mode = 'autonomous'
        response.battery_level = 0.85

        pose = PoseStamped()
        pose.pose.position.x = 1.0
        pose.pose.position.y = 2.0
        response.current_pose = pose

        return response


# Service Client
class StatusClient(Node):
    def __init__(self):
        super().__init__('status_client')
        self.client = self.create_client(
            GetRobotStatus,
            'get_robot_status'
        )

    def get_status(self):
        if not self.client.wait_for_service(timeout_sec=1.0):
            self.get_logger().error('Service unavailable')
            return None

        request = GetRobotStatus.Request()
        future = self.client.call_async(request)

        # In practice, use callbacks for async handling
        rclpy.spin_until_future_complete(self, future)
        return future.result()
```

### Service Command Line Tools

```bash
# List available services
ros2 service list

# Get service type
ros2 service type /get_robot_status

# Call a service
ros2 service call /get_robot_status robot_control/srv/GetRobotStatus

# Find services of a type
ros2 service find robot_control/srv/GetRobotStatus
```

## 2.4 Actions (Goal-Based Tasks)

Actions are designed for **long-running tasks** that:

- Take significant time to complete
- Need progress feedback
- Can be preempted (canceled)
- Need goal acknowledgment

### Action Components

- **Goal**: The task to be accomplished
- **Feedback**: Progress updates during execution
- **Result**: Final outcome when goal completes

### When to Use Actions

- Navigation to a target pose
- Grasping an object
- Performing a complex manipulation
- Any task taking more than a few hundred milliseconds

### Action Definition (`.action` file)

```yaml
# NavigateToPose.action
geometry_msgs/PoseStamped target_pose
---
bool success
string message
---
float32 progress
geometry_msgs/PoseStamped current_pose
```

### Action Implementation

```python
# Action Server
import rclpy
from rclpy.action import ActionServer
from geometry_msgs.msg import PoseStamped
from nav2_msgs.action import NavigateToPose

class NavigationServer(Node):
    def __init__(self):
        super().__init__('navigation_server')
        self._action_server = ActionServer(
            self,
            NavigateToPose,
            'navigate_to_pose',
            self.execute_callback
        )

    def execute_callback(self, goal_handle):
        self.get_logger().info('Executing navigation goal')

        feedback_msg = NavigateToPose.Feedback()
        result = NavigateToPose.Result()

        # Simulate navigation with progress updates
        for i in range(100):
            goal_handle.publish_feedback(feedback_msg)
            time.sleep(0.1)
            feedback_msg.progress = i / 100.0

        result.success = True
        result.message = 'Navigation completed'
        goal_handle.succeed(result)

        return result


# Action Client
class NavigationClient(Node):
    def __init__(self):
        super().__init__('navigation_client')
        self._action_client = ActionClient(
            self,
            NavigateToPose,
            'navigate_to_pose'
        )

    def send_goal(self, x, y):
        goal_msg = NavigateToPose.Goal()
        goal_msg.target_pose.header.frame_id = 'map'
        goal_msg.target_pose.pose.position.x = x
        goal_msg.target_pose.pose.position.y = y

        self._action_client.wait_for_server()
        future = self._action_client.send_goal_async(
            goal_msg,
            feedback_callback=self.feedback_callback
        )

        return future

    def feedback_callback(self, feedback_msg):
        progress = feedback_msg.feedback.progress
        self.get_logger().info(f'Navigation progress: {progress:.1%}')
```

### Action Command Line Tools

```bash
# List action servers
ros2 action list

# Send an action goal
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose "{target_pose: {header: {frame_id: 'map'}, pose: {position: {x: 1.0, y: 2.0}}}}"

# Get action info
ros2 action info /navigate_to_pose
```

## 2.5 Choosing the Right Communication Pattern

| Pattern | Use Case | Latency | Coupling |
|---------|----------|---------|----------|
| **Topic** | Continuous data streams | Low | Loose |
| **Service** | One-time requests | Medium | Tight |
| **Action** | Long-running tasks | Variable | Loose |

### Decision Guide

1. **Is it a continuous stream?** → Use Topics
2. **Is it a quick query or command?** → Use Services
3. **Does it take time and need feedback?** → Use Actions

## Summary

In this chapter, you learned about:

- ROS 2 nodes and their role in the system
- Topic-based publish-subscribe communication
- Service-based request-response communication
- Action-based goal-oriented tasks
- When to use each communication pattern

## Exercises

1. Create a node that publishes temperature readings every second
2. Implement a service that returns the current time
3. Create an action server that simulates a 10-second task with progress updates

## Next Chapter

Proceed to [Chapter 3: Bridging Python AI Agents to ROS Controllers](./rclpy-integration) to learn how to integrate AI agents with ROS 2.
