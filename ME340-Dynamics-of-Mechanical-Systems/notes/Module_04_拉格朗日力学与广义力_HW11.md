# ME 340 · Module 4 复习讲义：拉格朗日力学与广义力 (Lagrangian Mechanics)

> **对应资料**：
> - 课程大纲：`FA26_ME340_Syllabus_08252026.pdf`（Unit 10：Lagrangian mechanics）
> - 核心作业与官方解答：`HW11.pdf`（Q1–Q4 全套）· `HW11_Solutions.pdf` · 衔接题 `HW12_Solutions.pdf`（Q1 冥王星-卡戎双星）
> - 配套实验与题库：`Lab7_handout.pdf`（单摆/细杆/双摆）· `final_practice.pdf`（#34–#43 小车摆、能量法、多连杆）
>
> **复习定位**：Module 3 的牛顿-欧拉法遇到**双摆、小车-倒立摆、滑套转动杆、曲面滑行**这种复杂机构时，光画 FBD 找铰链约束力、法向支持力就能让人画崩溃。**拉格朗日力学 (Lagrangian Mechanics)** 只用标量**能量 ($T$ 和 $V$)**，**完全不用画 FBD、自动消灭所有理想约束力**，按固定 5 步求导就直接出完整运动方程！

---

## 1. 先讲大白话：拉格朗日方程为什么这么好用？

用牛顿定律（矢量）建模，就像记账时要把每一笔内部转账（绳子拉力、地面支持力、铰链反力、无滑静摩擦力）全写出来再费劲消掉；
用**拉格朗日力学（标量能量）**建模，只关心两笔干净的总账：
- **总动能 (Total Kinetic Energy) $T$**：系统动起来有多少能量（质心平动 $\frac{1}{2}mv_G^2$ + 绕质心转动 $\frac{1}{2}I_G\dot{\theta}^2$）；
- **总势能 (Total Potential Energy) $V$**：系统存了多少位置能量（重力 $mgy$ + 弹簧 $\frac{1}{2}k(\Delta x)^2$ + 万有引力等）。

构造**拉格朗日量 (Lagrangian)**：
$$\boxed{L = T - V}$$
对每个独立的**广义坐标 (generalized coordinate)** $q_i$（$i = 1, \dots, n$），直接套**欧拉-拉格朗日方程 (Euler-Lagrange equation)**：
$$\boxed{\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{q}_i}\right) - \frac{\partial L}{\partial q_i} = Q_i}$$
- 如果系统**没有外力和阻尼（保守系统 conservative）**：右边直接 $Q_i = 0$！
- 如果有**非保守外力或粘性阻尼**（`HW11 Q1, Q3, Q4` 重点考！）：用下面的**虚功法 (Virtual Work)** 算出右边对应的**广义非保守力 (generalized non-conservative force)** $Q_i$！

![拉格朗日力学 5 步万能流水线](assets/m4_01_lagrange_workflow.svg)

---

## 2. 两大必考核心技能（`HW11` 全部丢分点都在这里！）

### 2.1 技能 #1：虚功法求广义力 $Q_i$（`HW11 Q1, Q3, Q4` 官方标准做法！）
当系统受到外部推力/力矩 $\mathbf{F}$ 或阻力（如线性阻力 $\mathbf{F} = -b\dot{\mathbf{r}}$）时，怎么严格算出 $Q_i$ 且绝不写错正负号？

**官方 3 行万能模板**：
1. 写出非保守力的矢量 $\mathbf{F}$ 和它**作用点的位置矢量** $\mathbf{r}_f(q_1, q_2)$；
2. 写出该作用点的**虚位移 (virtual displacement)**（全微分公式！）：
   $$d\mathbf{r}_f = \frac{\partial \mathbf{r}_f}{\partial q_1}dq_1 + \frac{\partial \mathbf{r}_f}{\partial q_2}dq_2$$
3. 做矢量点乘得到**非保守虚功 (virtual work)** $dW_{nc}$，读出每个 $dq_i$ 前面的系数就是 $Q_i$：
   $$\boxed{dW_{nc} = \mathbf{F}\cdot d\mathbf{r}_f = Q_1\,dq_1 + Q_2\,dq_2}$$

