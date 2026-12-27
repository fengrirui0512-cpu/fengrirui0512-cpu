![Robotics & AI · MuJoCo, robot control and agent tools](assets/header.svg)

# 你好，我是 fengrirui0512-cpu

我用 MuJoCo 做机械臂控制和分拣仿真，也写多智能体协作工具。我喜欢把实验步骤和失败案例一起记下来，方便复现结果，也方便换一组条件再试。

## 正在做的项目

| 项目 | 我在解决的问题 | 可以从这里看起 |
| --- | --- | --- |
| [AI Team](https://github.com/fengrirui0512-cpu/ai-team) | 让一位智能体拆解任务、另一位执行，再让原指挥者独立核对交付。支持 Windows 桌面和本地网页。 | [协作实例](https://github.com/fengrirui0512-cpu/ai-team/blob/main/docs/images/review.png) |
| [FR5 传送带分拣](https://github.com/fengrirui0512-cpu/conveyor-vision-sorter) | 在原有二维分拣项目上扩展三维仿真，处理动态抓取、传送带换向和异常恢复。 | [16 个仿真场景的验收记录](https://github.com/fengrirui0512-cpu/conveyor-vision-sorter/blob/main/docs/fr5_acceptance.json) |
| [UR5e 控制实验](https://github.com/fengrirui0512-cpu/mujoco-ur5e) | 从单关节转动 30° 开始，观察目标轨迹、关节跟踪和末端保持阶段的误差。 | [实验笔记](https://github.com/fengrirui0512-cpu/mujoco-ur5e/blob/main/EXPERIMENTS.md) |

## 一次复核能发现什么

AI Team 的[入门样例](https://github.com/fengrirui0512-cpu/ai-team/blob/main/workspace/示例.txt)给出了两组误差。假设要求每次都不超过 4 mm，A 组的 1、3、5 mm 平均只有 3 mm，却在第三次越界。B 组的 1、2、3 mm 才全部合格。

我把这个例子放进工作台，方便检查助手是否读懂验收条件，以及复核时有没有回到原始数据。

**常用工具**　Python · MuJoCo · JavaScript · Node.js · C# · Git
