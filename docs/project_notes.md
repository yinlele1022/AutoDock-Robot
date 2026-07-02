# 研发日志

> AutoDock-Robot 项目开发全记录
> 从 Day 1 到结题，每一步都在这里。

---

## 2026-07-02 (Day 1)

### 今日完成

- [x] 建立 GitHub 仓库 AutoDock-Robot
- [x] 确定项目目录结构 (8 个一级目录)
- [x] 编写 README.md（含系统架构图、7 Module 路线）
- [x] 添加 MIT LICENSE
- [x] 配置 .gitignore
- [x] 推送至 GitHub
- [x] Sprint 1 启动 —— "Understand Before Build"

### 目前理解

- 项目目标是做一个能用视觉 (AprilTag) 找到充电桩、用 RL (PPO) 规划路径、自动对上充电口的移动机器人
- 硬件：Raspberry Pi 4B（主控+视觉+RL推理）+ ESP32-S3（运动控制）+ TB6612（电机驱动）+ 编码器电机（差速底盘）
- 软件：OpenCV + AprilTag（视觉），Stable-Baselines3 PPO（RL训练），PyBullet（仿真）
- 控制链路：Camera → RPi (AprilTag + PPO) → UART (v, ω) → ESP32 (PID 速度闭环) → TB6612 → Motor
- 关键技术难点：系统集成 > 单个算法，UART 通信可靠性，粗-精两级控制切换
- 7 个 Module 拆分后不再吓人，逐个击破

### 目前疑问

1. AprilTag 的位姿解算精度在不同距离和光照下会变化多少？是否有经验数据？
2. PPO 的状态空间到底应该包含哪些量？（相机位姿 + 里程计？还是只用相机？）
3. "粗-精"两级的切换条件具体是什么？（距离阈值？置信度？）
4. UART 传输速率需要多高才能满足闭环控制的实时性要求？（树莓派 100Hz 推理 → ESP32 控制周期？）
5. 电量检测用什么方案？（ADC 读取电池电压？还是用专用电量计芯片？）
6. PyBullet 里怎么模拟 AprilTag 的视觉噪声？（有没有现成的传感器模型？）

### 下一步

- Sprint 1 核心任务：画系统框图，标注每个接口的数据格式
- 通读立项报告全文，逐模块理解技术细节
- 调研：AprilTag 精度、PPO 状态空间设计、UART 协议选型
