---
sidebar_position: 3
---

# Chapter 3: Bridging Python AI Agents to ROS Controllers

## Learning Objectives

By the end of this chapter, you will:

- Understand how to bridge Python AI agents with ROS 2 controllers
- Implement custom ROS 2 interfaces for AI communication
- Create action servers and clients for AI-driven robotics
- Handle real-time constraints in AI-robot integration

## 3.1 Introduction to AI-Robot Integration

Bridging AI agents with ROS 2 controllers enables robots to make intelligent decisions based on sensor data and execute those decisions through the robot's control systems.

```
┌─────────────────────────────────────────────────────────────────┐
│                    AI-Robot Integration Layer                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐      ┌──────────────────┐      ┌──────────┐  │
│   │  Perception │─────▶│  AI Agent        │─────▶│ Control  │  │
│   │  (Sensors)  │      │  (Decision Maker)│      │ (Motors) │  │
│   └─────────────┘      └──────────────────┘      └──────────┘  │
│          │                      │                      │        │
│          └──────────────────────┼──────────────────────┘        │
│                                 │                               │
│                          ┌──────▼──────┐                        │
│                          │  ROS 2      │                        │
│                          │  Middleware │                        │
│                          └─────────────┘                        │
└─────────────────────────────────────────────────────────────────┘
```

## 3.2 Creating Custom Messages

Custom messages enable AI agents to communicate with robot controllers using domain-specific data structures.

### Custom Message Definition

```python
# sensor_msgs/msg/SensorData.py (auto-generated from .msg file)
"""
Custom message for sensor data from AI perception system.
"""

from std_msgs.msg import Header
from geometry_msgs.msg import PoseArray
from builtin_interfaces.msg import Time

class PerceptionResult:
    def __init__(
        self,
        header: Header,
        detected_objects: list,
        confidence_scores: list,
        pose_estimates: PoseArray,
        processing_time: float,
        timestamp: Time
    ):
        self.header = header
        self.detected_objects = detected_objects
        self.confidence_scores = confidence_scores
        self.pose_estimates = pose_estimates
        self.processing_time = processing_time
        self.timestamp = timestamp
```

### Command Message Definition

```python
# robot_control_msgs/msg/Command.py
"""
Command message for AI-generated control commands.
"""

from std_msgs.msg import Header
from geometry_msgs.msg import Twist
from enum import IntEnum


class CommandType(IntEnum):
    VELOCITY = 0
    POSITION = 1
    TRAJECTORY = 2
    GRIPPER = 3
    EMERGENCY_STOP = 4


class RobotCommand:
    def __init__(
        self,
        header: Header,
        command_type: CommandType,
        velocity: Twist,
        position: Pose = None,
        trajectory: Trajectory = None,
        gripper_command: GripperCommand = None,
        priority: int = 0,
        timeout: float = 1.0
    ):
        self.header = header
        self.command_type = command_type
        self.velocity = velocity
        self.position = position
        self.trajectory = trajectory
        self.gripper_command = gripper_command
        self.priority = priority
        self.timeout = timeout
```

## 3.3 AI Perception Node

This node receives sensor data and publishes perception results for the AI agent:

