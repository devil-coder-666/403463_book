---
sidebar_position: 4
---

# Chapter 4: Isaac Manipulator

## Learning Objectives

By the end of this chapter, you will:

- Understand Isaac Manipulator capabilities
- Use pre-trained manipulation skills
- Implement grasp planning
- Integrate with ROS 2 control systems

## 4.1 Isaac Manipulator Overview

Isaac Manipulator provides:

- Pre-trained manipulation skills
- GraspNet for object grasping
- Motion planning integration
- Force control capabilities

## 4.2 Using Pre-trained Skills

```python
# Using Isaac Manipulator skills
from isaac.manip.skills import PickPlaceSkill, PushSkill

class ManipulationController:
    def __init__(self):
        self.pick_place = PickPlaceSkill(
            robot_description="package://robot/urdf/humanoid.urdf",
            gripper_name="left_gripper"
        )
        self.push = PushSkill()

    def pick_and_place(self, pick_pose, place_pose):
        # Execute pick and place
        result = self.pick_place.execute(
            target_object_pose=pick_pose,
            place_pose=place_pose
        )
        return result.success

    def push_object(self, push_direction, distance):
        # Execute push manipulation
        result = self.push.execute(
            direction=push_direction,
            distance=distance
        )
        return result.success
```

## 4.3 GraspNet Integration

```python
# GraspNet for grasp planning
from isaac.manip.graspnet import GraspNet

class GraspPlanner:
    def __init__(self):
        self.grasp_net = GraspNet(
            checkpoint="graspnet_checkpoint.pth",
            device="cuda"
        )

    def find_grasps(self, point_cloud, num_grasps=10):
        # Find top-k grasp candidates
        grasps = self.grasp_net.infer(point_cloud)
        return grasps[:num_grasps]

    def select_best_grasp(self, grasps, criteria="force_closure"):
        # Select grasp based on criteria
        scored = [(g, self.score_grasp(g, criteria)) for g in grasps]
        scored.sort(key=lambda x: x[1], reverse=True)
        return scored[0][0]
```

## Summary

Isaac Manipulator provides powerful pre-trained capabilities for robot manipulation tasks.
