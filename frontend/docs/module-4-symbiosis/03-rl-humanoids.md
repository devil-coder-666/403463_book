---
sidebar_position: 3
---

# Chapter 3: Reinforcement Learning for Humanoids

## Learning Objectives

By the end of this chapter, you will:

- Design reward functions for humanoid tasks
- Implement stable policies for bipedal locomotion
- Handle contact dynamics in humanoid RL
- Transfer policies from simulation to reality

## 3.1 Humanoid Reward Design

```python
# Humanoid reward function
class HumanoidReward:
    def __init__(self):
        # Weight for each reward component
        self.w_velocity = 0.5
        self.w_posture = 0.3
        self.w_energy = 0.1
        self.w_foot_contact = 0.1
        self.w_fall_penalty = -100.0

    def compute_reward(self, state, action, next_state):
        # Velocity tracking reward
        vel_reward = self.velocity_tracking_reward(next_state)

        # Posture reward (upright orientation)
        posture_reward = self.posture_reward(next_state)

        # Energy efficiency reward
        energy_reward = -0.1 * np.sum(action ** 2)

        # Foot contact reward
        contact_reward = self.foot_contact_reward(next_state)

        # Fall penalty
        if self.is_fallen(next_state):
            return self.w_fall_penalty

        total_reward = (
            self.w_velocity * vel_reward +
            self.w_posture * posture_reward +
            self.w_energy * energy_reward +
            self.w_foot_contact * contact_reward
        )

        return total_reward

    def velocity_tracking_reward(self, state):
        # Reward for moving in desired direction
        desired_velocity = np.array([0.8, 0, 0])  # Move forward
        actual_velocity = state.velocity
        return -np.linalg.norm(desired_velocity - actual_velocity)

    def posture_reward(self, state):
        # Reward for keeping torso upright
        torso_orientation = state.torso_quaternion
        up_vector = np.array([0, 0, 1])
        torso_up = quaternion_apply(torso_orientation, up_vector)
        return np.dot(torso_up, up_vector)

    def foot_contact_reward(self, state):
        # Reward for proper foot placement
        left_contact = state.left_foot_contact
        right_contact = state.right_foot_contact
        return left_contact + right_contact

    def is_fallen(self, state):
        # Check if robot has fallen
        torso_height = state.torso_position[2]
        return torso_height < 0.4  # Torso too close to ground
```

## 3.2 Bipedal Locomotion Policy

```python
# PPO for humanoid locomotion
import torch
import torch.nn as nn
from torch.distributions import Normal

class HumanoidPolicy(nn.Module):
    def __init__(self, obs_dim, action_dim, hidden_dim=512):
        super().__init__()
        self.actor = nn.Sequential(
            nn.Linear(obs_dim, hidden_dim),
            nn.Tanh(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.Tanh(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.Tanh(),
            nn.Linear(hidden_dim, action_dim * 2)  # mean and std
        )
        self.log_std = nn.Parameter(torch.zeros(action_dim))

    def forward(self, obs):
        x = self.actor(obs)
        mean, std = x[..., :39], torch.exp(self.log_std)
        dist = Normal(mean, std)
        return dist

class HumanoidCritic(nn.Module):
    def __init__(self, obs_dim, hidden_dim=512):
        super().__init__()
        self.network = nn.Sequential(
            nn.Linear(obs_dim, hidden_dim),
            nn.Tanh(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.Tanh(),
            nn.Linear(hidden_dim, 1)
        )

    def forward(self, obs):
        return self.network(obs)
```

## 3.3 Sim-to-Real Transfer

```python
# Domain randomization for sim-to-real
class DomainRandomizer:
    def __init__(self):
        self.params = {
            'mass_scale': (0.9, 1.1),
            'friction_scale': (0.8, 1.2),
            'joint_friction_scale': (0.8, 1.2),
            'delay_ms': (0, 10),
            'noise_std': (0, 0.01)
        }

    def randomize(self):
        # Sample random parameters
        randomized = {}
        for param, (low, high) in self.params.items():
            scale = np.random.uniform(low, high)
            if 'delay' in param:
                randomized[param] = int(scale)
            else:
                randomized[param] = scale
        return randomized

    def apply_to_simulation(self, sim, params):
        # Apply randomized parameters to simulation
        for param, value in params.items():
            if 'mass' in param:
                sim.set_body_mass(value)
            elif 'friction' in param:
                sim.set_surface_friction(value)
            elif 'delay' in param:
                sim.set_control_delay(value)
```

## Summary

Reinforcement learning enables humanoid robots to learn complex behaviors like bipedal locomotion through trial and error.