> [!TIP]
> **阻尼器快捷外挂（瑞利耗散函数 Rayleigh Dissipation Function）**：
> 如果非保守力是普通线性阻尼器（阻尼系数 $b$，两端相对速度 $\Delta\dot{x}$），除了虚功法，也可以直接写 $D = \frac{1}{2}b(\Delta\dot{x})^2$，对应的广义阻尼力就是 $Q_{i,\text{damp}} = -\frac{\partial D}{\partial \dot{q}_i}$（放到方程左边即 $+\frac{\partial D}{\partial \dot{q}_i}$）！用 `HW11 Q4(b)` 验算一下：阻力速度 $v^2 = (1+(f')^2)\dot{x}^2 \implies D = \frac{1}{2}b(1+(f')^2)\dot{x}^2 \implies -\frac{\partial D}{\partial \dot{x}} = -b\dot{x}(1+(f')^2)$，跟虚功法结果 100% 一致！

### 2.2 技能 #2：求导的致命陷阱——$\frac{\partial}{\partial q_i}$ vs $\frac{d}{dt}(\cdot)$
- **算偏导 $\frac{\partial L}{\partial \dot{q}_i}$ 和 $\frac{\partial L}{\partial q_i}$ 时**：把 $q_1, q_2, \dot{q}_1, \dot{q}_2$ 当成**彼此毫无关系的独立符号**！
- **算时间全导数 $\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{q}_i}\right)$ 时**：所有 $q_k(t)$ 和 $\dot{q}_k(t)$ 都是时间 $t$ 的函数！**必须对每一项用乘积法则 (product rule) 和链式法则 (chain rule)**！
  - 例（`HW11 Q3`）：$\frac{\partial L}{\partial \dot{\theta}} = 2m(x^2 - 2x + 2)\dot{\theta}$。对 $t$ 求导时，前面的 $(x^2 - 2x + 2)$ 也会随 $t$ 变！所以：
    $$\frac{d}{dt}\!\left[2m(x^2 - 2x + 2)\dot{\theta}\right] = 2m(x^2 - 2x + 2)\ddot{\theta} + 2m(2x\dot{x} - 2\dot{x})\dot{\theta} = 2m(x^2 - 2x + 2)\ddot{\theta} + 4m(x-1)\dot{x}\dot{\theta}$$
    *(如果漏掉后面那项科里奥利力 $4m(x-1)\dot{x}\dot{\theta}$，直接扣大半分！)*

---

## 3. ME 340 四大必考运动学速度合成模板（分 4 块清晰速查！）

在拉格朗日大题里，**80% 的功夫在于正确写出质点/刚体的位置 $\mathbf{r}$ 与速度平方 $\dot{\mathbf{r}}\cdot\dot{\mathbf{r}}$（也就是备齐原料 $T$ 和 $V$）**。先看 4 张干净示意图，再对照下面 4 个独立板块的清晰公式：

![四大必考运动学示意图](assets/m4_02_kinematics_templates.svg)

---

### 3.1 模板 ①：小车-摆系统 (Cart-Pendulum, `final_practice` #34–#41 头号热门！)
小车质量 $M$ 沿水平轨道移动（位移 $x$，可选接弹簧 $k$），摆球质量 $m$ 由长 $L$ 轻杆挂在小车下（向下垂直为 $\theta = 0$，广义坐标 $q = (x, \theta)$）：

- **位置与速度**：
  - 小车：$x_c = x \implies T_c = \frac{1}{2}M\dot{x}^2$
  - 摆球：
    $$x_p = x + L\sin\theta, \qquad y_p = -L\cos\theta$$
    $$\dot{x}_p = \dot{x} + L\dot{\theta}\cos\theta, \qquad \dot{y}_p = L\dot{\theta}\sin\theta$$
- **速度平方（展开必现 $\cos\theta$ 交叉项！）**：
  $$v_p^2 = \dot{x}_p^2 + \dot{y}_p^2 = \dot{x}^2 + 2L\dot{x}\dot{\theta}\cos\theta + L^2\dot{\theta}^2$$
- **原料 $T, V, L$**（若小车接弹簧 $k$ 则多 $+\frac{1}{2}kx^2$）：
  $$T = \frac{1}{2}(M+m)\dot{x}^2 + mL\dot{x}\dot{\theta}\cos\theta + \frac{1}{2}mL^2\dot{\theta}^2, \qquad V = -mgL\cos\theta + \frac{1}{2}kx^2$$
