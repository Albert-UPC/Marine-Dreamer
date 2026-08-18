# MarineDreamer
Learning Autonomous Underwater Vehicle Control through World-Model Imagination
MarineDreamer

### Learning Autonomous Underwater Vehicle Control through World-Model Imagination

MarineDreamer is a world-model reinforcement learning framework for autonomous underwater vehicle (AUV) trajectory tracking. It investigates whether experience imagined by a learned latent dynamics model can substitute for costly vehicle interaction, and under which interaction budgets and vehicle configurations this substitution is most valuable.

Built on the GPU-accelerated MarineGym simulation platform, the project provides a unified research setting for sample-efficient underwater control across multiple tracking tasks and vehicle embodiments.

> **Core idea:** learn a compact model of vehicle dynamics from interaction, improve the controller using trajectories imagined within that model, and deploy only the lightweight control policy onboard.

## Highlights

- **World-model control for AUVs** - To the best of our knowledge, MarineDreamer is the first latent world-model agent developed and systematically evaluated for underwater vehicle control.
- **Sample-efficient policy learning** - Each collected transition supports many policy updates through imagined trajectories, reducing dependence on expensive or risky vehicle interaction.
- **Budget-resolved evaluation** - Performance is reported throughout training rather than only at the final checkpoint, revealing when imagined experience provides a practical advantage.
- **Cross-vehicle validation without retuning** - A single agent configuration is evaluated across three vehicles with substantially different actuation layouts and control authority.
- **Direct diagnosis of imagined dynamics** - The project measures how far the learned dynamics remains reliable, where prediction error accumulates, and whether model fidelity changes during training.
- **Deployment-oriented design** - Imagination is confined to training. The deployed controller retains only the components required for real-time action generation.

## Research Scope

MarineDreamer is evaluated on four underwater control tasks:

| Task | Objective |
| --- | --- |
| **Hover** | Maintain a stable target pose underwater |
| **Track** | Follow a lemniscate-shaped reference trajectory |
| **TrackCircle** | Follow a circular reference trajectory |
| **TrackSpiral** | Follow a three-dimensional helical reference trajectory |

The evaluation covers three distinct AUV configurations:

- **BlueROV** - a fully actuated, high-control-authority vehicle;
- **BlueROV Heavy** - a heavier fully actuated platform with lower available thrust;
- **iAUV** - an underactuated propeller-and-fin vehicle with substantially lower control authority.

Together, these tasks and vehicles form a controlled testbed for studying how task geometry, vehicle dynamics, and interaction budget shape the value of world-model learning.

## Main Contributions

### 1. MarineDreamer framework

MarineDreamer integrates latent world-model reinforcement learning with large-scale underwater simulation. A recurrent representation of vehicle dynamics is learned from interaction, while the control policy is improved primarily through imagined trajectories. The same configuration is used across all task-vehicle combinations, allowing performance differences to be attributed to the task and vehicle rather than per-case tuning.

### 2. Characterising when imagination pays

The study treats vehicle interaction as a limited resource and evaluates performance as a function of the interaction budget. MarineDreamer shows its strongest benefit when interaction is scarce. The duration of this advantage depends on vehicle control authority: model-free methods catch up sooner on the most highly actuated vehicle, while the world-model advantage persists throughout the evaluated budget on the underactuated vehicle.

Where the advantage holds, it is expressed mainly through **trajectory completion**: MarineDreamer remains within the admissible tracking corridor for longer and completes more of the reference, rather than merely reducing instantaneous tracking error.

### 3. Measuring the imagined world

Rather than inferring model quality only from task return, the project introduces a diagnostic protocol that evaluates learned dynamics directly. Using shared trajectories and open-loop prediction under recorded actions, it measures:

- effective prediction horizon;
- error growth across position, linear velocity, and angular velocity;
- bias in the returns used to train the policy;
- changes in predictive fidelity between selected training checkpoints.

The results show a clear vehicle-dependent prediction horizon. The learned dynamics remains within tolerance for approximately **8-13 steps on BlueROV** and **at least 20 steps in most cases on the lower-authority vehicles**. Across all vehicles, prediction error is concentrated most strongly in the rotational channel.

### 4. Separating model fidelity from policy performance

The analysis shows that late-training performance decline is not accompanied by a measurable contraction of the effective prediction horizon. This cautions against treating world-model accuracy as a complete explanation of downstream control performance and motivates diagnosis of other parts of the learning process.

### 5. Real-time onboard feasibility

The components used to generate imagined experience are required only during training. On an NVIDIA Jetson Orin NX, the deployed policy achieves:

- **1.86 +/- 0.11 ms** single-step inference latency;
- approximately **12%** of the available control period;
- approximately **9.5 W** mean board power;
- a compact runtime footprint suitable for embedded AUV control.

These measurements demonstrate that world-model training does not impose the full computational cost of imagination on the deployed vehicle.

## Evaluation Summary

MarineDreamer is compared with four representative model-free reinforcement learning baselines: **PPO, SAC, DDPG, and DQN**. All methods share the same observations, actions, task definitions, interaction budget, and evaluation protocol.

Key findings include:

- MarineDreamer leads the strongest model-free baseline in **11 of 12** task-vehicle combinations at 0.5 million interaction frames.
- Its median advantage over the strongest model-free baseline decreases as the interaction budget grows, confirming that its primary value lies in the low-data regime.
- Across the full learning curves, MarineDreamer achieves the highest area under the evaluation-return curve in **9 of 12** combinations.
- In separate final-policy evaluations, MarineDreamer obtains the highest mean return in all **12** task-vehicle combinations.
- Control authority, prediction horizon, and the persistence of the model-based advantage follow a consistent ordering across the three vehicles. This is reported as an empirical relationship rather than a causal claim.

## Research Significance

MarineDreamer reframes AUV reinforcement learning around the cost of acquiring experience. Instead of asking only which controller achieves the highest terminal score, it asks:

1. How much real interaction is required to obtain a useful controller?
2. On which vehicles does imagined training provide the greatest benefit?
3. How trustworthy is the learned dynamics over the horizons used for policy optimisation?
4. What remains of the world-model architecture when the controller is deployed onboard?

This perspective is especially relevant to marine infrastructure inspection, where vessel time, weather windows, energy availability, and operational risk place hard limits on data collection.

## Current Scope and Future Work

The current study focuses on nominal vehicle dynamics without ocean-current, payload, or hydrodynamic-coefficient variation. Future work will extend MarineDreamer toward disturbed and partially observed settings, longer-horizon model diagnosis, and further analysis of policy and value-function behaviour during late training.

## Paper

**MarineDreamer: Learning Autonomous Underwater Vehicle Control through World-Model Imagination**

Paper and citation information will be added upon public release.

## Acknowledgements

MarineDreamer is developed on top of MarineGym[MarineGym](https://github.com/Marine-RL/MarineGym), a GPU-accelerated reinforcement learning platform for underwater robotics. MarineGym builds upon [OmniDrones](https://github.com/btx0424/OmniDrones) and [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac-sim).

## Contact

For research collaboration or questions about the project, please contact the authors through the repository issue tracker.
