## Description

It's a standard gridworld environment which is indroduced by *Reinforcement Learning: An Introduction; 2nd Edition. Sec. 6.5; Example 6.6: Cliff Walking*. **This environment is suitable for tabular methods** (e.g., tabular Q-learning), not DRLs.

<img src="https://raw.githubusercontent.com/DevSlem/unity-ml-agents/main/Images/cliffwalking.webp" width="60%">

The gray area indicates "cliff". If the agent steps into the region, then the agent get some penalties. It sends the agent instantly back to the start (not episode termination) and give it a too bad reward.

## Environment

### Observation

Observation space size: 2  
12 x 4 grid world

| Observation | Type | Min | Max |
| :---: | :---: | :---: | :---: |
| Agent Position | 2D Integer Vector | [0, 0] | [11, 3] |

### Action

Action type: Discrete  
Action space size: 4  

| Num | Action |
| :---: | :---: |
| 0 | move to up [0, 1]|
| 1 | move to right [1, 0] |
| 2 | move to down [0, -1] |
| 3 | move to left [-1, 0] |

### Reward

* -1 for each time step
* Reaching the cliff: -100 only

### Starting state

x=0, y=0

### Episode termination

* Reaching the goal (x=11, y=0)

## Side channel

If you want to train with python low level api, you can use a side channel in which you can change some properties.

### FloatPropertiesChannel

#### Properties

* `fixedupdate_per_step_when_training` - control the time step speed. the higher value is, the slower speed is. minimum value is 1.

#### Sample code

```python
from mlagents_envs.environment import UnityEnvironment
from mlagents_envs.side_channel.float_properties_channel import FloatPropertiesChannel

channel = FloatPropertiesChannel()
env = UnityEnvironment(file_name="Windy Gridworld", side_channels=[channel])

channel.set_property("fixedupdate_per_step_when_training", 20)
```