- **代入 Euler-Lagrange 得最终 EOM**：
  - 对 $x$：$(M+m)\ddot{x} + mL\ddot{\theta}\cos\theta - mL\dot{\theta}^2\sin\theta + kx = f(t)$
  - 对 $\theta$：$mL\ddot{x}\cos\theta + mL^2\ddot{\theta} + mgL\sin\theta = 0$
  *(倒立摆变式：只把 $y_p$ 改为 $+L\cos\theta$，则动能 $T$ **完全不变**，势能变号为 $V = +mgL\cos\theta$，第 2 式重力项变成 **$-mgL\sin\theta$**！小角度线性化直接令 $\cos\theta\to 1,\;\sin\theta\to\theta,\;\dot{\theta}^2\to 0$！)*

---

### 3.2 模板 ②：极坐标 / 滑套转动杆 (`HW11 Q3` 通用杆长 $L$ 版)
质量沿总长为 $L$ 的转动杆径向滑动（广义坐标 $q = (x, \theta)$，右质量径向坐标 $r_1 = x$，左质量在反向距 $L - x$ 处、径向坐标 $r_2 = x - L$）：

- **极坐标万能位置与速度平方公式**：
  $$\mathbf{r} = \begin{bmatrix} r\cos\theta \\ r\sin\theta \end{bmatrix} \implies \dot{\mathbf{r}} = \begin{bmatrix} \dot{r}\cos\theta - r\dot{\theta}\sin\theta \\ \dot{r}\sin\theta + r\dot{\theta}\cos\theta \end{bmatrix} \implies \boxed{\dot{\mathbf{r}}\cdot\dot{\mathbf{r}} = \dot{r}^2 + r^2\dot{\theta}^2}$$
  *(记忆要点：展开平方时交叉项 $-2r\dot{r}\dot{\theta}\sin\theta\cos\theta$ 与 $+2r\dot{r}\dot{\theta}\sin\theta\cos\theta$ **精确抵消为 $0$**！)*
- **代入通用杆长 $L$（$r_1 = x,\; r_2 = x - L$）**：
  $$T = \frac{1}{2}m\bigl[\dot{x}^2 + x^2\dot{\theta}^2 + \dot{x}^2 + (x - L)^2\dot{\theta}^2\bigr] = m\dot{x}^2 + m\left(x^2 - Lx + \frac{L^2}{2}\right)\dot{\theta}^2$$
  $$V = \frac{1}{2}k\left(x - \frac{L}{2}\right)^2 + mg(2x - L)\sin\theta \qquad \text{（}x = \frac{L}{2}\text{ 为杆居中、弹簧原长位置！）}$$
- **外力 $f$ 竖直向下作用于左端 $m_2$ 时的广义力**：
  $$Q_x = -f\sin\theta, \qquad Q_\theta = f(L - x)\cos\theta$$
  *(特例验算：代入 `HW11 Q3` 的 $L = 2\text{ m}$，立刻退化回 $T = m\dot{x}^2 + m(x^2-2x+2)\dot{\theta}^2$、$V = \frac{1}{2}k(x-1)^2 + 2mg(x-1)\sin\theta$ 与 $Q_\theta = f(2-x)\cos\theta$ ✓！)*

---

### 3.3 模板 ③：轮上无滑移滚板 (`HW11 Q1` 速度两倍陷阱！)
木板（质量 $M$）压在两个相同轮子（每个质量 $m$、半径 $R$、转动惯量 $J$）顶上，轮与地、板与轮均无滑移（广义坐标只有 1 个：$q = \theta$）：

- **核心运动学关系（必背陷阱！）**：
  - 轮底接触点瞬时速度 $= 0$；
  - 轮心位移 $= R\theta$，轮心速度 $= R\dot{\theta}$；
  - **轮顶（木板）位移 $= 2R\theta$，木板速度 $= 2R\dot{\theta}$**（轮心的 **2 倍**！）。
