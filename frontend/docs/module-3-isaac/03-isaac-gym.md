---
sidebar_position: 3
---

# Chapter 3: Isaac Gym

## Learning Objectives

By the end of this chapter, you will:

- Understand GPU-accelerated reinforcement learning
- Create training environments in Isaac Gym
- Train policies for robot control
- Deploy trained policies to real robots

## 3.1 Isaac Gym Overview

Isaac Gym enables:

- Thousands of parallel environments on GPU
- End-to-end GPU acceleration
- Fast policy training
- Seamless sim-to-real transfer

## 3.2 Creating a Training Environment

```python
# isaac_gym/envs/humanoid_env.py
import isaacgym
from isaacgym import gymtorch, gymapi
import torch

class HumanoidEnv:
    def __init__(self, config):
        self.gym = isaacgym.initialize(config)
        self.num_envs = config.num_envs
        self.num_obs = 75  # observation dimensions
        self.num_actions = 39  # action dimensions

        # Create environments
        self.create_envs()

        # Get tensor handles
        self.dof_state_tensor = self.gym.acquire_dof_state_tensor(self.sim)
        self.actor_root_tensor = self.gym.acquire_actor_root_state_tensor(self.sim)

    def create_envs(self):
        # Create environments with humanoid robots
        for i in range(self.num_envs):
            env = self.create_environment(i)
            # ...

    def reset(self):
        # Reset environments
        self.gym.refresh_dof_state_tensor(self.sim)
        # Return observations
        return torch.randn(self.num_envs, self.num_obs)

    def step(self, actions):
        # Apply actions
        self.gym.set_dof_actuation_force_tensor(self.sim, actions)
        self.gym.simulate(self.sim)

        # Get observations and rewards
        self.gym.refresh_dof_state_tensor(self.sim)
        self.gym.refresh_actor_root_state_tensor(self.sim)

        return obs, rewards, dones, info

    def train(self):
        # Train policy using PPO or SAC
        from isaacgym import ppo

        policy = ppo.PPO(
            actor_network="Actor",
            critic_network="Critic",
            num_envs=self.num_envs,
            num_obs=self.num_obs,
            num_actions=self.num_actions
        )

        for epoch in range(num_epochs):
            policy.update(self)
```

## 3.3 Training Configuration

```python
# config.yaml for Isaac Gym training
train:
  params:
    seed: 42
    torch_deterministic: true
    cuda: true
    num_envs: 4096
    num_steps: 32
    learning_rate: 3e-4
    clip_range: 0.2
    gamma: 0.99
    gae_lambda: 0.95
    update_epochs: 10
    minibatch_size: 32768
    num_learning_epochs: 8
```

## Summary

Isaac Gym enables fast reinforcement learning training for robot control policies.
