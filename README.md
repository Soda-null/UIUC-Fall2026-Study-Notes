# UIUC Fall 2026 Engineering & Statistics Study Notes

> 中英双语期末复习笔记、原创 SVG 矢量配图、闭卷公式表、自制仿题模拟卷与 AI 辅助复习工作流（UIUC Fall 2026）。
>
> Bilingual (Chinese + English terminology) study guides, 60+ original SVG vector diagrams, cheat sheets, original mock practice exams, and a multi-agent AI study workflow for **ME 310**, **ME 340**, and **STAT 400** at the University of Illinois Urbana-Champaign.

---

## Repository Overview

| Course | Coverage | Highlights |
| :--- | :--- | :--- |
| **ME 310 — Fundamentals of Fluid Mechanics** | Ch 1–9 (Full Semester) | 9 full chapter guides, 40+ original SVG diagrams, closed-book formula sheet, 60 conceptual Q&A flashcards, 4 original mock exam sets (MD + printable PDF) |
| **ME 340 — Dynamics of Mechanical Systems** | Post-Midterm 2 (Units 7–11 / HW08–12) | 5 deep-dive modules (State-Space/$e^{At}$, Modal Analysis & TMD, FBD/Rolling/Gears, Lagrangian Mechanics, Equilibria & Linearization) + 17 original SVG diagrams |
| **STAT 400 — Statistics and Probability I** | Post-Midterm 3 & Final Review | Two-sample inference, one-variance $\chi^2$, Power & sample size, $\chi^2$ GoF/Homogeneity/Independence, 4-drawer hypothesis testing templates + 4 original mock exam PDFs |
| **AI Study Workflow** | Cross-Agent Study Protocol | Reusable [`workflow/AGENTS.md`](workflow/AGENTS.md) rules for bilingual explanations, active recall, mistake tracking, and vector diagram generation |

---

## 1. ME 310 — Fundamentals of Fluid Mechanics

### Chapter Notes (Ch 1–9, Bilingual + Original SVG Diagrams)
- [Chapter 01: Fluid Properties (`流体性质与基础概念`)](ME310-Fluid-Mechanics/notes/Chapter_01_流体性质与基础概念_Fluid_Properties.md)
- [Chapter 02: Fluid Statics (`流体静力学`)](ME310-Fluid-Mechanics/notes/Chapter_02_流体静力学_Fluid_Statics.md)
- [Chapter 03: Bernoulli Equation & Fluid Dynamics (`伯努利方程与流体动力学`)](ME310-Fluid-Mechanics/notes/Chapter_03_伯努利方程与流体动力学_Bernoulli_Equation.md)
- [Chapter 04: Fluid Kinematics & RTT (`流体运动学与雷诺输运定理`)](ME310-Fluid-Mechanics/notes/Chapter_04_流体运动学与雷诺输运定理_Fluid_Kinematics_RTT.md)
- [Chapter 05: Control Volume Analysis (`有限控制体分析`)](ME310-Fluid-Mechanics/notes/Chapter_05_有限控制体分析_Control_Volume_Analysis.md)
- [Chapter 06: Differential Analysis, Potential Flow & N-S (`流体微分分析与势流NS方程`)](ME310-Fluid-Mechanics/notes/Chapter_06_流体微分分析与势流NS方程_Differential_Analysis.md)
- [Chapter 07: Dimensional Analysis & Similarity (`量纲分析与相似律`)](ME310-Fluid-Mechanics/notes/Chapter_07_量纲分析与相似律_Dimensional_Analysis.md)
- [Chapter 08: Internal & Pipe Flows (`内流与管流`)](ME310-Fluid-Mechanics/notes/Chapter_08_内流与管流_Internal_Flows.md)
- [Chapter 09: External Flows, Boundary Layers, Drag & Lift (`外流边界层与升阻力`)](ME310-Fluid-Mechanics/notes/Chapter_09_外流边界层与升阻力_External_Flows.md)

### Formula Sheets, Pitfall Guides & Flashcards
- **Closed-Book Formula Sheet (Ch 1–9)**: [Markdown](ME310-Fluid-Mechanics/notes/ME310_Ch1-9_闭卷终极公式表.md) · [PDF](ME310-Fluid-Mechanics/pdf/ME310_Ch1-9_闭卷终极公式表.pdf)
- **60 Conceptual Short-Answer Q&A (Ch 1–9)**: [Markdown](ME310-Fluid-Mechanics/notes/考前英文概念简答题_Ch1-9_全学期60题满分背诵版.md) · [PDF](ME310-Fluid-Mechanics/pdf/ME310_Ch1-9_英文概念简答题_60题满分背诵版.pdf)
- **Bilingual Exam Phrasing & Assumptions Flashcards (Ch 1–9)**: [Markdown](ME310-Fluid-Mechanics/notes/考前背诵卡_Ch1-9_全学期英文满分表达与适用条件大全.md) · [PDF](ME310-Fluid-Mechanics/pdf/ME310_Ch1-9_全学期考前背诵卡_英文表达与适用条件大全.pdf)
- **Ch 7–9 Quick Flashcards**: [Markdown](ME310-Fluid-Mechanics/notes/考前背诵卡_Ch7-9_高频英文表达与公式速记.md) · [PDF](ME310-Fluid-Mechanics/pdf/ME310_Ch7-9_考前背诵卡_英文满分表达.pdf)
- **Pitfall & Exam-Strategy Handbooks**: [Ch 1–3](ME310-Fluid-Mechanics/notes/专题复习_Ch1-3_出题思路与防坑手册.md) · [Ch 4–6](ME310-Fluid-Mechanics/notes/专题复习_Ch4-6_出题思路与防坑手册.md)