- **原料 $T, V$ 与虚功广义力 $Q_\theta$**：
  - 单个轮子（平动 + 转动）：$T_w = \frac{1}{2}m(R\dot{\theta})^2 + \frac{1}{2}J\dot{\theta}^2$
  - 木板（纯平动）：$T_b = \frac{1}{2}M(2R\dot{\theta})^2 = 2MR^2\dot{\theta}^2$
  - 总动能（**2 个轮子** + 1 块板）：
    $$T = 2T_w + T_b = \left(m + 2M + \frac{J}{R^2}\right)R^2\dot{\theta}^2, \qquad V = 0$$
  - 外力 $F$ 与木板正移动反向 $\implies$ 虚功 $dW_{nc} = -F(2R\,d\theta) \implies Q_\theta = -2FR$。

---

### 3.4 模板 ④：曲面滑行 $y = f(x)$ (`HW11 Q4`) & 双摆 (`Lab 7`)

- **曲面滑行 $y = f(x)$（`HW11 Q4`，广义坐标 $q = x$）**：
  - 位置与速度：
    $$\mathbf{r} = \begin{bmatrix} x \\ f(x) \end{bmatrix} \implies \dot{\mathbf{r}} = \begin{bmatrix} \dot{x} \\ f'(x)\dot{x} \end{bmatrix} \implies v^2 = \Bigl[1 + \bigl(f'(x)\bigr)^2\Bigr]\dot{x}^2$$
  - 原料 $T, V$ 与线性阻尼广义力（$\mathbf{F} = -b\dot{\mathbf{r}}$）：
    $$T = \frac{1}{2}m\Bigl[1 + \bigl(f'(x)\bigr)^2\Bigr]\dot{x}^2, \qquad V = mg\,f(x), \qquad Q_x = -b\dot{x}\Bigl[1 + \bigl(f'(x)\bigr)^2\Bigr]$$

- **双摆（`Lab 7` + `final_practice` #43，广义坐标 $q = (\theta_1, \theta_2)$，竖直向下为 $0$）**：
  - 质点 1：$x_1 = L_1\sin\theta_1,\;\; y_1 = -L_1\cos\theta_1 \implies v_1^2 = L_1^2\dot{\theta}_1^2$
  - 质点 2：$x_2 = L_1\sin\theta_1 + L_2\sin\theta_2,\;\; y_2 = -L_1\cos\theta_1 - L_2\cos\theta_2$
  - 质点 2 速度平方（用 $\cos\theta_1\cos\theta_2 + \sin\theta_1\sin\theta_2 = \cos(\theta_1 - \theta_2)$ 化简！）：
    $$v_2^2 = L_1^2\dot{\theta}_1^2 + L_2^2\dot{\theta}_2^2 + 2L_1 L_2\dot{\theta}_1\dot{\theta}_2\cos(\theta_1 - \theta_2)$$
  - 总动能与总势能：
    $$T = \frac{1}{2}(m_1+m_2)L_1^2\dot{\theta}_1^2 + \frac{1}{2}m_2 L_2^2\dot{\theta}_2^2 + m_2 L_1 L_2\dot{\theta}_1\dot{\theta}_2\cos(\theta_1-\theta_2)$$
    $$V = -(m_1+m_2)gL_1\cos\theta_1 - m_2 g L_2\cos\theta_2$$

---

## 4. `HW11` Q1–Q4 + `HW12 Q1` 官方满分逐题精讲

### 4.1 `HW11 Q1`：木板在两个无滑滚动轮子顶部平动（$2R\theta$ 速度坑！）
**系统**：质量 $M$ 的木板放在两个相同轮子（每个质量 $m$、半径 $R$、惯量 $J$）顶部，轮与地、板与轮均无滑移；水平外力 $F$ 作用在木板上（方向与 $\theta$ 导致木板前进的方向**相反**）。

- **(a) 求总动能 $T$**：
  - 轮子转角 $\theta$ 时，轮心位移 $= R\theta$（速度 $R\dot{\theta}$），**轮子最高点（木板）速度 $= \text{轮心速度} + \text{转动线速度} = R\dot{\theta} + R\dot{\theta} = 2R\dot{\theta}$**（位移 $= 2R\theta$）！
  - 每个轮子（平动 + 转动）：$T_w = \frac{1}{2}m(R\dot{\theta})^2 + \frac{1}{2}J\dot{\theta}^2$
  - 木板（纯平动）：$T_b = \frac{1}{2}M(2R\dot{\theta})^2 = 2MR^2\dot{\theta}^2$
  - 总动能（**2 个轮子** + 1 块板）：
    $$T = 2T_w + T_b = (m + 2M)R^2\dot{\theta}^2 + J\dot{\theta}^2 = \left(m + 2M + \frac{J}{R^2}\right)R^2\dot{\theta}^2$$
