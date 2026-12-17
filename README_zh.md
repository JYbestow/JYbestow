<div align="right">
  <a href="https://github.com/JYbestow">English</a> | <strong>简体中文</strong>
</div>

# 黄靖宇（Jingyu Huang）

**浙江大学 · 机械工程 2027 届本科在读**（已获本校免试攻读研究生资格）  
中国 · 杭州 ｜ 具身智能与机器人操作方向

[![具身操作开源基准](https://img.shields.io/badge/代表作仓库-ALOHA_VLA_Benchmark-0969DA?style=flat-square&logo=github)](https://github.com/JYbestow/aloha-lerobot-act-robustness)
[![联系邮箱](https://img.shields.io/badge/Email-2101939415%40qq.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:2101939415@qq.com)
[![所在地](https://img.shields.io/badge/所在地-杭州-2EA44F?style=flat-square)](#)

---

### 研究与工程兴趣

- **具身操作与 VLA 策略学习**：模仿学习（ACT、Diffusion Policy）、Flow-Matching VLA（π0.5 LoRA 微调与 ODE 推理加速、SmolVLA）、OOD 鲁棒性评测与闭环域随机化（DR）数采管线。
- **机器人系统与视觉抓取**：基于 ROS 1（Python）的六轴机械臂真机集成、RGB-D 视觉识别、平面标定与多步拼接规划。
- **物理先验深度学习与工业视觉**：可微物理正演模型（TMM）光学反演、参数可辨识性诊断及工业低纹理零件位姿检测。

---

### 代表项目与成果

| 项目 / 经历 | 核心工作与量化结果 |
| :--- | :--- |
| **[`aloha-lerobot-act-robustness`](https://github.com/JYbestow/aloha-lerobot-act-robustness)**<br><sub>开源双臂操作与 VLA 评测基准</sub> | 在 MuJoCo ALOHA（双臂交接与毫米级轴孔装配）上完成四代策略横向实测：**ACT**、**Diffusion Policy**、**SmolVLA** 与 **4.14B π0.5 LoRA**（打破冻结 VLM `5%` 瓶颈至双 seed **`75% / 70%`**；免重训 `10 → 2` 步 ODE 提速 **`2.65×`** 且保持 `90%` ID）。配套 4 工况 OOD 评测器、闭环 DR 数采（`Mix-100`）、LeRobot 4 文件 Windows 补丁及 PPO `Reacher-v5` 连续控制验证。 |
| **视觉引导六轴机械臂智能抓取系统**<br><sub>全国一等奖 · 队长（2026）</sub> | 搭建 **xArm 6 + RealSense D415 + ROS 1 + STM32** 真机闭环系统，串联双阈值视觉轮廓识别、25 点 / 16 区二维局部仿射平面映射、**Beam Search** 多步拼接规划与 `/arm_control` Service 联调。 |
| **物理引导多层薄膜光学厚度反演**<br><sub>企业研发实习（2026）</sub> | 构建门控多尺度 1D-CNN 与多起点可微 TMM 物理精修管线，完成千万级十层膜合成数据训练（固定合成协议下 MAE **`1.54 nm → 0.018 nm`**），并基于 Jacobian 有效秩与条件数诊断 5/10/20 层参数弱可辨识性。 |
| **流水线反光低纹理零件位姿检测**<br><sub>浙大校级优秀 SRTP · 授权发明专利（2026）</sub> | 参与 CAD/STL 边缘距离匹配精化、工业零件 YOLO 标注与 3D 打印结构验证；第三发明人获国家发明专利授权 **`CN 120953365 B`**（`ZL 2025 1 1000091.3`，2026.10 授权）。 |
| **[`Word-LaTeX-to-OMML-Macro`](https://github.com/JYbestow/Word-LaTeX-to-OMML-Macro)**<br><sub>开源效率工具</sub> | 轻量级 MS Word VBA 宏，一键将行内 LaTeX 公式自动转换为 Word 原生 OMML 公式。 |

---

### 技术栈

- **深度学习与策略学习**：`PyTorch` · `Hugging Face LeRobot` · `PEFT (LoRA)` · `Flow Matching / Diffusion` · `Stable-Baselines3`
- **机器人与仿真**：`MuJoCo` · `gym-aloha` · `Gymnasium` · `ROS 1 (Python)` · `xArm SDK` · `Intel RealSense` · `OpenCV`
- **工程与工具**：`Python` · `Git` · `Linux / Windows (uv, CUDA, FFmpeg, PyAV/PyArrow)` · `LaTeX` · `SolidWorks`

---

<sub>目前在杭州寻找**具身智能 / 机器人算法研究实习**（每周 4–5 天、可连续 6 个月以上），欢迎邮件联系：`2101939415@qq.com`。</sub>
