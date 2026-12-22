<div align="center">

# Awesome SuperSONIC

### 从动作跟踪到意图感知的全身控制

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome) [![Report v0](https://img.shields.io/badge/Report-v0-294D73?style=flat-square)](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf) [![Related projects](https://img.shields.io/badge/Related_projects-23-147368?style=flat-square)](#projects)

追踪 NVIDIA SuperSONIC 在人形机器人领域的社区复现、对照实验与开源基线。

[English](README.md) · 简体中文

[论文](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf) · [官网](https://nvlabs.github.io/SuperSONIC/) · [交互演示](https://nvlabs.github.io/SuperSONIC/?run=parkingdeck#view-interactive) · [社区复现](#repro) · [项目索引](#projects) · [论文结果](#results) · [提交项目](#contribute)

</div>

<table>
  <tr>
    <td width="33%" align="center"><a href="https://research.nvidia.com/labs/gear/supersonic/videos/web/ego-nav-e6e7315173bf6306.mp4"><img src="assets/official/ego-nav.gif" width="100%" alt="Unitree G1 · 目标导航"></a><br><b>目标导航</b></td>
    <td width="33%" align="center"><a href="https://research.nvidia.com/labs/gear/supersonic/videos/web/ego-terrain-628f37cb5c2ed3c3.mp4"><img src="assets/official/ego-terrain.gif" width="100%" alt="Unitree G1 · 楼梯通行"></a><br><b>楼梯通行</b></td>
    <td width="33%" align="center"><a href="https://research.nvidia.com/labs/gear/supersonic/videos/web/ego-door-e37046df32e8a934.mp4"><img src="assets/official/ego-door.gif" width="100%" alt="Unitree G1 · 抽屉操作"></a><br><b>抽屉操作</b></td>
  </tr>
</table>

<p align="center"><sub>Unitree G1 · 演示片段来自 <a href="https://nvlabs.github.io/SuperSONIC/#system-1">NVIDIA SuperSONIC</a> · 点击动图观看完整视频 · <a href="https://github.com/LambdaHumanoid">LambdaHumanoid</a> 独立整理</sub></p>

## 用智能体控制 SuperSONIC

两个智能体共用同一套感知策略和全身控制器。GPT-6 Astra 通过 API 下达指令，Skydive 则在图形界面中选择技能，并在相机画面上标出目标。

<table>
  <tr>
    <td width="50%" align="center"><a href="https://research.nvidia.com/labs/gear/supersonic/videos/web/api-delivery-cc31f373711d96d6.mp4"><img src="assets/official/api-delivery.gif" width="100%" alt="Astra 指挥 G1 从床上拿起遥控器"></a><br><b>GPT-6 Astra · API</b><br><sub>跨房间配送 · 8 段导航，5 次配送 · 7.5 分钟</sub></td>
    <td width="50%" align="center"><a href="https://research.nvidia.com/labs/gear/supersonic/videos/web/gui-sort-e07adeb0bbf0c161.mp4"><img src="assets/official/gui-sort.gif" width="100%" alt="Skydive 在界面中选中玩具，G1 弯腰捡起玩具"></a><br><b>Skydive · GUI</b><br><sub>物品分类 · 6 件物品，3 个类别 · 7.7 分钟</sub></td>
  </tr>
</table>

<p align="center"><sub><a href="https://nvlabs.github.io/SuperSONIC/#agentic">NVIDIA SuperSONIC</a> · 上方标注为实际任务用时，点击动图观看 3 倍速完整视频 · <a href="https://github.com/LambdaHumanoid/Awesome-skydive-robotics">更多 Skydive 演示</a></sub></p>

## Intention Token 给全身控制带来了什么？

看上方拉抽屉的演示。G1 伸手时要调整重心，拉开抽屉时，手还得沿着把手的轨迹移动。SuperSONIC 的全身控制器（System 0）用两种互补的信号来协调这些动作。

- **64D Motion Token（运动）** · 描述全身怎么动，包括躯干、双腿和手臂如何配合。
- **32D Intention Token（意图）** · 描述动作要达到的物理目标，可编码夹爪开合状态、双手的目标轨迹，或身体各连杆在不同时刻的目标位置。

<p align="center">
  <a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=21"><img src="assets/figures/controller.png" alt="System 0 将运动、意图和本体感觉解码为身体关节目标" width="100%"></a><br>
  <sub><a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=21">NVIDIA · 图 20</a> · 两个蓝色的 32 维向量组成 64 维运动 token，绿色向量是 32 维意图 token。</sub>
</p>

手部轨迹有多重要？在 102 段拉抽屉动作的**控制器仿真测试**中，研究团队移除手部目标轨迹后，成功率从 **94.1% 降至 52.0%**。训练这项任务时，控制器始终能获得手部轨迹。[Token 定义（§4.2）](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=22) · [动作维度（第 27 页）](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=27) · [消融实验（表 3）](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=38)

> **2026 年 12 月 19 日** · NVIDIA 已发布[技术报告](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf)和演示。[官网](https://nvlabs.github.io/SuperSONIC/)代码入口仍标为 *Coming soon*，页面暂未提供 SuperSONIC 官方权重链接。

<a id="paper"></a>

## 原始论文与方法

**[SuperSONIC: Scaling and Unifying Perceptive Skills for Humanoid Loco-manipulation](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf)**  
Zhengyi Luo, Jinhyung Park, Fernando Castañeda, Chenran Li, Qingwei Ben, Ye Yuan et al. · NVIDIA · 2026-12-18

同一个画面中的点，既可以是机器人要走到的位置，也可以是它要拉开的抽屉把手。SuperSONIC 用语言指令区分这两种意图，再把导航、上下楼和操作转换成全身控制指令。

<p align="center">
  <a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=37"><img src="assets/figures/skill-loop.png" alt="机器人拿起遥控器，绕过沙发，前往茶几" width="100%"></a><br>
  <sub><a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=37">NVIDIA · 图 32</a> · 把遥控器送到茶几上时，System 2 先选定沙发旁的途经点，System 1 和 0 配合执行。</sub>
</p>

| 层级 | 输入与输出 | 原文 |
| --- | --- | --- |
| **System 2** | 长程任务中，智能体选择下一项技能并指定目标。 | [§6](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=36) |
| **System 1** | 感知策略根据目标和观测，预测运动 token、意图 token 和夹爪开度。 | [§5](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=25) |
| **System 0** | 全身控制器融合两类 token 和本体感觉，以 50 Hz 更新 29 个关节的目标位置。 | [§4](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=20) |

<a id="repro"></a>

## 社区复现

**暂未找到可核实的直接复现。** 独立项目只要指明要复现的 SuperSONIC 实验，公开实现并给出结果，就可以收录。单模块复现和负结果同样欢迎。

### 三个值得先复现的实验

| 研究问题 | 对照设计 | 报告指标 |
| --- | --- | --- |
| [更换控制器后能否复用旧示范？](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=61) | 固定目标控制器和物体，比较直接重编码与重新拟合运动 token。 | 分控制器报告抓取成功率、物体数和重试次数。 |
| [后训练能否减少碰撞？](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=39) | 在相同门洞和坡道上比较 GRPO 前后表现，单列训练中见过的场景。 | 发生严重碰撞的回合占比、轻微接触次数和停顿次数。 |
| [跟踪误差会掩盖摔倒吗？](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=37) | 使用相同的 LAFAN1 片段，单列摔倒，另算完成片段的姿态误差。 | 完成率和局部关节位置误差 MPJPE-L（毫米）。 |

<p align="center">
  <a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=32"><img src="assets/figures/retokenization.png" alt="仿真回放中，直接重编码和重新拟合运动 token 的轨迹对照" width="100%"></a><br>
  <sub><a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=32">NVIDIA · 图 28</a> · 蓝线和绿线分别表示源控制器和目标控制器下的骨盆轨迹。重新拟合运动 token 后，两条轨迹更接近。</sub>
</p>

**为什么要分别测试两个控制器？** [表 11](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=61) 给出了 30 件物体的抓取结果。直接重编码时成功率为 63.3%，分别拟合运动 token 后，两个目标控制器达到 86.7% 和 96.7%。表中只给了一组直接重编码结果。若能在两个控制器上分别做配对实验，就更容易判断[重新拟合 token](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=31) 的贡献。

<a id="projects"></a>

## 相关开源项目（23）

[控制器与扩展](#controllers) · [示范数据与移动操作](#manipulation) · [仿真与评测](#evaluation) · [本体适配与部署](#hardware)

这里收录基于 [GEAR-SONIC](https://github.com/NVlabs/GR00T-WholeBodyControl) 的项目和可作对照的独立控制器。点击项目名下的短提交号可查看核对过的版本。我们尚未独立运行这些实验。

**收录标准** · 除 SONIC-K1 和 SONIC-X2 两个本体适配项目外，仓库须至少有 20 个 GitHub 星标。暂未达标的项目达到门槛后会重新评估。

<a id="controllers"></a>

### 控制器与扩展

<a id="perception"></a>

#### SONIC 扩展

| 项目 | 方向 | 复现实验切入点 |
| --- | --- | --- |
| [**PMT**](https://github.com/Mondo-Robotics/PMT)<br>[`1a92390`](https://github.com/Mondo-Robotics/PMT/blob/1a92390077d329d22cbcdbf89c4a5c982003fbc8/motion_tracking_rl/networks/official_sonic_actor_critic.py) | 编码器微调 | 切换训练模式，核对哪些 SONIC 编码器的参数保持冻结。 |
| [**ViBe / ORCS**](https://github.com/lok-i/orcs)<br>[`5e2fbab`](https://github.com/lok-i/orcs/blob/5e2fbab94fe59e96336470ea97ab769fbf2d080b/readme.md) | 视觉适配 · LoRA | 对比冻结 SONIC 后，地形通行与躲避任务如何用 LoRA 适配跟踪器。 |
| [**Anchor 1**](https://github.com/ArchonRobotics/anchor)<br>[`3295445`](https://github.com/ArchonRobotics/anchor/blob/329544575d65952e9825adc61dbc24b330531ed2/examples/offline_inference.py) | 稀疏目标 · G1 | 比较稀疏位姿指令和运动 token 两种输入下的手腕跟踪误差。策略权重仅限非商业用途。 |

#### 替代控制器

| 项目 | 方向 | 复现实验切入点 |
| --- | --- | --- |
| [**SuperMimic**](https://github.com/HybridRobotics/SuperMimic)<br>[`d654454`](https://github.com/HybridRobotics/SuperMimic/blob/d6544542d7fccca325658216f9fc786d1cb52931/src/supermimic/envs/world_model_env.py) | 世界模型 | 查看可微世界模型如何在跟踪器训练中推演机器人动作。 |
| [**ScaleBFM**](https://github.com/zengweishuai/ScaleBFM)<br>[`abd6f17`](https://github.com/zengweishuai/ScaleBFM/blob/abd6f17c02fe0baabc14709feb8d9ea4959aa621/ScaleTrack/scripts/pretrain/rsl_rl/train.py) | 预训练 · G1 | 查看 ScaleTrack 如何用重定向后的动作片段在 Isaac Lab 中预训练策略。 |
| [**MimicLite**](https://github.com/Roboparty/MimicLite)<br>[`8976240`](https://github.com/Roboparty/MimicLite/blob/897624097e9385f4a1112ee62f15f4497f07a66b/README.md) | 动作跟踪 · G1 | 按相同的 MuJoCo 评测流程，对比 MimicLite 与 SONIC 的根节点和局部关节误差。 |
| [**InstantTrack**](https://github.com/Huy-Quang-Dao/instantTrack)<br>[`cf3dfd2`](https://github.com/Huy-Quang-Dao/instantTrack/blob/cf3dfd24312a7b9e27b463634d25581f8e51a85f/src/instanttrack/train.py) | 快速训练 · G1 | 使用相同的 40 段 LAFAN1 动作，对比 InstantTrack 与 SuperMimic 的训练用时和跟踪失败数。 |
| [**GRIT**](https://github.com/mrzuang/GRIT_teleop_deploy)<br>[`5660177`](https://github.com/mrzuang/GRIT_teleop_deploy/blob/5660177cf63f72803367d1e24eb7385a8cdc877c/sim2real/src/runtime/grit_policy.py) | 遥操作 · G1 | 在 MuJoCo 中追踪参考位姿如何输入 ONNX 策略。仓库仅提供部署实现。 |

<a id="manipulation"></a>

### 示范数据与移动操作

<table>
  <tr>
    <td width="50%" align="center"><a href="https://raw.githubusercontent.com/LambdaHumanoid/openlambda/297b88604e1da8e96e39cb4275948c64db4118aa/docs/assets/lambda-teaser.png"><img src="https://raw.githubusercontent.com/LambdaHumanoid/openlambda/297b88604e1da8e96e39cb4275948c64db4118aa/docs/assets/lambda-teaser.png" alt="OpenLambda (λ₀) · 从人类示范到机器人动作" width="100%"></a><br><b><a href="https://github.com/LambdaHumanoid/openlambda">OpenLambda (λ₀)</a></b><br><sub>从人类示范到机器人动作</sub></td>
    <td width="50%" align="center"><a href="https://raw.githubusercontent.com/physical-superintelligence-lab/Psi0/1911966ae832aede2bd6049e30e466edc1f27c84/assets/media/teaser.jpg"><img src="https://raw.githubusercontent.com/physical-superintelligence-lab/Psi0/1911966ae832aede2bd6049e30e466edc1f27c84/assets/media/teaser.jpg" alt="Psi0 (Ψ₀) · G1 真机全身操作" width="100%"></a><br><b><a href="https://github.com/physical-superintelligence-lab/Psi0">Psi0 (Ψ₀)</a></b><br><sub>G1 真机全身操作</sub></td>
  </tr>
</table>

| 项目 | 方向 | 复现实验切入点 |
| --- | --- | --- |
| [**OpenLambda (λ₀)**](https://github.com/LambdaHumanoid/openlambda)<br>[`297b886`](https://github.com/LambdaHumanoid/openlambda/tree/297b88604e1da8e96e39cb4275948c64db4118aa/src/openlambda) | 第一视角示范与 VLA | 从第一视角人类示范的训练流程入手，查看策略如何预测 SONIC 全身运动 token 和手部指令。 |
| [**Psi0 (Ψ₀)**](https://github.com/physical-superintelligence-lab/Psi0)<br>[`1911966`](https://github.com/physical-superintelligence-lab/Psi0/tree/1911966ae832aede2bd6049e30e466edc1f27c84/real/SONIC) | 全身 VLA 与真机部署 | 从遥操作采集到真机部署，查看 Ψ₀ 如何通过 SONIC 协调 G1 的全身动作和 Dex1 夹爪。 |
| [**EgoHumanoid-V2**](https://github.com/OpenDriveLab/EgoHumanoid-V2)<br>[`643b4f2`](https://github.com/OpenDriveLab/EgoHumanoid-V2/tree/643b4f2166e7e7e4a8a8e37a239a064b834159e7/model_training) | 人类示范迁移 | 查看 π₀.₅ 如何用对齐后的人类示范学习运动 token 和 Revo2 手部指令。 |
| [**OMEGA-0**](https://github.com/gentlefress/OMEGA-0)<br>[`8530b91`](https://github.com/gentlefress/OMEGA-0/tree/8530b91021f756a073a609d12f103008acbf6718/src) | 行走与操作协同 | 查看视觉、语言和本体感觉如何映射到隐空间动作，让机器人边走边操作。 |
| [**Zeta0**](https://github.com/chenyizhi123/Zeta0)<br>[`4c85e91`](https://github.com/chenyizhi123/Zeta0/tree/4c85e917584f9906e40afae916d320c0e479c60c/real) | 真机 · G1 + Revo2 | 沿着场景与身体状态预测，查看真机部署时如何把动作序列发给双手和身体。 |
| [**EgoAlign**](https://github.com/LambdaHumanoid/EgoAlign)<br>[`ea459eb`](https://github.com/LambdaHumanoid/EgoAlign/tree/ea459ebcdf2ea068a886267ab5942c999c6a156b/egoalign) | 动作重定向 | 在控制器闭环中回放第一视角示范，观察优化前后双手的对齐误差。 |
| [**ResMimic**](https://github.com/amazon-far/ResMimic)<br>[`fa20d98`](https://github.com/amazon-far/ResMimic/blob/fa20d98dbbf9b5b903db20435d90a4964bcf09d9/legged_gym/legged_gym/scripts/play_residual.py) | 残差学习 · G1 | 对比加入残差策略前后的物体搬运成功率，观察抓取和行走时的动作修正。 |

<a id="evaluation"></a>

### 仿真与评测

| 项目 | 方向 | 复现实验切入点 |
| --- | --- | --- |
| [**SIMPLE**](https://github.com/physical-superintelligence-lab/SIMPLE)<br>[`a5d08b3`](https://github.com/physical-superintelligence-lab/SIMPLE/tree/a5d08b3e65be777e7c11a78bc2476ddfd952eb23/examples) | 仿真搬运 | 从 Psi-0 搬箱任务入手，分别运行策略服务和仿真客户端。 |
| [**HumanoidDojo**](https://github.com/HumanoidDojo/HumanoidDojo-Benchmark)<br>[`4ff6e0e`](https://github.com/HumanoidDojo/HumanoidDojo-Benchmark/tree/4ff6e0e9dda2a20cf4fe0cf493621d03de362947/benchmark) | 闭环评测 | 在统一接口下比较不同策略在随机场景中的表现，记录场景种子。 |
| [**HUMANO**](https://github.com/Symbiosis-Robotics/HUMANO)<br>[`e1017f5`](https://github.com/Symbiosis-Robotics/HUMANO/blob/e1017f560b9639d59bf56ab0e625257290f3e276/src/humano/envs/sonic_loco_manip.py) | 泛化评测 · G1 | 固定初始状态，对比同一策略在 HUMANO 和 HUMANO-Plus 上的任务成功率。 |
| [**LocoMan**](https://github.com/LocoManBench/LocoMan)<br>[`6eb3f66`](https://github.com/LocoManBench/LocoMan/blob/6eb3f666992978ed4158fe49e01f87dd30ae298c/eval/sync_eval_mujoco/sonic.py) | 移动操作 · MuJoCo | 从 LocoMan-Base 的搬运任务入手，追踪每个控制步的状态历史如何输入 SONIC v1.1 解码器。 |

<a id="hardware"></a>

### 本体适配与部署

| 项目 | 方向 | 复现实验切入点 |
| --- | --- | --- |
| [**SONIC for A3**](https://github.com/AgibotTech/sonic_for_a3)<br>[`0311d71`](https://github.com/AgibotTech/sonic_for_a3/tree/0311d712e3d6febbafd58dcb8b09417e4b2a3bb1/checkpoints) | 智元 A3 | 对照作者的真机遥操作演示，核对不同格式的策略权重与部署条件。 |
| [**OnboardMimic**](https://github.com/LambdaHumanoid/OnboardMimic)<br>[`426e3cc`](https://github.com/LambdaHumanoid/OnboardMimic/tree/426e3ccfbbaf5220a1ef4f557a58e54cc3b70259/onboardmimic) | G1 · Jetson | 查看板载推理、PICO 遥操作与录制流程，区分控制延迟和网络延迟。 |
| [**SONIC-K1**](https://github.com/Kyk0/sonic-k1)<br>[`c586416`](https://github.com/Kyk0/sonic-k1/tree/c5864160ed476b2d72be88a53c9be02b19fbed9c/gear_sonic) | Booster K1 | 在小型本体上从头训练跟踪器，对照重定向参考动作和实际执行轨迹。 |
| [**SONIC-X2**](https://github.com/meetsitaram/GR00T-WholeBodyControl-X2)<br>[`29066c7`](https://github.com/meetsitaram/GR00T-WholeBodyControl-X2/tree/29066c7ca41126ad5299f0515fbb01d9f982bb65/docs/x2) | 智元 X2 | 对照同一控制器在 MuJoCo 和实机上的部署流程。 |

OpenLambda、EgoAlign 和 OnboardMimic 由本索引的维护方 LambdaHumanoid 开发。

<a id="results"></a>

## 论文结果与评测口径

以下数值均来自 NVIDIA 技术报告。复现时，先核对每项任务的成功判据。

<p align="center">
  <a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=41"><img src="assets/figures/real-world.png" alt="G1 在多种环境中抓取物体、绕过障碍并上下台阶" width="100%"></a><br>
  <sub><a href="https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=41">NVIDIA · 图 35</a> · 从左到右，同一策略分别完成物体操作、导航和复杂地形通行。</sub>
</p>

| 任务 | 论文结果 | 评测口径 | 来源 |
| --- | --- | --- | --- |
| 动作跟踪 | 88.2% · 28.4 mm | 823 个 LAFAN1 片段，每段至多 10 秒。MPJPE-L 仅计算成功轨迹。 | [表 2](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=37) |
| 仿真导航 | 99.12% → 99.95% | GRPO 前后各 2,048 回合。109 个场景中有 78 个也用于后训练。 | [表 4](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=39) |
| 真机抓取 | 桌面 94% · 地面 78% | 每项 100 次试验。首试失败后最多允许两次自主重试。 | [表 7](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=42) |
| 实地楼梯 | 171/176 · 97.2% | 上楼 89/92，下楼 82/84。一次走完整段楼梯才算成功。 | [表 9](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=43) |

<a id="contribute"></a>

## 提交复现

欢迎提交 Issue 或 PR。请附上论文节号或表号、代码提交链接、运行命令、机器人或仿真器配置，以及包含试验总次数的结果。请说明替代了哪些数据或权重。仅有视频时，请附原始录像并注明人工干预情况，我们会单独标为演示。

`论文表号 / 对照条件 / 代码版本 / 硬件 / 成功数与总次数 / 重试上限 / 失败案例`

### 延伸阅读

- [GEAR-SONIC](https://nvlabs.github.io/GEAR-SONIC/) · 前代全身运动跟踪控制器及其动作表示。
- [PGMT](https://arxiv.org/abs/2609.08511) · 独立采样动作和地形，训练跟踪器适应复杂地面。
- [Workhorse](https://arxiv.org/abs/2610.09117) · 视觉规划器从人类示范中学习预测躯干、双腕和双脚的目标位姿，供全身控制器跟踪。
- [ULC](https://arxiv.org/abs/2507.06905) · 用同一策略协调移动速度、身体高度、躯干旋转和双臂动作。
- [InterHarness](https://arxiv.org/abs/2612.29980) · 合成人形机器人移动操作数据，评估手与物体穿模及搬运时物体悬空的问题。

**致谢** · 项目分类参考 [Awesome SuperMimic](https://github.com/miao-org/awesome-supermimic)，复现实验的核查方式借鉴 [Open Solved JEPA](https://github.com/vanwayplus/open_solved_jepa)。研究中请引用[原始技术报告](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf)和实际使用的项目。
