## Description

It's an environment that introduced in Unity ML-Agents Toolkit Documentation - [Making a New Learning Environment](https://github.com/Unity-Technologies/ml-agents/blob/release_19_docs/docs/Learning-Environment-Create-New.md) section.

<img src="https://raw.githubusercontent.com/DevSlem/unity-ml-agents/main/Images/rollerball.webp" width="40%">

## Observation

Observation space size: 8

| Observation | Type |
| :---: | :---: |
| Target Position | 3D Vector |
| Ball Position | 3D Vector |
| Ball Velocity | x, z |

## Action

Action type: Continuos  
Action space size: 2  

| Num | Action |
| :---: | :---: |
| 0 | force to x direction |
| 1 | force to z direction |

## Reward

* Reaching the target (distance between the agent and the target is less equal than 1.42): 1

## Episode Termination

* Reaching the target (distance between the agent and the target is less equal than 1.42)
* Felling off platform