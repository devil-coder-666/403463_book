---
sidebar_position: 2
---

# Chapter 2: Imitation Learning

## Learning Objectives

By the end of this chapter, you will:

- Collect human demonstrations for robot learning
- Implement behavior cloning algorithms
- Use DAGGER for improved imitation
- Handle distribution shift in imitation learning

## 2.1 Collecting Demonstrations

```python
# Demonstration collection system
class DemonstrationCollector:
    def __init__(self):
        self.observations = []
        self.actions = []

    def collect_demonstration(self, robot, num_episodes=10):
        for episode in range(num_episodes):
            obs = robot.reset()
            done = False

            while not done:
                # Record observation
                self.observations.append(obs.copy())

                # Get human action (via teleoperation or GUI)
                action = self.get_human_action(robot)

                # Record action
                self.actions.append(action.copy())

                # Execute action
                obs, reward, done = robot.step(action)

        return self.observations, self.actions

    def save_demonstrations(self, filename):
        np.savez(filename,
                 observations=np.array(self.observations),
                 actions=np.array(self.actions))
```

## 2.2 Behavior Cloning

```python
# Behavior cloning policy
import torch
import torch.nn as nn

class BehaviorCloningPolicy(nn.Module):
    def __init__(self, obs_dim, action_dim, hidden_dim=256):
        super().__init__()
        self.network = nn.Sequential(
            nn.Linear(obs_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, action_dim)
        )

    def forward(self, obs):
        return self.network(obs)

    def train_step(self, obs, action, optimizer, criterion):
        pred_action = self(obs)
        loss = criterion(pred_action, action)
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
        return loss.item()
```

## 2.3 DAGGER Algorithm

```python
# DAGGER for improved imitation learning
class DAggerTrainer:
    def __init__(self, policy, expert_policy, env):
        self.policy = policy
        self.expert = expert_policy
        self.env = env

    def dagger_iteration(self, num_rollouts=10):
        # Roll out current policy
        states = []
        expert_actions = []

        for _ in range(num_rollouts):
            obs = self.env.reset()
            done = False

            while not done:
                # Get policy action
                with torch.no_grad():
                    action = self.policy(obs).argmax().item()

                states.append(obs)

                # Get expert action for same state
                expert_action = self.expert.act(obs)

                expert_actions.append(expert_action)
                obs, _, done = self.env.step(action)

        # Train on combined dataset
        self.policy.update(states, expert_actions)

    def train(self, num_iterations=100):
        for i in range(num_iterations):
            self.dagger_iteration()
```

## Summary

Imitation learning enables robots to learn from human demonstrations, bridging the gap between human and robot capabilities.