```python
#!/usr/bin/env python3
"""
AI Perception Node - Processes sensor data and publishes perception results.
"""

import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile, ReliabilityPolicy, DurabilityPolicy
from sensor_msgs.msg import Image, LaserScan, PointCloud2
from perception_msgs.msg import PerceptionResult, BoundingBox, ObjectDetection
from cv_bridge import CvBridge
import numpy as np


class PerceptionNode(Node):
    """
    Processes sensor data and generates perception results for AI decision making.
    """

    def __init__(self):
        super().__init__('ai_perception_node')

        # Initialize CV bridge for image processing
        self.bridge = CvBridge()

        # QoS profile for perception data (reliable, transient local)
        perception_qos = QoSProfile(
            reliability=ReliabilityPolicy.RELIABLE,
            durability=DurabilityPolicy.TRANSIENT_LOCAL,
            depth=10
        )

        # Publishers for perception results
        self.result_publisher = self.create_publisher(
            PerceptionResult,
            '/perception/results',
            perception_qos
        )

        # Subscribers for sensor data
        self.camera_sub = self.create_subscription(
            Image,
            '/camera/color/image_raw',
            self.camera_callback,
            10
        )

        self.lidar_sub = self.create_subscription(
            LaserScan,
            '/scan',
            self.lidar_callback,
            10
        )

        self.pointcloud_sub = self.create_subscription(
            PointCloud2,
            '/depth_registered/points',
            self.pointcloud_callback,
            10
        )

        # Timer for processing rate
        self.timer = self.create_timer(0.1, self.process_queue)

        # Processing queue
        self.latest_data = {
            'image': None,
            'lidar': None,
            'pointcloud': None
        }

        self.get_logger().info('AI Perception Node initialized')

    def camera_callback(self, msg):
        """Process camera image data."""
        try:
            cv_image = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
            self.latest_data['image'] = cv_image
        except Exception as e:
            self.get_logger().error(f'Camera processing error: {e}')

    def lidar_callback(self, msg):
        """Process LIDAR scan data."""
        self.latest_data['lidar'] = msg

    def pointcloud_callback(self, msg):
        """Process point cloud data."""
        self.latest_data['pointcloud'] = msg

    def process_queue(self):
        """Process queued sensor data and publish perception results."""
        if all(v is None for v in self.latest_data.values()):
            return  # No data to process

        import time
        start_time = time.time()

        # Simulate AI perception processing
        detection_result = self.run_perception()

        # Publish result
        self.result_publisher.publish(detection_result)

        processing_time = time.time() - start_time
        self.get_logger().info(f'Processing time: {processing_time:.3f}s')

    def run_perception(self) -> PerceptionResult:
        """Run AI perception on the latest sensor data."""
        from std_msgs.msg import Header
        from geometry_msgs.msg import PoseArray

        # Create header
        header = Header()
        header.stamp = self.get_clock().now().to_msg()
        header.frame_id = 'base_link'

        # Simulated detection results (in practice, use ML model)
        detected_objects = ['person', 'table', 'cup']
        confidence_scores = [0.95, 0.85, 0.72]

        # Create pose estimates
        pose_array = PoseArray()
        pose_array.header = header
        # Add pose estimates for each object...

        # Create perception result
        result = PerceptionResult()
        result.header = header
        result.detected_objects = detected_objects
        result.confidence_scores = confidence_scores
        result.pose_estimates = pose_array
        result.processing_time = 0.05
        result.timestamp = header.stamp

        return result


def main(args=None):
    rclpy.init(args=args)
    node = PerceptionNode()

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

## 3.4 AI Decision Agent

The AI agent processes perception results and makes decisions:

```python
#!/usr/bin/env python3
"""
AI Decision Agent - Makes intelligent decisions based on perception.
"""

import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile, ReliabilityPolicy, DurabilityPolicy
from perception_msgs.msg import PerceptionResult
from robot_control_msgs.msg import RobotCommand, CommandType
from geometry_msgs.msg import Twist, Pose
from enum import IntEnum
from dataclasses import dataclass
from typing import List, Optional
import numpy as np


class TaskPriority(IntEnum):
    EMERGENCY = 0
    SAFETY = 1
    NAVIGATION = 2
    MANIPULATION = 3
    OBSERVATION = 4


@dataclass
class DetectedObject:
    label: str
    confidence: float
    position: np.ndarray
    size: np.ndarray


