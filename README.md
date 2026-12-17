<div align="right">
  <strong>English</strong> | <a href="https://github.com/JYbestow/JYbestow/blob/main/README_zh.md">简体中文</a>
</div>

# Jingyu Huang (黄靖宇)

**B.Eng. Candidate in Mechanical Engineering (Class of 2027), Zhejiang University (浙江大学)**  
Hangzhou, China · Admitted to ZJU Graduate Program (免试攻读研究生资格, 2027) · Embodied AI & Robotics

[![Embodied Benchmark](https://img.shields.io/badge/Featured_Repo-ALOHA_VLA_Benchmark-0969DA?style=flat-square&logo=github)](https://github.com/JYbestow/aloha-lerobot-act-robustness)
[![Email](https://img.shields.io/badge/Email-2101939415%40qq.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:2101939415@qq.com)
[![Location](https://img.shields.io/badge/Location-Hangzhou%2C_China-2EA44F?style=flat-square)](#)

---

### Research & Engineering Interests

- **Embodied Manipulation & VLA Policies** — Imitation learning (ACT, Diffusion Policy), Flow-Matching VLAs (π0.5 LoRA adaptation & ODE step acceleration, SmolVLA), OOD robustness evaluation, and closed-loop domain randomization.
- **Robotic Systems & Visual Grasping** — Real-robot integration with ROS 1 (Python), 6-DoF manipulator control, RGB-D visual perception, planar calibration, and multi-step task planning.
- **Physics-Informed ML & Industrial Vision** — Differentiable optical forward-model refinement (TMM), identifiability diagnostics, and industrial visual pose inspection.

---

### Selected Projects & Highlights

| Project / Experience | Scope & Key Outcomes |
| :--- | :--- |
| **[`aloha-lerobot-act-robustness`](https://github.com/JYbestow/aloha-lerobot-act-robustness)**<br><sub>Open-Source Manipulation & VLA Benchmark</sub> | Controlled 4-generation policy study on MuJoCo ALOHA (`TransferCube` & `Insertion`): **ACT**, **Diffusion Policy**, **SmolVLA**, and **4.14B π0.5 LoRA** (`5% → 75%/70%` dual-seed ID; 5× ODE step reduction `10 → 2` achieving **2.65×** latency speedup with `90%` ID). Includes a 4-condition OOD stress-tester, closed-loop DR data pipeline (`Mix-100`), 4-file Windows LeRobot patch, and PPO `Reacher-v5` continuous-control verification. |
| **Vision-Guided 6-DoF Robotic Manipulation**<br><sub>National First Prize · Team Lead (2026)</sub> | Real-robot closed-loop pick-and-place system on **xArm 6 + RealSense D415 + ROS 1 + STM32** — integrating dual-threshold visual contour recognition, 25-point / 16-zone 2D local affine planar mapping, **Beam Search** multi-step placement planning, and `/arm_control` Service execution. |
| **Physics-Guided Thin-Film Optical Inversion**<br><sub>Industrial R&D Intern (2026)</sub> | Gated multi-scale 1D-CNN + multi-start differentiable TMM refinement trained on 10M synthetic 10-layer spectra (`1.54 nm → 0.018 nm` MAE under fixed synthetic protocol), plus Jacobian effective-rank and conditioning analysis across 5/10/20-layer regimes. |
| **Industrial Reflective Part Pose Inspection**<br><sub>ZJU Outstanding SRTP · Invention Patent (2026)</sub> | Contributed CAD/STL edge-distance refinement, industrial YOLO annotation, and 3D-printed fixture validation; 3rd inventor of authorized China Invention Patent **`CN 120953365 B`** (`ZL 2025 1 1000091.3`, authorized Oct 2026). |
| **[`Word-LaTeX-to-OMML-Macro`](https://github.com/JYbestow/Word-LaTeX-to-OMML-Macro)**<br><sub>Open-Source Productivity Utility</sub> | Lightweight MS Word VBA macro that automatically converts inline LaTeX equations into native Word OMML formulas. |

---

### Technical Stack

- **Deep Learning & Policy Learning**: `PyTorch` · `Hugging Face LeRobot` · `PEFT (LoRA)` · `Flow Matching / Diffusion` · `Stable-Baselines3`
- **Robotics & Simulation**: `MuJoCo` · `gym-aloha` · `Gymnasium` · `ROS 1 (Python)` · `xArm SDK` · `Intel RealSense` · `OpenCV`
- **Engineering & Tools**: `Python` · `Git` · `Linux / Windows (uv, CUDA, FFmpeg, PyAV/PyArrow)` · `LaTeX` · `SolidWorks`

---

<sub>Open to **Embodied AI / Robotics Algorithm Research Internships** in Hangzhou (4–5 days/week, 6+ months). Feel free to reach out at `2101939415@qq.com`.</sub>