- **(b) 求广义力 $Q_\theta$ 与 EOM**：
  - 水平运动故 $V = 0 \implies L = T$。
  - 当轮子有虚转角 $d\theta$ 时，木板沿外力 $F$ 的**反方向**移动了 $2R\,d\theta$，故虚功：
    $$dW_{nc} = -F(2R\,d\theta) \implies Q_\theta = \frac{dW_{nc}}{d\theta} = -2FR$$
  - 代入 Euler-Lagrange（注意 $\frac{\partial L}{\partial \dot{\theta}}$ 把平方求导掉出系数 **2**！）：
    $$\frac{d}{dt}\!\left[2\left(m + 2M + \frac{J}{R^2}\right)R^2\dot{\theta}\right] - 0 = -2FR \implies \left(m + 2M + \frac{J}{R^2}\right)R\ddot{\theta} + F = 0$$

---

### 4.2 `HW11 Q2`：U 型管液柱自由振荡

![HW11 Q2 与 HW12 Q1 建模速查图](assets/m4_03_hw11_systems_summary.svg)

**系统**：截面积 $A$、密度 $\rho$ 的不可压液体装在 U 型管中，总液柱长 $L = 2(H_0 + B)$，右侧液面升高 $x$、左侧下降 $x$。
- **(a) 总动能**：整段液体同速 $\dot{x}$，总质量 $m = \rho A L \implies T = \frac{1}{2}\rho A L \dot{x}^2$。
- **(b) 重力势能 $V = mgh$（拆成左、右、底三段算质心！）**：
  - 右柱：$m_R = \rho A(H_0+x)$，质心高 $h_R = \frac{1}{2}(H_0+x)$；
  - 左柱：$m_L = \rho A(H_0-x)$，质心高 $h_L = \frac{1}{2}(H_0-x)$；
  - 水平底段：$m_M = \rho A(2B)$，质心高 $h_M = \frac{1}{2}D$；
  - 三段势能相加（注意 $(H_0+x)^2 + (H_0-x)^2 = 2H_0^2 + 2x^2$！）：
    $$V = \frac{1}{2}\rho A g(H_0+x)^2 + \frac{1}{2}\rho A g(H_0-x)^2 + \rho A g B D = \rho A g(H_0^2 + x^2) + \rho A g B D$$
- **(c)–(d) Euler-Lagrange 与自由解**：
  - $L = \frac{1}{2}\rho A L\dot{x}^2 - \rho A g(H_0^2+x^2) - \rho A g B D$
  - $\frac{d}{dt}(\rho A L\dot{x}) - (-2\rho A g x) = 0 \implies \ddot{x} + \frac{2g}{L}x = 0$
  - 初值 $x(0)=x_0,\; \dot{x}(0)=0 \implies x(t) = x_0\cos\!\left(\sqrt{\frac{2g}{L}}\,t\right)$，固有频率 $\omega_n = \sqrt{\frac{2g}{L}}$！

---

### 4.3 `HW11 Q3`：滑套转动杆 + 居中弹簧 + 竖直外力 $f$（考场天花板级综合题！）
**系统**：长 $2\text{ m}$ 的无质量杆两端各装质量 $m$，在铰接滑套内无摩擦滑动并旋转（坐标 $x, \theta$），内部弹簧 $k$ 在 $x=1$（居中）时原长，左端质量 $m_2$ 受竖直向下外力 $f$。
1. **位置与速度平方（极坐标公式 $\dot{\mathbf{r}}\cdot\dot{\mathbf{r}} = \dot{r}^2 + r^2\dot{\theta}^2$ 秒杀！）**：
   - 右质量 $m_1$：$\mathbf{r}_1 = \begin{bmatrix} x\cos\theta \\ x\sin\theta \end{bmatrix} \implies \dot{\mathbf{r}}_1\cdot\dot{\mathbf{r}}_1 = \dot{x}^2 + x^2\dot{\theta}^2$
   - 左质量 $m_2$（在反向距 $2-x$ 处，即径向坐标 $x-2$）：$\mathbf{r}_2 = \begin{bmatrix} (x-2)\cos\theta \\ (x-2)\sin\theta \end{bmatrix} \implies \dot{\mathbf{r}}_2\cdot\dot{\mathbf{r}}_2 = \dot{x}^2 + (x-2)^2\dot{\theta}^2$