class AIDecisionAgent(Node):
    """
    AI Agent that processes perception results and generates control commands.
    """

    def __init__(self):
        super().__init__('ai_decision_agent')

        # QoS profiles
        perception_qos = QoSProfile(
            reliability=ReliabilityPolicy.RELIABLE,
            depth=10
        )

        command_qos = QoSProfile(
            reliability=ReliabilityPolicy.RELIABLE,
            durability=DurabilityPolicy.TRANSIENT_LOCAL,
            depth=10
        )

        # Subscribers
        self.perception_sub = self.create_subscription(
            PerceptionResult,
            '/perception/results',
            self.perception_callback,
            perception_qos
        )

        # Publishers
        self.command_pub = self.create_publisher(
            RobotCommand,
            '/robot/commands',
            command_qos
        )

        # State
        self.current_state = 'IDLE'
        self.target_object = None
        self.nav_target = None

        # Decision parameters
        self.confidence_threshold = 0.7
        self.safety_distance = 0.5

        self.get_logger().info('AI Decision Agent initialized')

    def perception_callback(self, msg: PerceptionResult):
        """Process perception results and make decisions."""
        objects = self.parse_perception(msg)

        # Update current state based on perception
        decision = self.make_decision(objects)

        if decision:
            self.publish_command(decision)

    def parse_perception(self, msg: PerceptionResult) -> List[DetectedObject]:
        """Parse perception message into object list."""
        objects = []
        for i, label in enumerate(msg.detected_objects):
            obj = DetectedObject(
                label=label,
                confidence=msg.confidence_scores[i],
                position=np.array([0.0, 0.0, 0.0]),  # Parse from pose
                size=np.array([0.1, 0.1, 0.1])
            )
            objects.append(obj)
        return objects

    def make_decision(self, objects: List[DetectedObject]) -> Optional[RobotCommand]:
        """Make a control decision based on perceived objects."""
        from std_msgs.msg import Header

        # Safety check - emergency stop if person too close
        for obj in objects:
            if obj.label == 'person' and obj.confidence > 0.8:
                distance = np.linalg.norm(obj.position)
                if distance < self.safety_distance:
                    self.current_state = 'SAFETY_STOP'
                    return self.create_emergency_stop()

        # Decision logic based on task
        if self.current_state == 'IDLE':
            # Look for target objects
            for obj in objects:
                if obj.confidence > self.confidence_threshold:
                    self.current_state = 'APPROACHING'
                    return self.create_approach_command(obj)

        elif self.current_state == 'APPROACHING':
            # Check if close enough to manipulate
            if self.target_object:
                distance = np.linalg.norm(self.target_object.position)
                if distance < 0.3:
                    self.current_state = 'READY_TO_GRASP'
                    return self.create_grasp_command()

        return None

    def create_emergency_stop(self) -> RobotCommand:
        """Create emergency stop command."""
        from std_msgs.msg import Header

        header = Header()
        header.stamp = self.get_clock().now().to_msg()

        cmd = RobotCommand()
        cmd.header = header
        cmd.command_type = CommandType.EMERGENCY_STOP
        cmd.priority = TaskPriority.SAFETY
        cmd.timeout = 0.0

        return cmd

    def create_approach_command(self, obj: DetectedObject) -> RobotCommand:
        """Create command to approach an object."""
        from std_msgs.msg import Header
        from geometry_msgs.msg import Twist

        header = Header()
        header.stamp = self.get_clock().now().to_msg()

        cmd = RobotCommand()
        cmd.header = header
        cmd.command_type = CommandType.VELOCITY
        cmd.priority = TaskPriority.NAVIGATION
        cmd.timeout = 2.0

        # Calculate approach velocity
        direction = obj.position / np.linalg.norm(obj.position)
        speed = 0.3

        cmd.velocity = Twist()
        cmd.velocity.linear.x = float(direction[0] * speed)
        cmd.velocity.linear.y = float(direction[1] * speed)
        cmd.velocity.angular.z = 0.0

        self.target_object = obj

        return cmd

    def create_grasp_command(self) -> RobotCommand:
        """Create command to grasp an object."""
        from std_msgs.msg import Header
        from robot_control_msgs.msg import GripperCommand

        header = Header()
        header.stamp = self.get_clock().now().to_msg()

        cmd = RobotCommand()
        cmd.header = header
        cmd.command_type = CommandType.GRIPPER
        cmd.priority = TaskPriority.MANIPULATION
        cmd.timeout = 5.0

        gripper_cmd = GripperCommand()
        gripper_cmd.position = 0.0  # Closed position
        gripper_cmd.effort = 10.0
        cmd.gripper_command = gripper_cmd

        return cmd

    def publish_command(self, cmd: RobotCommand):
        """Publish a command to the robot controller."""
        self.command_pub.publish(cmd)
        self.get_logger().info(
            f'Published command: type={cmd.command_type}, priority={cmd.priority}'
        )


def main(args=None):
    rclpy.init(args=args)
    agent = AIDecisionAgent()

    try:
        rclpy.spin(agent)
    except KeyboardInterrupt:
        pass
    finally:
        agent.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

## 3.5 Robot Controller Node

The controller that executes AI commands:

