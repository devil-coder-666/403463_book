---
sidebar_position: 4
---

# Chapter 4: Human-Robot Interaction (HRI)

## Learning Objectives

By the end of this chapter, you will:

- Design safe physical HRI systems
- Implement transparent robot behavior
- Create natural communication interfaces
- Evaluate HRI effectiveness

## 4.1 Safety in Physical HRI

```python
# Safety controller for physical HRI
class SafetyController:
    def __init__(self, robot):
        self.robot = robot
        self.max_force = 50.0  # Newtons
        self.max_velocity = 1.0  # m/s
        self.safety_distance = 0.5  # meters

    def check_safety(self, target_velocity, current_pose, human_pose):
        # Check velocity limits
        if np.linalg.norm(target_velocity) > self.max_velocity:
            target_velocity = target_velocity / np.linalg.norm(target_velocity) * self.max_velocity

        # Check distance to human
        distance = np.linalg.norm(current_pose - human_pose)
        if distance < self.safety_distance:
            # Slow down or stop near human
            speed_factor = max(0, (distance - 0.1) / self.safety_distance)
            target_velocity = target_velocity * speed_factor

        return target_velocity

    def emergency_stop_if_collision(self, force_reading):
        if np.linalg.norm(force_reading) > self.max_force:
            self.robot.emergency_stop()
            return True
        return False
```

## 4.2 Transparent Robot Behavior

```python
# Intention display for transparency
class IntentionDisplay:
    def __init__(self):
        self.current_intention = None
        self.intention_confidence = 0.0
        self.planned_trajectory = None

    def predict_intention(self, observation):
        # Predict robot's intended action
        intention_probs = self.intention_model.predict(observation)
        self.current_intention = np.argmax(intention_probs)
        self.intention_confidence = intention_probs[self.current_intention]

        return self.current_intention

    def display_intention(self, display_interface):
        # Show intention on robot's display or GUI
        intention_names = ["Reach", "Grasp", "Place", "Walk", "Stop"]

        display_interface.show_text(
            f"Intention: {intention_names[self.current_intention]}",
            f"Confidence: {self.intention_confidence:.1%}"
        )

        if self.planned_trajectory is not None:
            display_interface.show_trajectory(self.planned_trajectory)

    def plan_trajectory(self, goal_pose):
        # Plan trajectory for display
        self.planned_trajectory = self.motion_planner.plan(
            self.robot.current_pose,
            goal_pose
        )
```

## 4.3 Natural Communication

```python
# Voice command interface
class VoiceInterface:
    def __init__(self):
        self.recognizer = SpeechRecognizer()
        self.synthesizer = TextToSpeech()
        self.command_parser = CommandParser()

    def listen_for_command(self):
        audio = self.recognizer.listen()
        text = self.recognizer.recognize(audio)
        return text

    def parse_command(self, text):
        return self.command_parser.parse(text)

    def execute_command(self, command):
        responses = {
            'pick_up': "I'll pick up the object",
            'put_down': "I'll put down what I'm holding",
            'follow_me': "I'll follow you",
            'stop': "Stopping all motion"
        }

        response = responses.get(command, "I didn't understand that command")
        self.synthesizer.speak(response)

        return command
```

## 4.4 HRI Evaluation Metrics

| Metric | Description | Measurement Method |
|--------|-------------|-------------------|
| **Task Success Rate** | Percentage of successful interactions | Task completion tracking |
| **Response Time** | Time to respond to human | Timing measurements |
| **Perceived Safety** | Human's sense of safety | Survey questionnaires |
| **Trust** | Human's trust in robot | Trust scales |
| **Usability** | Ease of interaction | SUS score |

## Summary

Human-Robot Interaction is a multidisciplinary field that combines robotics, psychology, and design to create effective and safe human-robot collaboration.
