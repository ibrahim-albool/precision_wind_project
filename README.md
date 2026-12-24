# UAV Control in Wind

A drone has two flight controllers with different strengths. A small neural network picks which one flies at every moment. Over 1,000 simulated flights with random pushes, it cut the tracking error by a third compared with a single controller. Published at ICUAS 2025.

<p align="center">
  <img src="media/flights.gif" alt="Three flights along the same path. With Controller 0 the push throws the drone far off the path. With Controller 1 the push makes it unstable. With the learned switching it stays close to the path." width="860">
</p>

The grey loop is the path to follow. A push of 15 N hits each drone at 5 seconds. The trail is blue while Controller 0 flies and red while Controller 1 flies. The flights are traced from Figures 3 and 8 of the paper.

[Project page](https://ibrahim-albool.github.io/uav-control-in-wind/) &nbsp;|&nbsp; [Paper (free PDF)](https://escholarship.org/uc/item/834748zd) &nbsp;|&nbsp; [More projects](https://ibrahim-albool.github.io)

## Results

| Test | Controller 0 | Learned switching |
|---|---|---|
| 1,000 random pushes of 10 N, typical tracking error | 0.77 m | **0.51 m** |
| Push of 15 N, largest distance from the path after it | 0.45 m | **0.27 m** |
| Drone twice as heavy as in training, tracking error | 1.18 m | **0.67 m** |

With Controller 1 alone, the drone becomes unstable about 0.2 seconds after the 15 N push starts. All tests are in simulation.

<p align="center">
  <img src="media/distance_from_path.png" alt="Distance from the path over time for the three flights" width="760">
</p>

<p align="center">
  <img src="media/random_pushes.png" alt="Spread of the tracking error over 1,000 random pushes" width="400">
  <img src="media/drone_weight.png" alt="Tracking error for three drone weights" width="400">
</p>

## How it works

1. **Two controllers.** Controller 0 is tuned to follow the path. Controller 1 reacts about three times more strongly and is tuned to resist disturbances. On its own, it can become unstable after a sudden push.
2. **What the policy reads.** The drone's position, the position it should have, and the difference between them. It gets no wind measurements.
3. **What it decides.** Every 0.01 seconds, it picks one of the two controllers.
4. **How it learns.** It trains with PPO, a reinforcement learning method, for 60 million simulation steps. The reward is high near the path. In training, each flight has one 15 N push in a random direction, or none.

## Code

| Path | What it does |
|---|---|
| `environment/step_engine.py` | Switching between the controllers, observations and reward |
| `environment/env_initializer.py` | Push strength, direction and time |
| `geometric_controller/` | Drone model and the two flight controllers |
| `algos/`, `nn/` | PPO training and neural networks |
| `main.py` | Training and testing |
| `LOG_DIRECTORY/from_slurm/6ee620-seed0_04-23-2024/` | Trained policy and training log |

## Running it

```bash
git clone https://github.com/ibrahim-albool/precision_wind_project.git
cd precision_wind_project
pip install -r requirements.txt

# Train a policy
python main.py ppo

# Test the trained policy. It flies seven times and plots each flight.
python main.py eval LOG_DIRECTORY/from_slurm/6ee620-seed0_04-23-2024/actor.pt
```

## Citation

```bibtex
@inproceedings{albool2025adaptive,
  author    = {Albool, Ibrahim and Willis, Andrew and Wolek, Artur and Maity, Dipankar},
  title     = {A Reinforcement Learning Framework to Adaptively Schedule Controllers for {UAVs} Operating Under Harsh Environmental Conditions},
  booktitle = {2025 International Conference on Unmanned Aircraft Systems (ICUAS)},
  pages     = {1124--1131},
  year      = {2025},
  doi       = {10.1109/ICUAS65942.2025.11007841}
}
```

## Credits

The flight controllers in `geometric_controller/` follow the [uav_geometric_control](https://github.com/fdcl-gwu/uav_geometric_control) code of the Flight Dynamics and Control Lab at George Washington University (MIT License, included in that folder). The method is from K. Gamagedara, M. Bisheban, E. Kaufman and T. Lee, *Geometric controls of a quadrotor UAV with decoupled yaw control*, ACC 2019.

The PPO training code in `algos/`, `nn/` and `main.py` is adapted from the Oregon State University [RSS 2020 repository](https://github.com/osudrl/RSS-2020-learning-memory-based-control). It accompanies J. Siekmann, S. Valluri, J. Dao, L. Bermillo, H. Duan, A. Fern and J. Hurst, *[Learning Memory-Based Control for Human-Scale Bipedal Locomotion](https://arxiv.org/abs/2006.02402)*, RSS 2020.

This work was supported by the U.S. Army Small Business Innovation Research Program Office and the Army Research Office under Contract No. W911NF-24-P-0002.