### Original Practice Exams (with Solutions & Diagrams)
- **Ch 1–6 Mock Exam (Set 1)**: [Markdown](ME310-Fluid-Mechanics/notes/刷题训练_Ch1-6_仿教授真题套卷.md) · [PDF](ME310-Fluid-Mechanics/pdf/ME310_Ch1-6_仿教授真题刷题卷.pdf)
- **Ch 1–6 Mock Exam (Set 2)**: [Markdown](ME310-Fluid-Mechanics/notes/刷题训练_Ch1-6_仿教授真题套卷_Set2.md) · [PDF](ME310-Fluid-Mechanics/pdf/ME310_Ch1-6_仿教授真题刷题卷_Set2.pdf)
- **Ch 7–9 Mock Exam**: [Markdown](ME310-Fluid-Mechanics/notes/刷题训练_Ch7-9_仿教授真题套卷.md) · [PDF](ME310-Fluid-Mechanics/pdf/ME310_Ch7-9_仿教授真题刷题卷.pdf)
- **Ch 1–9 Comprehensive Final Mock Exam**: [Markdown](ME310-Fluid-Mechanics/notes/刷题训练_Ch1-9_全学期终极综合刷题卷.md) · [PDF](ME310-Fluid-Mechanics/pdf/ME310_Ch1-9_全学期终极综合刷题卷.pdf)

---

## 2. ME 340 — Dynamics of Mechanical Systems

### Post-Midterm 2 Deep-Dive Modules (Units 7–11, Bilingual + Original SVG Diagrams)
- [Module 01: State-Space Diagonalization, Decoupling & Matrix Exponential $e^{At}$ (`HW08`)](ME340-Dynamics-of-Mechanical-Systems/notes/Module_01_状态空间对角化与矩阵指数_HW08.md)
- [Module 02: Modal Analysis, Mode Shapes & Tuned Mass Damper (`HW09`)](ME340-Dynamics-of-Mechanical-Systems/notes/Module_02_模态分析与调谐质量阻尼器_HW09.md)
- [Module 03: Mechanical System Modeling — FBD, Rolling & Gear Trains (`HW10`)](ME340-Dynamics-of-Mechanical-Systems/notes/Module_03_机械系统建模_FBD滚动与齿轮_HW10.md)
- [Module 04: Lagrangian Mechanics & Generalized Forces (`HW11`)](ME340-Dynamics-of-Mechanical-Systems/notes/Module_04_拉格朗日力学与广义力_HW11.md)
- [Module 05: Equilibrium Points, Linearization & Local Stability (`HW12`)](ME340-Dynamics-of-Mechanical-Systems/notes/Module_05_平衡点与线性化稳定性_HW12.md)

---

## 3. STAT 400 — Statistics and Probability I

### Study Guides & Hypothesis Testing Templates
- [Post-Midterm 3 Complete Review Guide (`双样本均值/比例、单方差、Power 与卡方检验`)](STAT400-Statistics-and-Probability-I/notes/Exam3后全考点复习讲义_双样本_单方差_Power与卡方检验.md)
- **Hypothesis Testing 4-Drawer Step-by-Step Templates**: [Markdown](STAT400-Statistics-and-Probability-I/notes/假设检验_4大抽屉完整解题模板.md) · [PDF](STAT400-Statistics-and-Probability-I/pdf/STAT400_假设检验4大抽屉完整解题模板.pdf)

### Original Practice Exam PDFs (with Full Step-by-Step Solutions)
- [Post-Midterm 3 Practice Set (Two-Sample, One-Variance, Power & $\chi^2$)](STAT400-Statistics-and-Probability-I/pdf/STAT400_Mid3后全考点刷题卷_HW13-14.pdf)
- [Power, One-Variance & $\chi^2$ Focused Practice Set](STAT400-Statistics-and-Probability-I/pdf/STAT400_HW14专项仿题刷题卷.pdf)
- [All-Type Hypothesis Testing 8-Problem Blind-Selection Mock Exam](STAT400-Statistics-and-Probability-I/pdf/STAT400_假设检验全类型8题仿真考试卷.pdf)
- [Full-Semester 8-Problem Final Mock Exam](STAT400-Statistics-and-Probability-I/pdf/STAT400_Fall2026_终极8题全真押题模拟卷.pdf)

---

## 4. AI-Assisted Study Workflow

- [`workflow/AGENTS.md`](workflow/AGENTS.md) — The unified rule file used across AI coding agents (Antigravity, Codex, Claude Code, etc.) during finals prep: bilingual concept-first explanations, English exam-keyword highlights, active-recall checklists, mistake logging, and clean SVG diagram standards.

---

## Academic Integrity & Disclaimer

All notes, SVG diagrams, formula sheets, and mock practice exams in this repository are **original student-authored study materials**. No official instructor lecture slides, homework solution keys, lab handouts, or copyrighted past exams from UIUC are included. Use these materials for conceptual learning and self-study only, and always follow the [UIUC Student Code on Academic Integrity](https://studentcode.illinois.edu/).
