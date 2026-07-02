# AutoDock-Robot — 回充行者

> **基于视觉引导与强化学习的自主充电移动机器人**
>
> Vision-Guided Autonomous Charging Mobile Robot with PPO Reinforcement Learning

---

## 项目概述

家用移动机器人低电量时自动寻找充电桩、自主对接充电的完整闭环系统。核心技术栈：

- **视觉定位**：AprilTag 标签检测与位姿解算
- **路径规划**：PPO 强化学习策略（Stable-Baselines3）
- **两级控制**：粗定位（RL）+ 精对接（PID）
- **端侧推理**：TensorFlow Lite + ONNX 量化部署（Raspberry Pi 4B）
- **底层控制**：ESP32-S3 + TB6612 差分驱动

---

## 系统架构

```
Camera → Raspberry Pi 4B (PPO RL + AprilTag)
                ↓ UART
           ESP32-S3 (PID + Motor Control)
                ↓ PWM
         TB6612 → DC Motors (Differential Drive)
```

---

## 目录结构

```
AutoDock-Robot/
├── robot/          # 树莓派端主控代码（RL推理、视觉、任务调度）
├── firmware/       # ESP32-S3 固件（电机控制、传感器、通信协议）
├── simulation/     # PyBullet 仿真环境（Gymnasium 接口 + PPO 训练）
├── vision/         # AprilTag 检测与位姿解算
├── docs/           # 技术文档、周报、Bug记录
├── hardware/       # 电路原理图、PCB设计、BOM表
├── tests/          # 单元测试、集成测试、模块验证脚本
├── videos/         # 演示视频素材
├── README.md
└── Demo.mp4
```

---

## 开发路线（7 Modules）

| Module | 目标 | 状态 |
|--------|------|------|
| M1 机器人底盘 | 机器人会动 | ⬜ |
| M2 视觉 | 看见 AprilTag | ⬜ |
| M3 通信 | 树莓派 ↔ ESP32 通信 | ⬜ |
| M4 控制 | PID 控制 | ⬜ |
| M5 仿真 | PyBullet 仿真运行 | ⬜ |
| M6 强化学习 | PPO 找到目标 | ⬜ |
| M7 系统集成 | 全部组合，闭环验证 | ⬜ |

---

## 技术指标

- 对接成功率 ≥ 80%（多场景 + 多光照条件）
- AprilTag 有效识别距离 ≥ 3m
- RL 模型推理延迟 ≤ 50ms（TFLite 量化后）
- 自动回充全流程耗时 ≤ 60s

---

## 团队成员

| 角色 | 姓名 | 学号 | 专业 |
|------|------|------|------|
| 负责人 | 殷文才 | 24251052 | 测控技术与仪器 |
| 成员 | 韩颖 | 24221065 | 测控技术与仪器 |
| 成员 | 刘梓涵 | 25551046 | 土木类 |

**指导教师**：阮涛 副教授（先进轨道交通自主运行全国重点实验室）

**院校**：北京交通大学 · 机械与电子控制工程学院

---

## 开发原则

1. **每次只解决一个问题** — 不分心，不贪多
2. **模块单独验证** — 单元测试优先于集成测试
3. **每天都有成果** — 哪怕只是一个 bug 的修复
4. **所有东西都记录** — Bug、设计决策、周报可追溯

> **慢，就是快。**