```python
#!/usr/bin/env python3
"""
Robot Controller Node - Executes AI-generated commands.
"""

import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile, ReliabilityPolicy
from robot_control_msgs.msg import RobotCommand, CommandType, GripperCommand
from geometry_msgs.msg import Twist
from std_srvs.srv import Trigger, Trigger_Request, Trigger_Response
import math


class RobotController(Node):
    """
    Executes commands received from AI decision agent.
    """

    def __init__(self):
        super().__init__('robot_controller')

        # Command subscription
        command_qos = QoSProfile(
            reliability=ReliabilityPolicy.RELIABLE,
            depth=10
        )

        self.command_sub = self.create_subscription(
            RobotCommand,
            '/robot/commands',
            self.command_callback,
            command_qos
        )

        # Velocity publisher (to hardware interface)
        self.cmd_vel_pub = self.create_publisher(
            Twist,
            '/cmd_vel',
            10
        )

        # Status service
        self.status_srv = self.create_service(
            Trigger,
            'get_robot_status',
            self.handle_status_request
        )

        # State
        self.current_command = None
        self.is_emergency_stopped = False
        self.battery_level = 0.85
        self.current_pose = {'x': 0.0, 'y': 0.0, 'theta': 0.0}

        # Control parameters
        self.max_linear_velocity = 0.5
        self.max_angular_velocity = 1.0

        self.get_logger().info('Robot Controller initialized')

    def command_callback(self, cmd: RobotCommand):
        """Process incoming commands from AI agent."""
        self.get_logger().info(f'Received command: type={cmd.command_type}')

        if cmd.command_type == CommandType.EMERGENCY_STOP:
            self.handle_emergency_stop()
        elif cmd.command_type == CommandType.VELOCITY:
            self.handle_velocity_command(cmd)
        elif cmd.command_type == CommandType.GRIPPER:
            self.handle_gripper_command(cmd)

    def handle_emergency_stop(self):
        """Execute emergency stop procedure."""
        self.is_emergency_stopped = True

        # Publish zero velocity
        stop_cmd = Twist()
        self.cmd_vel_pub.publish(stop_cmd)

        self.get_logger().warning('Emergency stop executed!')

    def handle_velocity_command(self, cmd: RobotCommand):
        """Execute velocity command."""
        if self.is_emergency_stopped:
            self.get_logger().warn('Cannot execute - emergency stop active')
            return

        velocity = cmd.velocity

        # Clamp velocities to safe limits
        velocity.linear.x = max(-self.max_linear_velocity,
                               min(self.max_linear_velocity, velocity.linear.x))
        velocity.linear.y = max(-self.max_linear_velocity,
                               min(self.max_linear_velocity, velocity.linear.y))
        velocity.angular.z = max(-self.max_angular_velocity,
                                 min(self.max_angular_velocity, velocity.angular.z))

        # Publish velocity command
        self.cmd_vel_pub.publish(velocity)

        # Update pose estimate (simple integration)
        dt = 0.1  # Assume 10Hz control rate
        self.current_pose['x'] += velocity.linear.x * math.cos(self.current_pose['theta']) * dt
        self.current_pose['y'] += velocity.linear.x * math.sin(self.current_pose['theta']) * dt
        self.current_pose['theta'] += velocity.angular.z * dt

    def handle_gripper_command(self, cmd: RobotCommand):
        """Execute gripper command."""
        if cmd.gripper_command:
            self.get_logger().info(
                f'Gripper command: position={cmd.gripper_command.position}, '
                f'effort={cmd.gripper_command.effort}'
            )
            # In practice, send command to gripper hardware...

    def handle_status_request(self, request: Trigger_Request) -> Trigger_Response:
        """Handle status query requests."""
        response = Trigger_Response()
        response.success = True
        response.message = (
            f'Status: {\"Emergency Stop\" if self.is_emergency_stopped else \"Operational\"}, '
            f'Battery: {self.battery_level*100:.0f}%, '
            f'Pose: ({self.current_pose[\"x\"]:.2f}, {self.current_pose[\"y\"]:.2f})'
        )
        return response


def main(args=None):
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

## 3.6 Integration Best Practices

### 1. Latency Management

```python
# Set appropriate QoS for low-latency requirements
low_latency_qos = QoSProfile(
    reliability=ReliabilityPolicy.BEST_EFFORT,
    durability=DurabilityPolicy.VOLATILE,
    depth=1
)
```

### 2. Error Handling

```python
def safe_perception_processing(perception_node):
    try:
        result = perception_node.process()
    except PerceptionError as e:
        perception_node.get_logger().error(f'Perception failed: {e}')
        return None
    return result
```

### 3. Message Validation

```python
from robot_control_msgs.msg import RobotCommand
from rclpy.validation import check_message_type

def validate_command(cmd: RobotCommand) -> bool:
    if not 0 <= cmd.priority <= 10:
        return False
    if cmd.timeout < 0:
        return False
    return True
```

## Summary

In this chapter, you learned about:

- Creating custom ROS 2 messages for AI-robot communication
- Building an AI perception node that processes sensor data
- Implementing an AI decision agent that makes intelligent choices
- Creating a robot controller that executes AI commands
- Best practices for integrating AI with ROS 2

## Exercises

1. Create a custom message for object grasping commands
2. Implement a node that estimates object distance from point cloud data
3. Add obstacle avoidance to the robot controller

## Next Chapter

Proceed to [Chapter 4: URDF for Humanoid Robots](./urdf-humanoids) to learn how to describe humanoid robot kinematics in ROS 2.