2. **写 $T, V, L$**：
   $$T = \frac{1}{2}m\bigl[2\dot{x}^2 + (2x^2 - 4x + 4)\dot{\theta}^2\bigr] = m\dot{x}^2 + m(x^2 - 2x + 2)\dot{\theta}^2$$
   $$V = \frac{1}{2}k(x-1)^2 + mgx\sin\theta + mg(x-2)\sin\theta = \frac{1}{2}k(x-1)^2 + 2mg(x-1)\sin\theta$$
   $$L = m\dot{x}^2 + m(x^2 - 2x + 2)\dot{\theta}^2 - \frac{1}{2}k(x-1)^2 - 2mg(x-1)\sin\theta$$
3. **虚功法算广义力 $Q_x, Q_\theta$**：
   - 力矢量 $\mathbf{F} = \begin{bmatrix}0 \\ -f\end{bmatrix}$，作用点 $\mathbf{r}_f = \mathbf{r}_2 = \begin{bmatrix}(x-2)\cos\theta \\ (x-2)\sin\theta\end{bmatrix}$；
   - 虚位移：$d\mathbf{r}_f = \frac{\partial \mathbf{r}_f}{\partial x}dx + \frac{\partial \mathbf{r}_f}{\partial \theta}d\theta = \begin{bmatrix} \cos\theta\,dx - (x-2)\sin\theta\,d\theta \\ \sin\theta\,dx + (x-2)\cos\theta\,d\theta \end{bmatrix}$；
   - 点乘（只需要看第 2 行！）：
     $$dW_{nc} = \mathbf{F}\cdot d\mathbf{r}_f = -f\sin\theta\,dx - f(x-2)\cos\theta\,d\theta \implies Q_x = -f\sin\theta,\quad Q_\theta = f(2-x)\cos\theta$$
4. **两条完整运动方程**：
   - 对 $x$：$2m\ddot{x} - 2m(x-1)\dot{\theta}^2 + k(x-1) + 2mg\sin\theta = -f\sin\theta$
   - 对 $\theta$：$2m(x^2-2x+2)\ddot{\theta} + 4m(x-1)\dot{x}\dot{\theta} + 2mg(x-1)\cos\theta = f(2-x)\cos\theta$

---

