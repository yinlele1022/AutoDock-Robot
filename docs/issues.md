# Sprint 1 Issue 清单

> 手动创建步骤：https://github.com/yinlele1022/AutoDock-Robot/issues/new
>
> 每个 Issue 按编号创建，标题和内容如下。标签用 Labels 下拉选择。

---

## #1 Module 1 — 底盘：ESP32 + TB6612 电机驱动

**Labels:** `module:chassis`

```markdown
## 目标
让机器人动起来。

### 子任务
- [ ] ESP32-S3 开发环境搭建 (PlatformIO)
- [ ] TB6612 电机驱动 PWM 控制
- [ ] 编码器脉冲读取
- [ ] 差速运动学正逆解
- [ ] 底盘基本运动测试（前进/后退/旋转）

### 技术栈
- C/C++ (Arduino 框架 / ESP-IDF)
- PlatformIO

### 验收标准
- 串口发送指令，机器人按预期运动
- 编码器反馈正常
```

---

## #2 Module 2 — 视觉：AprilTag 检测与位姿解算

**Labels:** `module:vision`

```markdown
## 目标
摄像头拍到 AprilTag，输出标签 ID 和相对位姿 (x, y, theta)。

### 子任务
- [ ] 树莓派摄像头驱动部署与调参
- [ ] AprilTag 库移植 (apriltag / OpenCV ArUco)
- [ ] 相机内参标定
- [ ] 位姿解算 (PnP)
- [ ] 多距离、多角度、多光照测试

### 技术栈
- Python, OpenCV, apriltag

### 验收标准
- 3m 内检测成功率 >= 95%
- 位姿误差 +/-5cm @ 1m
```

---

## #3 Module 3 — 通信：Raspberry Pi <-> ESP32 UART

**Labels:** `module:communication`

```markdown
## 目标
树莓派通过 UART 稳定下发控制指令给 ESP32。

### 子任务
- [ ] UART 硬件接线 (TX/RX/GND, 电平匹配)
- [ ] 通信协议设计（帧头 + 数据 + 校验）
- [ ] 树莓派端发送测试
- [ ] ESP32 端接收解析
- [ ] 丢包率、延迟测试

### 技术栈
- Python (pyserial), C/C++ (ESP32 HardwareSerial)

### 验收标准
- 100Hz 发送，丢包率 < 1%
- 延迟 < 5ms
```

---

## #4 Module 4 — 控制：PID 速度闭环

**Labels:** `module:control`

```markdown
## 目标
ESP32 端实现编码器反馈的 PID 速度闭环控制。

### 子任务
- [ ] 编码器速度测量（单位时间脉冲计数）
- [ ] PID 控制器实现 (P -> PI -> PID)
- [ ] 参数整定（试凑法 / Ziegler-Nichols）
- [ ] 速度阶跃响应测试
- [ ] 粗-精两级控制切换逻辑

### 技术栈
- C/C++, 控制理论

### 验收标准
- 速度阶跃响应无超调
- 稳态误差 < 5%
- 从接收指令到稳定速度 < 200ms
```

---

## #5 Module 5 — 仿真：PyBullet 环境搭建

**Labels:** `module:simulation`

```markdown
## 目标
PyBullet 里有一个可控制的差速小车模型。

### 子任务
- [ ] PyBullet + gymnasium 环境搭建
- [ ] 差速底盘 URDF 模型
- [ ] 传感器模拟（里程计 + 模拟 AprilTag 观测）
- [ ] Gym 接口封装 (reset/step/render)
- [ ] 手写控制器验证环境可用

### 技术栈
- Python, PyBullet, gymnasium

### 验收标准
- 能从任意起点导航至目标点
- 环境可重复 reset
```

---

## #6 Module 6 — 强化学习：PPO 训练与部署

**Labels:** `module:rl`

```markdown
## 目标
训练 PPO 策略，部署到树莓派端侧推理。

### 子任务
- [ ] 状态空间 / 动作空间 / 奖励函数设计
- [ ] Stable-Baselines3 PPO 训练至收敛
- [ ] 模型导出 (ONNX -> TensorFlow Lite + INT8 量化)
- [ ] 树莓派端侧推理部署
- [ ] Sim-to-Real 迁移测试

### 技术栈
- Python, Stable-Baselines3, ONNX, TensorFlow Lite

### 验收标准
- 仿真中导航成功率 >= 95%
- 树莓派推理延迟 < 20ms
- 实机对接成功率 >= 80%
```

---

## #7 Module 7 — 系统集成：全链路联调与测试

**Labels:** `module:integration`

```markdown
## 目标
打通 "寻桩 -> 对准 -> 入坞 -> 充电" 完整闭环。

### 子任务
- [ ] 各模块接口对齐联调
- [ ] 低电量自动触发回充
- [ ] 充电管理（电压检测 + 充电状态监控）
- [ ] 多场景测试（不同起始位置、角度、光照）
- [ ] 故障降级策略（通信超时、视觉丢失）
- [ ] 演示视频录制
- [ ] 结题报告撰写

### 验收标准
- 完整闭环成功率 >= 80%
- 录制 5 分钟演示视频
- 代码归档 GitHub, 文档完整
```
