<div align="center">

# Awesome SuperSONIC

### From Motion Tracking to Intention-Aware Whole-Body Control

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome) [![Report v0](https://img.shields.io/badge/Report-v0-294D73?style=flat-square)](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf) [![Related projects](https://img.shields.io/badge/Related_projects-23-147368?style=flat-square)](#projects)

Community reproductions, experiments and open baselines for NVIDIA SuperSONIC on humanoid robots.

English · [简体中文](README_zh-CN.md)

[Paper](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf) · [Project](https://nvlabs.github.io/SuperSONIC/) · [Interactive demo](https://nvlabs.github.io/SuperSONIC/?run=parkingdeck#view-interactive) · [Reproductions](#repro) · [Projects](#projects) · [Results](#results) · [Submit work](#contribute)

</div>

<table>
  <tr>
    <td width="33%" align="center"><a href="https://research.nvidia.com/labs/gear/supersonic/videos/web/ego-nav-e6e7315173bf6306.mp4"><img src="assets/official/ego-nav.gif" width="100%" alt="Unitree G1 · Navigation"></a><br><b>Navigation</b></td>
    <td width="33%" align="center"><a href="https://research.nvidia.com/labs/gear/supersonic/videos/web/ego-terrain-628f37cb5c2ed3c3.mp4"><img src="assets/official/ego-terrain.gif" width="100%" alt="Unitree G1 · Stair climbing"></a><br><b>Stair climbing</b></td>
    <td width="33%" align="center"><a href="https://research.nvidia.com/labs/gear/supersonic/videos/web/ego-door-e37046df32e8a934.mp4"><img src="assets/official/ego-door.gif" width="100%" alt="Unitree G1 · Drawer manipulation"></a><br><b>Drawer manipulation</b></td>
  </tr>
</table>

<p align="center"><sub>Unitree G1 · Clips from <a href="https://nvlabs.github.io/SuperSONIC/#system-1">NVIDIA SuperSONIC</a> · Click a GIF for the full video · Independent index by <a href="https://github.com/LambdaHumanoid">LambdaHumanoid</a></sub></p>

## Agentic Control with SuperSONIC

Both agents use the same perceptive policy and whole-body controller. GPT-6 Astra sends commands through an API. Skydive selects a skill in the graphical interface and marks the target in the camera view.

<table>
  <tr>
    <td width="50%" align="center"><a href="https://research.nvidia.com/labs/gear/supersonic/videos/web/api-delivery-cc31f373711d96d6.mp4"><img src="assets/official/api-delivery.gif" width="100%" alt="Astra directs the G1 to pick up a remote from a bed"></a><br><b>GPT-6 Astra · API</b><br><sub>Multi-room delivery · 8 navigation segments, 5 deliveries · 7.5 min</sub></td>
    <td width="50%" align="center"><a href="https://research.nvidia.com/labs/gear/supersonic/videos/web/gui-sort-e07adeb0bbf0c161.mp4"><img src="assets/official/gui-sort.gif" width="100%" alt="Skydive selects a toy on screen and the G1 picks it up"></a><br><b>Skydive · GUI</b><br><sub>Sorting · 6 objects in 3 categories · 7.7 min</sub></td>
  </tr>
</table>

<p align="center"><sub><a href="https://nvlabs.github.io/SuperSONIC/#agentic">NVIDIA SuperSONIC</a> · Times show actual task duration. Click a GIF for the full video at 3× speed · <a href="https://github.com/LambdaHumanoid/Awesome-skydive-robotics">More Skydive demos</a></sub></p>

## What does the Intention Token add?

Watch the drawer demo above. The G1 shifts its weight as it reaches forward, then keeps its hand on the handle as the drawer slides out. SuperSONIC gives its whole-body controller (System 0) two complementary signals.

- **64D Motion Token** · Encodes how the whole body moves, including the coordinated motion of the torso, legs and arms.
- **32D Intention Token** · Encodes physical targets for that motion. It can specify gripper states, the paths of the hands or the target positions of body links over time.

<p align="center">
  <a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=21"><img src="assets/figures/controller.png" alt="System 0 decodes motion, intention and proprioception into body joint targets" width="100%"></a><br>
  <sub><a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=21">NVIDIA · Fig. 20</a> · Two blue vectors form the 64D motion token. The green vector carries 32D of intention.</sub>
</p>

What difference do hand trajectories make? In a **simulated controller test** on 102 drawer-opening clips, success fell from **94.1% to 52.0%** when the authors withheld the hand trajectories. The controller had always received them during drawer training. [Token definitions (§4.2)](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=22) · [Action dimensions (p. 27)](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=27) · [Ablation (Table 3)](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=38)

> **19 Dec 2026** · NVIDIA has published the [technical report](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf) and demos. The [project page](https://nvlabs.github.io/SuperSONIC/) lists code as *Coming soon*. We found no official SuperSONIC checkpoint linked there.

<a id="paper"></a>

## Original SuperSONIC

**[SuperSONIC: Scaling and Unifying Perceptive Skills for Humanoid Loco-manipulation](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf)**  
Zhengyi Luo, Jinhyung Park, Fernando Castañeda, Chenran Li, Qingwei Ben, Ye Yuan et al. · NVIDIA · 2026-12-18

How can one humanoid walk to a cabinet, open it and carry an object upstairs? In SuperSONIC, a point in the camera image can mean a destination or a handle. The language instruction tells the robot what to do with that point.

<p align="center">
  <a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=37"><img src="assets/figures/skill-loop.png" alt="A robot carries a remote past a sofa on its way to a coffee table" width="100%"></a><br>
  <sub><a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=37">NVIDIA · Fig. 32</a> · To deliver the remote, System 2 selects a waypoint beside the sofa. Systems 1 and 0 guide the robot there.</sub>
</p>

| Layer | What passes between layers | Report |
| --- | --- | --- |
| **System 2** | For long tasks, an agent selects the next skill and specifies its goal. | [§6](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=36) |
| **System 1** | The perceptive policy predicts motion tokens, intention tokens and gripper widths from goals and observations. | [§5](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=25) |
| **System 0** | The controller combines both tokens with proprioception to update 29 joint targets at 50 Hz. | [§4](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=20) |

<a id="repro"></a>

## Community reproductions

**No direct reproduction verified yet.** We count an independent project here when its authors identify a specific SuperSONIC experiment, publish their implementation and show a result. Partial replications and negative results are welcome.

### Three experiments worth reproducing

| Question | Controlled comparison | What to report |
| --- | --- | --- |
| [Can a new controller reuse old demonstrations?](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=61) | Hold the target controller and objects fixed. Compare direct re-encoding against fitted motion tokens. | Pickup success per controller, object count and retries. |
| [Does post-training reduce contact?](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=39) | Replay identical doorway and ramp routes before and after GRPO. Separate scenes seen during training. | Major collisions per run, minor contacts and pauses. |
| [Does tracking error hide falls?](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=37) | Use the same LAFAN1 segments. Report falls separately from pose error on completed clips. | Completion rate and local MPJPE in mm. |

<p align="center">
  <a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=32"><img src="assets/figures/retokenization.png" alt="Direct re-encoding and fitted motion tokens compared in simulated replay" width="100%"></a><br>
  <sub><a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=32">NVIDIA · Fig. 28</a> · The blue and green curves trace the pelvis under the source and target controllers. Fitting the tokens brings the two paths closer.</sub>
</p>

**Why test each controller separately?** [Table 11](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=61) reports 63.3% pickup success on a 30-object subset with direct re-encoding and 86.7% or 96.7% with fitted tokens on two target controllers. The table gives only one direct baseline. Paired runs on each controller would isolate the effect of [retokenization](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=31).

<a id="projects"></a>

## Related open projects (23)

[Controllers and extensions](#controllers) · [Loco-manipulation](#manipulation) · [Evaluation](#evaluation) · [Robot ports](#hardware)

These projects build on [GEAR-SONIC](https://github.com/NVlabs/GR00T-WholeBodyControl) or provide independent controllers for comparison. Each short commit ID links to the revision we inspected. We have not run these experiments.

**Inclusion criteria** · Repositories need at least 20 GitHub stars, with two exceptions for robot ports, SONIC-K1 and SONIC-X2. We reconsider other projects when they reach that threshold.

<a id="controllers"></a>

### Controllers and extensions

<a id="perception"></a>

#### SONIC extensions

| Project | Focus | What to inspect |
| --- | --- | --- |
| [**PMT**](https://github.com/Mondo-Robotics/PMT)<br>[`1a92390`](https://github.com/Mondo-Robotics/PMT/blob/1a92390077d329d22cbcdbf89c4a5c982003fbc8/motion_tracking_rl/networks/official_sonic_actor_critic.py) | Encoder tuning | Check which SONIC encoders stay frozen when switching between training modes. |
| [**ViBe / ORCS**](https://github.com/lok-i/orcs)<br>[`5e2fbab`](https://github.com/lok-i/orcs/blob/5e2fbab94fe59e96336470ea97ab769fbf2d080b/readme.md) | Vision • LoRA | Compare LoRA adaptations of a frozen SONIC tracker for terrain traversal and dodging. |
| [**Anchor 1**](https://github.com/ArchonRobotics/anchor)<br>[`3295445`](https://github.com/ArchonRobotics/anchor/blob/329544575d65952e9825adc61dbc24b330531ed2/examples/offline_inference.py) | Sparse targets • G1 | Compare wrist tracking with sparse pose commands and motion tokens. The policy weights are for noncommercial use. |

#### Alternative controllers

| Project | Focus | What to inspect |
| --- | --- | --- |
| [**SuperMimic**](https://github.com/HybridRobotics/SuperMimic)<br>[`d654454`](https://github.com/HybridRobotics/SuperMimic/blob/d6544542d7fccca325658216f9fc786d1cb52931/src/supermimic/envs/world_model_env.py) | World model | Inspect how a differentiable world model rolls out motions during tracker training. |
| [**ScaleBFM**](https://github.com/zengweishuai/ScaleBFM)<br>[`abd6f17`](https://github.com/zengweishuai/ScaleBFM/blob/abd6f17c02fe0baabc14709feb8d9ea4959aa621/ScaleTrack/scripts/pretrain/rsl_rl/train.py) | Pretraining • G1 | Follow ScaleTrack from retargeted motion clips to policy pretraining in Isaac Lab. |
| [**MimicLite**](https://github.com/Roboparty/MimicLite)<br>[`8976240`](https://github.com/Roboparty/MimicLite/blob/897624097e9385f4a1112ee62f15f4497f07a66b/README.md) | Tracking • G1 | Compare root and local joint errors against SONIC under the same MuJoCo protocol. |
| [**InstantTrack**](https://github.com/Huy-Quang-Dao/instantTrack)<br>[`cf3dfd2`](https://github.com/Huy-Quang-Dao/instantTrack/blob/cf3dfd24312a7b9e27b463634d25581f8e51a85f/src/instanttrack/train.py) | Training time • G1 | Compare training time and tracking failures against SuperMimic on the same 40 LAFAN1 clips. |
| [**GRIT**](https://github.com/mrzuang/GRIT_teleop_deploy)<br>[`5660177`](https://github.com/mrzuang/GRIT_teleop_deploy/blob/5660177cf63f72803367d1e24eb7385a8cdc877c/sim2real/src/runtime/grit_policy.py) | Teleoperation • G1 | Trace reference poses into the ONNX policy in MuJoCo. The release covers deployment only. |

<a id="manipulation"></a>

### Demonstrations and loco-manipulation

<table>
  <tr>
    <td width="50%" align="center"><a href="https://raw.githubusercontent.com/LambdaHumanoid/openlambda/297b88604e1da8e96e39cb4275948c64db4118aa/docs/assets/lambda-teaser.png"><img src="https://raw.githubusercontent.com/LambdaHumanoid/openlambda/297b88604e1da8e96e39cb4275948c64db4118aa/docs/assets/lambda-teaser.png" alt="OpenLambda (λ₀) · From human demonstrations to robot actions" width="100%"></a><br><b><a href="https://github.com/LambdaHumanoid/openlambda">OpenLambda (λ₀)</a></b><br><sub>From human demonstrations to robot actions</sub></td>
    <td width="50%" align="center"><a href="https://raw.githubusercontent.com/physical-superintelligence-lab/Psi0/1911966ae832aede2bd6049e30e466edc1f27c84/assets/media/teaser.jpg"><img src="https://raw.githubusercontent.com/physical-superintelligence-lab/Psi0/1911966ae832aede2bd6049e30e466edc1f27c84/assets/media/teaser.jpg" alt="Psi0 (Ψ₀) · Whole-body manipulation on the G1" width="100%"></a><br><b><a href="https://github.com/physical-superintelligence-lab/Psi0">Psi0 (Ψ₀)</a></b><br><sub>Whole-body manipulation on the G1</sub></td>
  </tr>
</table>

| Project | Focus | What to inspect |
| --- | --- | --- |
| [**OpenLambda (λ₀)**](https://github.com/LambdaHumanoid/openlambda)<br>[`297b886`](https://github.com/LambdaHumanoid/openlambda/tree/297b88604e1da8e96e39cb4275948c64db4118aa/src/openlambda) | Egocentric data • VLA | Follow training on egocentric human demonstrations, then trace how the policy predicts SONIC motion tokens and hand commands. |
| [**Psi0 (Ψ₀)**](https://github.com/physical-superintelligence-lab/Psi0)<br>[`1911966`](https://github.com/physical-superintelligence-lab/Psi0/tree/1911966ae832aede2bd6049e30e466edc1f27c84/real/SONIC) | Whole-body VLA • G1 | Trace the pipeline from teleoperation data collection to real-world deployment. Inspect how Ψ₀ coordinates SONIC body control with Dex1 grippers on the G1. |
| [**EgoHumanoid-V2**](https://github.com/OpenDriveLab/EgoHumanoid-V2)<br>[`643b4f2`](https://github.com/OpenDriveLab/EgoHumanoid-V2/tree/643b4f2166e7e7e4a8a8e37a239a064b834159e7/model_training) | Human video → action | Inspect how π₀.₅ learns motion tokens and Revo2 hand commands from aligned human demonstrations. |
| [**OMEGA-0**](https://github.com/gentlefress/OMEGA-0)<br>[`8530b91`](https://github.com/gentlefress/OMEGA-0/tree/8530b91021f756a073a609d12f103008acbf6718/src) | Concurrent control | Trace how vision, language and proprioception produce latent actions for walking while handling an object. |
| [**Zeta0**](https://github.com/chenyizhi123/Zeta0)<br>[`4c85e91`](https://github.com/chenyizhi123/Zeta0/tree/4c85e917584f9906e40afae916d320c0e479c60c/real) | Real G1 • Revo2 | Follow scene and body prediction into a real G1 rollout. Check how action chunks reach the hands and body. |
| [**EgoAlign**](https://github.com/LambdaHumanoid/EgoAlign)<br>[`ea459eb`](https://github.com/LambdaHumanoid/EgoAlign/tree/ea459ebcdf2ea068a886267ab5942c999c6a156b/egoalign) | Motion retargeting | Replay first-person demonstrations with the controller in the loop. Check how refinement changes hand alignment. |
| [**ResMimic**](https://github.com/amazon-far/ResMimic)<br>[`fa20d98`](https://github.com/amazon-far/ResMimic/blob/fa20d98dbbf9b5b903db20435d90a4964bcf09d9/legged_gym/legged_gym/scripts/play_residual.py) | Residual learning • G1 | Compare object transport success with and without the residual policy. Inspect corrections during grasping and walking. |

<a id="evaluation"></a>

### Simulation and evaluation

| Project | Focus | What to inspect |
| --- | --- | --- |
| [**SIMPLE**](https://github.com/physical-superintelligence-lab/SIMPLE)<br>[`a5d08b3`](https://github.com/physical-superintelligence-lab/SIMPLE/tree/a5d08b3e65be777e7c11a78bc2476ddfd952eb23/examples) | Simulated transport | Start with the Psi-0 box-carrying example. Run the policy server and simulator separately. |
| [**HumanoidDojo**](https://github.com/HumanoidDojo/HumanoidDojo-Benchmark)<br>[`4ff6e0e`](https://github.com/HumanoidDojo/HumanoidDojo-Benchmark/tree/4ff6e0e9dda2a20cf4fe0cf493621d03de362947/benchmark) | Closed-loop evaluation | Compare policies on randomized scenes with a common evaluation interface. Record the scene seed. |
| [**HUMANO**](https://github.com/Symbiosis-Robotics/HUMANO)<br>[`e1017f5`](https://github.com/Symbiosis-Robotics/HUMANO/blob/e1017f560b9639d59bf56ab0e625257290f3e276/src/humano/envs/sonic_loco_manip.py) | Generalization • G1 | Use the fixed initial states for each suite to compare the same policy on HUMANO and HUMANO-Plus. |
| [**LocoMan**](https://github.com/LocoManBench/LocoMan)<br>[`6eb3f66`](https://github.com/LocoManBench/LocoMan/blob/6eb3f666992978ed4158fe49e01f87dd30ae298c/eval/sync_eval_mujoco/sonic.py) | Loco-manipulation • MuJoCo | Start with a LocoMan-Base carrying task and trace how state history feeds the SONIC v1.1 decoder at each control step. |

<a id="hardware"></a>

### Robot ports and deployment

| Project | Focus | What to inspect |
| --- | --- | --- |
| [**SONIC for A3**](https://github.com/AgibotTech/sonic_for_a3)<br>[`0311d71`](https://github.com/AgibotTech/sonic_for_a3/tree/0311d712e3d6febbafd58dcb8b09417e4b2a3bb1/checkpoints) | AgiBot A3 | Check the released policy formats against the authors’ real-robot teleoperation demo. |
| [**OnboardMimic**](https://github.com/LambdaHumanoid/OnboardMimic)<br>[`426e3cc`](https://github.com/LambdaHumanoid/OnboardMimic/tree/426e3ccfbbaf5220a1ef4f557a58e54cc3b70259/onboardmimic) | G1 • Jetson | Inspect onboard inference, PICO teleoperation and recording. Separate control latency from network delay. |
| [**SONIC-K1**](https://github.com/Kyk0/sonic-k1)<br>[`c586416`](https://github.com/Kyk0/sonic-k1/tree/c5864160ed476b2d72be88a53c9be02b19fbed9c/gear_sonic) | Booster K1 | Study a tracker trained from scratch on a smaller body. Compare the retargeted reference with the rollout. |
| [**SONIC-X2**](https://github.com/meetsitaram/GR00T-WholeBodyControl-X2)<br>[`29066c7`](https://github.com/meetsitaram/GR00T-WholeBodyControl-X2/tree/29066c7ca41126ad5299f0515fbb01d9f982bb65/docs/x2) | AgiBot X2 | Compare the MuJoCo deployment path and hardware instructions for the same controller. |

OpenLambda, EgoAlign and OnboardMimic are maintained by LambdaHumanoid.

<a id="results"></a>

## Results from the technical report

All numbers below come from NVIDIA. Read the trial definition before comparing a new run.

<p align="center">
  <a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=41"><img src="assets/figures/real-world.png" alt="A G1 handling objects, navigating around obstacles and climbing steps in different environments" width="100%"></a><br>
  <sub><a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=41">NVIDIA · Fig. 35</a> · Left to right, the same policy handles manipulation, navigation and terrain traversal.</sub>
</p>

| Task | Reported result | Evaluation protocol | Source |
| --- | --- | --- | --- |
| Motion tracking | 88.2% · 28.4 mm | 823 LAFAN1 segments up to 10 s. Only successful rollouts contribute to MPJPE-L. | [Tab. 2](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=37) |
| Simulated navigation | 99.12% → 99.95% | 2,048 runs per condition, before and after GRPO. Post-training used 78 of the 109 scenes. | [Tab. 4](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=39) |
| Real pickup | Table 94% · Floor 78% | 100 trials per task. Up to two autonomous retries after the first attempt. | [Tab. 7](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=42) |
| Real stairs in the wild | 171/176 · 97.2% | 89/92 up and 82/84 down. Each attempt covers a whole flight in one go. | [Tab. 9](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=43) |

<a id="contribute"></a>

## Contribute a reproduction

Open an issue or pull request with the paper section or table, a commit link, a runnable command, the robot or simulator, and a result with its denominator. List any substituted data or weights. For a video-only demo, include the original recording and describe human intervention. We label demos separately.

`Table / condition / commit / hardware / successes over trials / retry limit / failure cases`

### Further reading

- [GEAR-SONIC](https://nvlabs.github.io/GEAR-SONIC/) · The earlier tracking controller and its motion representation.
- [PGMT](https://arxiv.org/abs/2609.08511) · Train a tracker to adapt to uneven ground by sampling motions and terrain independently.
- [Workhorse](https://arxiv.org/abs/2610.09117) · A visual planner learns from human demonstrations to predict poses for the torso, wrists and feet.
- [ULC](https://arxiv.org/abs/2507.06905) · One policy coordinates base velocity and height, torso rotation and both arms.
- [InterHarness](https://arxiv.org/abs/2612.29980) · Evaluate synthetic manipulation motions by checking whether hands pass through objects or objects float during transport.

**Credits** · The project layout draws on [Awesome SuperMimic](https://github.com/miao-org/awesome-supermimic). The experiment notes draw on the audit approach in [Open Solved JEPA](https://github.com/vanwayplus/open_solved_jepa). Please cite the [original report](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf) and the projects you use.