### 4.4 `HW11 Q4`：甘道夫沿任意山坡 $y = f(x)$ 滑雪 + 线性雪阻
- **(a) 无摩擦运动方程**：
  - $\mathbf{r} = \begin{bmatrix}x \\ f(x)\end{bmatrix} \implies \dot{\mathbf{r}} = \begin{bmatrix}\dot{x} \\ f'(x)\dot{x}\end{bmatrix} \implies T = \frac{1}{2}m\bigl[1 + (f'(x))^2\bigr]\dot{x}^2,\;\; V = mgf(x)$。
  - 求偏导与全导数（**核心链式法则练习！**）：
    - $\frac{\partial L}{\partial \dot{x}} = m\bigl[1 + (f')^2\bigr]\dot{x} \implies \frac{d}{dt}\left(\frac{\partial L}{\partial \dot{x}}\right) = m\bigl[1 + (f')^2\bigr]\ddot{x} + 2m f' f'' \dot{x}^2$
    - $\frac{\partial L}{\partial x} = m f' f'' \dot{x}^2 - mg f'$
  - 两式相减（注意 $2m f' f'' \dot{x}^2 - m f' f'' \dot{x}^2 = +m f' f'' \dot{x}^2$！）并消去 $m$：
    $$\bigl[1 + (f'(x))^2\bigr]\ddot{x} + f'(x)\bigl[f''(x)\dot{x}^2 + g\bigr] = 0$$
- **(b) 加线性阻力 $\mathbf{F} = -b\dot{\mathbf{r}}$ 时的广义力 $Q_x$**：
  - $\mathbf{F} = \begin{bmatrix}-b\dot{x} \\ -b f'(x)\dot{x}\end{bmatrix}$，$d\mathbf{r} = \begin{bmatrix}1 \\ f'(x)\end{bmatrix}dx$；
  - $dW_{nc} = \mathbf{F}\cdot d\mathbf{r} = -b\dot{x}\bigl[1 + (f'(x))^2\bigr]\,dx \implies Q_x = -b\dot{x}\bigl[1 + (f'(x))^2\bigr]$。

---

### 4.5 `HW12 Q1`（Lagrange 补全）：冥王星-卡戎双星系统
- 4 个广义坐标 $(x_p, y_p, x_c, y_c)$，距离 $r = \sqrt{(x_c-x_p)^2 + (y_c-y_p)^2}$；
- $T = \frac{1}{2}m_p(\dot{x}_p^2+\dot{y}_p^2) + \frac{1}{2}m_c(\dot{x}_c^2+\dot{y}_c^2)$，$V = -\frac{G m_p m_c}{r} \implies L = T + \frac{G m_p m_c}{r}$；
- 链式求导：$\frac{\partial}{\partial x_c}(r^{-1}) = -r^{-2}\cdot\frac{x_c-x_p}{r} = -\frac{x_c-x_p}{r^3}$；
- 代入卡戎 ($x_c, y_c$) 的 Euler-Lagrange 并约去 $m_c$：
  $$\ddot{x}_c + \frac{G m_p}{r^3}(x_c - x_p) = 0, \qquad \ddot{y}_c + \frac{G m_p}{r^3}(y_c - y_p) = 0$$

---

## 5. 📌 本模块 Cheat Sheet 速抄清单

1. **Euler-Lagrange 主方程**：$L = T - V$（**切记减号！**），$\dfrac{d}{dt}\!\left(\dfrac{\partial L}{\partial \dot{q}_i}\right) - \dfrac{\partial L}{\partial q_i} = Q_i$。
2. **虚功法算 $Q_i$**：$d\mathbf{r}_f = \sum \dfrac{\partial \mathbf{r}_f}{\partial q_i}dq_i \implies dW_{nc} = \mathbf{F}\cdot d\mathbf{r}_f = \sum Q_i\,dq_i$（线性阻尼捷径：$D = \frac{1}{2}b v_{\text{rel}}^2 \implies Q_{i,\text{damp}} = -\frac{\partial D}{\partial \dot{q}_i}$）。
3. **三大高频速度平方**：
   - 极坐标 $\mathbf{r} = [r\cos\theta,\; r\sin\theta]^\top \implies \dot{\mathbf{r}}\cdot\dot{\mathbf{r}} = \dot{r}^2 + r^2\dot{\theta}^2$；
   - 小车-摆（向下 $\theta=0$）：$v_p^2 = \dot{x}^2 + 2L\dot{x}\dot{\theta}\cos\theta + L^2\dot{\theta}^2$；
   - 曲线 $y=f(x)$：$v^2 = \bigl[1+(f'(x))^2\bigr]\dot{x}^2$；轮顶滚板位移 $= 2R\theta$。
4. **刚体动能**：$T = \frac{1}{2}m v_G^2 + \frac{1}{2}I_G\dot{\theta}^2$（或绕**固定铰支座 $O$** 纯转动 $T = \frac{1}{2}I_O\dot{\theta}^2$，如细杆端点 $\frac{1}{3}ML^2$）。

---

## 6. 英文题干高频关键词速查

- *"generalized coordinates $q_i$"* $\to$ 独立自由度坐标
- *"Lagrangian $L = T - V$"* / *"Euler-Lagrange equations"* $\to$ 走 5 步能量求导，免画 FBD
- *"generalized non-conservative force $Q_i$"* / *"virtual work $dW_{nc}$"* $\to$ 写 $\mathbf{F}\cdot d\mathbf{r}_f = \sum Q_i\,dq_i$
- *"rolls without slipping atop wheels"* $\to$ 轮心走 $R\theta$，轮顶走 $2R\theta$！
- *"derive the small-angle equations using Lagrange's equations"* $\to$ 写出完整非线性 EOM 后令 $\sin\theta\approx\theta,\;\cos\theta\approx 1,\;\dot{\theta}^2\approx 0$

---

## 7. 本章概念与实战自测（共 6 题）

1. **为什么拉格朗日方程不用算地面法向支持力 $N$ 和无滑静摩擦力 $f$？**
<details>
<summary>点击查看解析</summary>

因为理想约束力（垂直于轨道的支持力 $N$、无滑滚动接触点瞬时速度为 0 处的静摩擦力 $f$、刚性轻杆内力）在虚位移方向上**做的虚功精确为 $0$**（$dW_{\text{constraint}} = 0$），所以它们根本不会出现在广义力 $Q_i$ 里！
</details>

2. **轮顶速度检验**：在 `HW11 Q1` 里，如果轮子半径 $R = 0.5\text{ m}$，轮心向右移动了 $1\text{ m}$，顶上的木板向右移动了多少米？为什么？
<details>
<summary>点击查看解析</summary>

移动了 **$2\text{ m}$**！无滑滚动时，轮底接触点瞬时速度为 $0$，轮心速度为 $R\dot{\theta}$，轮顶速度是轮心的 **2 倍**（$2R\dot{\theta}$），因此木板位移 $2R\theta = 2\times 1 = 2\text{ m}$。
</details>

3. **求导防漏项练习**：已知 $L = \frac{1}{2}m(x^2\dot{\theta}^2 + \dot{x}^2) - mgx\sin\theta$，快速写出 $\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{\theta}}\right)$ 和 $\frac{\partial L}{\partial x}$。
<details>
<summary>点击查看解析</summary>

- $\frac{\partial L}{\partial \dot{\theta}} = m x^2\dot{\theta} \implies \frac{d}{dt}(m x^2\dot{\theta}) = m x^2\ddot{\theta} + 2m x\dot{x}\dot{\theta}$（别漏 $2mx\dot{x}\dot{\theta}$！）
- $\frac{\partial L}{\partial x} = m x\dot{\theta}^2 - mg\sin\theta$（别漏动能里的 $+mx\dot{\theta}^2$ 离心力项！）
</details>

4. **广义力快算**：一根长 $L$ 的单摆（坐标为与竖直向下夹角 $\theta$），在摆球（$\mathbf{r} = [L\sin\theta,\; -L\cos\theta]^\top$）处施加一个水平向右的恒力 $\mathbf{F} = [F_0,\; 0]^\top$，求广义力 $Q_\theta$。
<details>
<summary>点击查看解析</summary>

$d\mathbf{r} = \begin{bmatrix}L\cos\theta \\ L\sin\theta\end{bmatrix}d\theta \implies dW_{nc} = \mathbf{F}\cdot d\mathbf{r} = F_0 L\cos\theta\,d\theta \implies Q_\theta = F_0 L\cos\theta$！（物理直觉也完全吻合：水平力 $F_0$ 对支点的力臂刚好是 $L\cos\theta$！）
</details>

5. **小车-摆耦合符号**：在小车-摆的动能 $T = \frac{1}{2}(M+m)\dot{x}^2 + mL\dot{x}\dot{\theta}\cos\theta + \frac{1}{2}mL^2\dot{\theta}^2$ 中，如果把摆改成**倒立摆**（$\theta=0$ 在正上方，向右偏为正），$\cos\theta$ 交叉项的符号变不变？势能 $V$ 怎么变？
<details>
<summary>点击查看解析</summary>

- 倒立摆坐标 $x_p = x + L\sin\theta,\; y_p = +L\cos\theta \implies \dot{x}_p = \dot{x}+L\dot{\theta}\cos\theta,\; \dot{y}_p = -L\dot{\theta}\sin\theta$，所以速度平方 $v_p^2 = \dot{x}^2 + 2L\dot{x}\dot{\theta}\cos\theta + L^2\dot{\theta}^2$ **动能完全不变**！
- **势能反号**：从 $V = -mgL\cos\theta$ 变成 **$V = +mgL\cos\theta$**！
</details>

6. **能量法判适用性**：遇到下面哪种题，选 Lagrange 比画 FBD 爽 10 倍？
   - (a) 两个水平方块连着弹簧和阻尼器
   - (b) 小车上挂着一个摆，或者两个摆连在一起（双摆）
<details>
<summary>点击查看解析</summary>

选 **(b)**！方块水平弹簧链（a）直接看图 3 秒写 $M, B, K$ 矩阵最快；而小车-摆、双摆、滑套杆、曲面滑行（b）用牛顿法要拆无数铰链反力和法向力，用 Lagrange 写 $T, V$ 一步出方程，零约束力烦恼！
</details>
