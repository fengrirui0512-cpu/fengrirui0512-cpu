![Robotics & AI · MuJoCo, robot control and agent tools](assets/header.svg)

# 你好，我是 fengrirui0512-cpu

我用 MuJoCo 做机械臂控制和分拣仿真，也写多智能体协作工具。我喜欢把实验步骤和失败案例一起记下来，方便复现结果，也方便换一组条件再试。

## 正在做的项目

| 项目名称 | 主要工作 | 示例与记录 |
| --- | --- | --- |
| [AI Team](https://github.com/fengrirui0512-cpu/ai-team) | 让 Codex 或 Antigravity 分配任务，交给其他助手执行，再由指挥方复核。 | [协作实例](https://github.com/fengrirui0512-cpu/ai-team/blob/main/docs/images/review.png) |
| [FR5 分拣](https://github.com/fengrirui0512-cpu/conveyor-vision-sorter) | 将二维分拣扩展到三维仿真，测试动态抓取、传送带换向和异常恢复。 | [16 组验收记录](https://github.com/fengrirui0512-cpu/conveyor-vision-sorter/blob/main/docs/fr5_acceptance.json) |
| [UR5e 控制](https://github.com/fengrirui0512-cpu/mujoco-ur5e) | 从单关节转动 30° 开始，分析轨迹跟踪误差和末端保持阶段的偏差。 | [实验笔记](https://github.com/fengrirui0512-cpu/mujoco-ur5e/blob/main/EXPERIMENTS.md) |

## 一次复核能发现什么

AI Team 的[入门样例](https://github.com/fengrirui0512-cpu/ai-team/blob/main/workspace/示例.txt)给出了两组误差。假设要求每次都不超过 4 mm，A 组的 1、3、5 mm 平均只有 3 mm，却在第三次越界。B 组的 1、2、3 mm 才全部合格。

我把这个例子放进工作台，方便检查助手是否读懂验收条件，以及复核时有没有回到原始数据。

**常用工具**　Python · MuJoCo · JavaScript · Node.js · C# · Git
