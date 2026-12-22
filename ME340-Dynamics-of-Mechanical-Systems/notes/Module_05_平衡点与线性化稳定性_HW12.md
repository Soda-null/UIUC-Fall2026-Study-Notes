# ME 340 · Module 5 复习讲义：平衡点、工作点、线性化与局部稳定性

> **对应资料**：
> - 课程大纲：`FA26_ME340_Syllabus_08252026.pdf`（Unit 11：Equilibrium points & linearization）
> - 核心作业与官方解答：`HW12_Solutions.pdf`（Q2–Q6 全套；Q1 双星系统已归入 Module 4）
> - 配套实验与 Final 题库：`Lab7_handout.pdf`（双摆 4 个平衡点与局部二次拉格朗日 $L_{\text{loc}}$）· `final_practice.pdf`（**#50–#63** 全套线性化与状态空间转换！）
>
> **复习定位**：全学期**压轴收官块**！把前面 Module 4 推出来的非线性运动方程（含 $\sin\theta, x^3, e^{1-x}, x|x|$ 等），在某个**平衡点 / 工作点 (equilibrium / operating point)** 附近拉直成一条**线性 LTI 方程**，从而重新解锁你前面一整学期学过的全部神器：Laplace 变换、Bode 图、状态空间 $A, B, C, D$ 和特征值稳定性！

---

## 1. 先讲大白话：为什么要找「平衡点」并做「线性化」？

现实世界的机械系统几乎都是**非线性 (nonlinear)** 的——单摆有 $\sin\theta$、空气阻力有 $\dot{x}|\dot{x}|$、弹簧拉太长有 $x^3$。非线性方程没有通用的解析解，Laplace 变换、传递函数、矩阵指数 $e^{At}$ 统统用不了！

**工程师的天才妥协方案（切线代替曲线）**：
1. 先找一个系统可以**永远静止不动呆着的位置**——叫做**平衡点 (equilibrium point)**（如果有恒定外力托着，叫做**工作点 operating point $(\bar{x}, \bar{u})$**）；
2. 只要系统只在这个点附近**轻微晃动**（偏移量 $\Delta x = x - \bar{x}$ 很小），把弯曲的非线性曲线放大看，**在局部几乎就是一条切线**：
   $$f(x) \approx f(\bar{x}) + f'(\bar{x})(x - \bar{x})$$
3. 用切线替换曲线后，非线性方程瞬间变成一个关于**偏移变量 (deviation variable)** $\Delta x$（常记作 $\tilde{x}$）的**标准线性 ODE**！进而算它的特征值就能一眼判断这个平衡点稳不稳（像碗底还是像山顶）！

> [!IMPORTANT]
> **考场 3 秒验算铁律（做完线性化必查这 3 条！）**
> 1. **常数项必须 100% 全部抵消！** 如果展开代回后还多出一个孤零零的常数（如 $+2$），说明平衡点 $\bar{x}$ 算错了或忘了拆分恒定输入 $\bar{u}$！
> 2. **绝不能残留任何高阶小量！** 所有 $(\Delta x)^2, (\Delta\dot{x})^2, \Delta x\cdot\Delta\ddot{x}, (\Delta x)^3$ 统统扔掉——最终方程对 $\Delta x, \Delta\dot{x}, \Delta\ddot{x}, \delta u$ 必须严格是一次线性！
> 3. **导数不改变偏移变量！** 因为 $\bar{x}$ 是常数，所以 $\dot{x} = \Delta\dot{x},\;\; \ddot{x} = \Delta\ddot{x},\;\; \dddot{x} = \Delta\dddot{x}$（直接原样抄写，不要多减常数！）。

---

## 2. 平衡点 / 工作点求法与 4 步偏移线性化（`HW12` + `final_practice` #50–#63 核心！）

### 2.1 怎么找平衡点 / 工作点 $(\bar{x}, \bar{u})$？
- **口诀**：**令所有时间导数为 0（$\dot{x} = \ddot{x} = \dddot{x} = 0$）！**
- **如果输入同时含「常数 + 随时间变化项」**（`final_practice` #50–#63 全都是这种考法，比如 $u(t) = 1 + \sin(2t)$）：
  - **第一步必须先拆输入**：$u(t) = \bar{u} + \delta u(t)$，其中 $\bar{u} = 1$ 是恒定工作输入，$\delta u(t) = \sin(2t)$ 是小扰动输入！
  - 求平衡点 $\bar{x}$ 时**只用常数部分 $\bar{u}$**（把 $\sin(2t)$ 扔给后面的扰动项 $\delta u$！）。
- **警惕多平衡点与一族平衡点**：
  - 三角函数（如 $\sin\theta = 0$）有无穷多个周期解 $\theta = k\pi$（单摆下垂 $0$ 与倒立 $\pi$；双摆有 4 个典型组合 $(0,0),(0,\pi),(\pi,0),(\pi,\pi)$！）；
  - 某些变量根本没出现在静态方程里（如 `HW12 Q2` 的转盘角度 $\phi$），说明 $\bar{\phi}$ 可以取**任意实数**！

### 2.2 偏移变量 4 步线性化（零出错流程）
1. **定义偏移变量 (deviation variables)**：
   $$\Delta x(t) = x(t) - \bar{x} \iff x(t) = \bar{x} + \Delta x(t), \qquad \delta u(t) = u(t) - \bar{u} \iff u(t) = \bar{u} + \delta u(t)$$
   *(因为 $\bar{x}$ 是常数，所有导数直接不变：$\dot{x} = \Delta\dot{x},\;\; \ddot{x} = \Delta\ddot{x},\;\; \dddot{x} = \Delta\dddot{x}$！)*
2. **代入原方程，逐个把非线性项在平衡点做一阶泰勒展开**：
   $$f(x) \approx f(\bar{x}) + f'(\bar{x})\,\Delta x$$
   - 多变量非线性项 $f(x, \dot{x}, u)$ 同样直接按偏导展开：
     $$f(x, \dot{x}, u) \approx f(\bar{x}, 0, \bar{u}) + \left.\frac{\partial f}{\partial x}\right|_{\text{eq}}\Delta x + \left.\frac{\partial f}{\partial \dot{x}}\right|_{\text{eq}}\Delta\dot{x} + \left.\frac{\partial f}{\partial u}\right|_{\text{eq}}\delta u$$
3. **3 秒必查验算**：展开后，**所有常数项 ($f(\bar{x})$ 与 $\bar{u}$) 必须 100% 全部抵消**！只要还剩孤立常数，说明 $\bar{x}$ 算错了！
4. **改写符号交卷**（按 `HW12` 官方习惯常把 $\Delta x$ 记成 $\tilde{x}$，状态空间常记成 $\boldsymbol{\eta} = [x-\bar{x},\; \dot{x}]^\top$）：
   - 真实物理坐标的近似解为：$x(t) \approx \bar{x} + \tilde{x}(t)$。

---

## 3. 三大线性化方法对比、6 条必背特殊展开与局部稳定性

### 3.1 什么时候用哪一种线性化方法？

| 线性化方法 | 最适用题型 | 核心操作公式 |
| :--- | :--- | :--- |
| **方法 A：EOM 直接偏移展开**（考场占比 85%） | 单个非线性 ODE（`HW12 Q4–Q6`、`final_practice` #50–#63） | 令 $x = \bar{x} + \Delta x,\; u = \bar{u} + \delta u$，逐项一阶 Taylor 展开并扔掉高阶小量，常数项自动抵消 |
| **方法 B：状态空间 Jacobian 矩阵法** | 直接给多变量一阶非线性系统 $\dot{\mathbf{z}} = \mathbf{f}(\mathbf{z}, \mathbf{u})$ | $\delta\dot{\mathbf{z}} = A\,\delta\mathbf{z} + B\,\delta\mathbf{u}$，其中 $A_{ij} = \left.\dfrac{\partial f_i}{\partial z_j}\right|_{\bar{\mathbf{z}},\bar{\mathbf{u}}},\;\; B_{ij} = \left.\dfrac{\partial f_i}{\partial u_j}\right|_{\bar{\mathbf{z}},\bar{\mathbf{u}}}$ |
| **方法 C：`Lab 7` 二次拉格朗日法 ($L_{\text{loc}}$)** | 直接给复杂拉格朗日量 $L = T - V$（如双摆），想省去先推超长非线性 EOM | 把 $L$ 展开保留到**二阶二次项**（$\Delta q^2, \dot{q}^2$，特别注意 $\cos\theta \approx 1 - \frac{1}{2}\theta^2$），再代回 Euler-Lagrange 直接出线性 EOM |

### 3.2 `final_practice` #50–#63 必背 6 条特殊非线性项展开（第 4–6 条巨坑！）

1. **小角三角近似**：$\sin(\delta) \approx \delta$，$\cos(\delta) \approx 1$（**注意**：用方法 C 二次拉格朗日 $L_{\text{loc}}$ 时必须展开到二阶 $\cos(\delta) \approx 1 - \frac{1}{2}\delta^2$！）
2. **非零平衡点三角近似**：
   $$\sin(\pi + \delta) \approx -\delta, \qquad \cos(\pi + \delta) \approx -1, \qquad \cos\!\left(\frac{\pi}{2} + \delta\right) \approx -\delta$$
3. **指数与幂函数**：
   $$e^{a\Delta x} \approx 1 + a\Delta x, \qquad x^3 \approx \bar{x}^3 + 3\bar{x}^2\,\Delta x$$
4. **带绝对值的非线性位置项 $x|x|$**（`final_practice` #51–#53）：
   $$\frac{d}{dx}\bigl(x|x|\bigr) = 2|x| \implies x|x| \approx \bar{x}|\bar{x}| + 2|\bar{x}|\,\Delta x$$
5. **🔥 巨坑 #1：三次速度阻尼 $(\dot{x})^3$**（`final_practice` #61）：平衡点处 $\dot{\bar{x}} = 0$，一阶导数 $\left.3\dot{x}^2\right|_{\dot{x}=0} = 0$ $\implies$ **一阶线性化后直接归零消失！**
6. **🔥 巨坑 #2：平方空气阻力 $\dot{x}|\dot{x}|$**（`final_practice` #62）：平衡点处 $\dot{\bar{x}} = 0$，一阶导数 $\left.2|\dot{x}|\right|_{\dot{x}=0} = 0$ $\implies$ **一阶线性化后直接归零消失！**

### 3.3 局部稳定性判定 (Local Stability)

![平衡点局部稳定性与看图线性化](assets/m5_02_pendulum_equilibria_stability.svg)

算出线性化方程的特征根 $\lambda_i$（或 Jacobian $A$ 的特征值）：
- **所有 $\operatorname{Re}(\lambda_i) < 0$** $\implies$ 原非线性系统在该平衡点**局部渐近稳定 (locally asymptotically stable)**（碗底+有阻尼，轻推后一定停回碗底）；
- **至少一个 $\operatorname{Re}(\lambda_i) > 0$** $\implies$ 原非线性系统在该平衡点**不稳定 (unstable)**（山顶，轻推立刻跑飞）；
- **无正实部根，但有 $\operatorname{Re}(\lambda_i) = 0$（纯虚根或零根）** $\implies$ 线性化系统临界稳定，**对原非线性系统仅凭线性化在数学上无法定论 (inconclusive)**（因为被扔掉的高阶小量可能悄悄把轨迹往里拉或往外推；但若是无阻尼物理势能严格极小值点如单摆朝下，能量守恒保证了它做有界振荡）。

---

## 4. `HW12` Q2–Q6 + `final_practice` #50, #60–#62 满分逐题精讲

### 4.1 `HW12 Q2`：倾斜旋转圆盘 + 滑动小球找平衡点
**题目**：给出两条非常吓人的 Euler-Lagrange 方程（含 $\dot{\phi}^2\sin 2\theta,\; \dot{\theta}\dot{\phi},\; \ddot{\theta},\; \ddot{\phi}$），求平衡点 $(\bar{\phi}, \bar{\theta})$。
- **解法（3 秒秒杀！）**：不要被方程长度吓倒！令所有导数 $\dot{\phi}=\ddot{\phi}=\dot{\theta}=\ddot{\theta}=0$，两条方程瞬间全灭，只剩唯一一项：
  $$-2mgR\sin\alpha\sin\theta = 0 \implies \sin\theta = 0 \implies \theta = k\pi\;\;(k\in\mathbb{Z})$$
  而 $\phi$ 在静态方程里完全没出现，所以平衡点是：
  $$\begin{bmatrix} \bar{\phi} \\ \bar{\theta} \end{bmatrix} = \begin{bmatrix} \bar{\phi} \\ k\pi \end{bmatrix} \qquad (\bar{\phi}\in\mathbb{R} \text{ 任意},\;\; k\in\mathbb{Z})$$

### 4.2 `HW12 Q3`：标量函数线性近似
**题目**：求 $f(x) = 10e^x - 9e^{x^2} - 1$ 在 $x=0$ 附近的线性近似，并估算 $f(10^{-4})$。
- $f(0) = 10 - 9 - 1 = 0$；
- 求导：$f'(x) = 10e^x - 18xe^{x^2} \implies f'(0) = 10 - 0 = 10$；
- 线性近似：$f(x) \approx 0 + 10x = 10x \implies f(10^{-4}) \approx 10\times 10^{-4} = 10^{-3}$。

### 4.3 `HW12 Q4`：看图线性化 ($\dddot{x} + f(x) = 0$)
- 从函数图像直接读出两条信息：① $f(x_0) = 0$ 的横轴交点 $x_0 = 5$（即平衡点 $\bar{x}=5$）；② 该点切线斜率 $f'(5) \approx -4$。
- 设 $\Delta x = x - 5$，展开 $f(\Delta x + 5) \approx f(5) + f'(5)\Delta x = 0 + (-4)\Delta x = -4\Delta x$。
- 代回原三阶 ODE 得线性化方程：$\dddot{\tilde{x}} - 4\tilde{x} = 0$（特征根有正实根 $\lambda = 4^{1/3} > 0 \implies$ 不稳定！）。

### 4.4 `HW12 Q5`：经典三连问（平衡点 + 线性化 + 稳定参数范围）
**题目**：$\ddot{x} + \alpha\dot{x} + x^3 - e^{1-x} = 0$。
- **(a) 求平衡点**：令 $\dot{x} = \ddot{x} = 0 \implies x^3 - e^{1-x} = 0$。观察/试代 $x = 1$：$1^3 - e^{0} = 0$ ✓（且 $x^3$ 严格递增、$-e^{1-x}$ 也严格递增，故 $x=1$ 唯一！）。平衡点为 $\begin{bmatrix}\bar{x}\\\dot{\bar{x}}\end{bmatrix} = \begin{bmatrix}1\\0\end{bmatrix}$。
- **(b) 线性化**：设 $\Delta x = x - 1 \implies x = 1 + \Delta x$，逐项一阶展开：
  - $(1 + \Delta x)^3 \approx 1 + 3\Delta x$
  - $e^{1 - (1+\Delta x)} = e^{-\Delta x} \approx 1 - \Delta x$
  代回原 ODE（常数 $1 - 1 = 0$ 精准抵消！）：
  $$\Delta\ddot{x} + \alpha\Delta\dot{x} + (1 + 3\Delta x) - (1 - \Delta x) = 0 \implies \ddot{\tilde{x}} + \alpha\dot{\tilde{x}} + 4\tilde{x} = 0$$
- **(c) 证明仅当 $\alpha > 0$ 时稳定**：
  特征方程 $\lambda^2 + \alpha\lambda + 4 = 0 \implies \lambda = \frac{-\alpha \pm \sqrt{\alpha^2 - 16}}{2}$。
  - 若 $\alpha > 0$：无论判别式正负（过阻尼/欠阻尼），两根实部都严格 $< 0$ $\implies$ **渐近稳定**；
  - 若 $\alpha = 0$：$\lambda = \pm 2j$（虚轴上，不渐近稳定）；若 $\alpha < 0$：实部 $> 0$（不稳定）。故仅当 $\alpha > 0$ 时渐近稳定！

### 4.5 `HW12 Q6`：含非零恒定输入的工作点族 $(\bar{x}, \bar{u})$
**题目**：$\dot{x} + (x + 1)^2 = u$。求全部工作点，并在 $(2, 9)$ 处线性化。
- **全部工作点**：令 $\dot{\bar{x}} = 0 \implies (\bar{x}+1)^2 = \bar{u}$，因此所有工作点为 $(\bar{x}, \bar{u}) = \bigl(\alpha,\; (\alpha+1)^2\bigr)$（$\alpha\in\mathbb{R}$ 任意）。
- **在 $(2, 9)$ 处线性化**：令 $\Delta x = x - 2,\; \Delta u = u - 9$，代入：
  $$\Delta\dot{x} + (\Delta x + 3)^2 = 9 + \Delta u$$
  展开 $(\Delta x + 3)^2 = 9 + 6\Delta x + (\Delta x)^2 \approx 9 + 6\Delta x$，两边常数 $9$ 抵消：
  $$\dot{\tilde{x}} + 6\tilde{x} = \tilde{u} \qquad (\text{还原关系：}x \approx 2 + \tilde{x},\;\; u = 9 + \tilde{u})$$

### 4.6 必补考点（`final_practice` #50, #60–#62）：拆分输入 + $x|x|$ / $\dot{x}^3$ / $\dot{x}|\dot{x}|$ 陷阱！
- **真题示范 1（`final_practice` #50 & #60）**：$2\ddot{x} + \dot{x} + x^3 = 1 + \sin(2t)$，求线性化与状态空间形式（$\boldsymbol{\eta} = [x-\bar{x},\; \dot{x}]^\top,\; \delta u = u - \bar{u}$）。
  1. 拆输入：$\bar{u} = 1,\; \delta u(t) = \sin(2t)$；
  2. 找平衡点：$0 + 0 + \bar{x}^3 = 1 \implies \bar{x} = 1$；
  3. 展开 $x^3 \approx 1 + 3\Delta x$，常数 $1$ 抵消 $\implies 2\Delta\ddot{x} + \Delta\dot{x} + 3\Delta x = \delta u$；
  4. 写状态空间（**别忘两边除以 2！**）：
     $$\dot{\boldsymbol{\eta}} = \begin{bmatrix} 0 & 1 \\ -\frac{3}{2} & -\frac{1}{2} \end{bmatrix}\boldsymbol{\eta} + \begin{bmatrix} 0 \\ \frac{1}{2} \end{bmatrix}\delta u, \qquad \delta u = \sin(2t)$$
- **真题示范 2（`final_practice` #61 & #62 巨坑预警！）**：
  考虑 $\ddot{x} + (\dot{x})^3 + x = 2 + \sin t$ 或 $\ddot{x} + \dot{x}|\dot{x}| + x = 1 + \cos(2t)$：
  - 平衡点处必有 **$\dot{\bar{x}} = 0$**！
  - 计算非线性阻尼项对 $\dot{x}$ 在 $\dot{x} = 0$ 处的导数：
    $$\left.\frac{d}{d\dot{x}}(\dot{x}^3)\right|_{\dot{x}=0} = \left.3\dot{x}^2\right|_0 = \mathbf{0}, \qquad \left.\frac{d}{d\dot{x}}(\dot{x}|\dot{x}|)\right|_{\dot{x}=0} = \left.2|\dot{x}|\right|_0 = \mathbf{0}$$
  - **惊人结论**：在平衡点附近做一阶线性化时，$(\dot{x})^3$ 和 $\dot{x}|\dot{x}|$ **全部归零消失**！方程直接变成无阻尼线性方程 $\Delta\ddot{x} + \Delta x = \delta u(t)$！（注：若是位置项 $x|x|$ 且 $\bar{x} \neq 0$，比如 `final_practice` #51 在 $\bar{x}=1$ 处，导数 $2|\bar{x}| = 2 \neq 0$，**不会消失**，展开成 $x|x| \approx 1 + 2\Delta x$！）

---

## 5. 📌 本模块 Cheat Sheet 速抄清单

1. **4 步线性化模板**：① 拆输入 $u = \bar{u} + \delta u(t)$；② 令所有导数 $= 0$ 用 $\bar{u}$ 解 $\bar{x}$；③ 代入 $\Delta x = x-\bar{x}$，每项按 $f(\bar{x}) + f'(\bar{x})\Delta x$ 展开并**核对常数项 100% 抵消**；④ 写线性化 ODE 与状态空间 $\dot{\boldsymbol{\eta}} = A\boldsymbol{\eta} + B\delta u$（别忘除以首项系数！）。
2. **Jacobian 矩阵法**：$\dot{\mathbf{z}} = \mathbf{f}(\mathbf{z}, \mathbf{u}) \implies A_{ij} = \left.\frac{\partial f_i}{\partial z_j}\right|_{\bar{\mathbf{z}},\bar{\mathbf{u}}},\;\; B_{ij} = \left.\frac{\partial f_i}{\partial u_j}\right|_{\bar{\mathbf{z}},\bar{\mathbf{u}}}$。
3. **Lab 7 二次拉格朗日法**：把 $L = T - V$ 展开保留到**二次项**（$\cos\theta \approx 1 - \frac{1}{2}\theta^2$），再代 Euler-Lagrange。
4. **必背特殊导数**：
   - $\frac{d}{dx}(x|x|) = 2|x|$；$\sin(\pi+\delta)\approx-\delta$；$\cos(\frac{\pi}{2}+\delta)\approx-\delta$；$e^{a\Delta x}\approx 1+a\Delta x$；
   - **巨坑**：$(\dot{x})^3$ 与 $\dot{x}|\dot{x}|$ 在 $\dot{\bar{x}}=0$ 处一阶导数为 **$0$（线性化后直接消失！）**。
5. **局部稳定性**：全 $\operatorname{Re}(\lambda)<0 \implies$ 渐近稳定；任一 $\operatorname{Re}(\lambda)>0 \implies$ 不稳定；仅 $\operatorname{Re}(\lambda)=0 \implies$ 线性化无法单独定论。

---

## 6. 英文题干高频关键词速查

- *"operating point $(\bar{x}, \bar{u})$"* / *"equilibrium point"* $\to$ 令所有导数为 $0$，解静态代数方程
- *"split the excitation into its constant and time-varying parts"* $\to$ $u(t) = \bar{u} + \delta u(t)$
- *"deviation variable $\Delta x = x - \bar{x}$"* $\to$ 偏移变量，导数不变，常数项必抵消
- *"linearize about the equilibrium / operating point"* $\to$ 一阶 Taylor 展开，扔掉高阶小量
- *"local approximation of the Lagrangian $L_{\text{loc}}$"* $\to$ `Lab 7` 法：保留到二阶二次项再求 Euler-Lagrange
- *"determine for which values of $\alpha$ the equilibrium is locally asymptotically stable"* $\to$ 线性化后查特征方程所有根实部 $< 0$

---

## 7. 本章概念与实战自测（共 6 题，精准对标 `HW12` & `final_practice`）

1. **特殊绝对值项（`final_practice` #51）**：对 $\ddot{x} + \dot{x} + 2x|x| = 2 + \cos t$，求恒定输入下的平衡点 $\bar{x}$ 和线性化 ODE。
<details>
<summary>点击查看解析</summary>

拆输入：$\bar{u} = 2,\;\delta u = \cos t$。令导数为 0：$2\bar{x}|\bar{x}| = 2 \implies \bar{x}|\bar{x}| = 1 \implies \bar{x} = 1$（唯一实根）。
导数：$\frac{d}{dx}(2x|x|) = 4|x|$，在 $\bar{x}=1$ 处斜率为 $4$，故 $2x|x| \approx 2 + 4\Delta x$。常数 2 抵消得：
$$\Delta\ddot{x} + \Delta\dot{x} + 4\Delta x = \cos t$$
</details>

2. **非线性阻尼消失坑（`final_practice` #62）**：对 $\ddot{x} + \dot{x}|\dot{x}| + x = 1 + \cos(2t)$，求线性化方程及状态空间矩阵 $A, B$（$\boldsymbol{\eta} = [x-\bar{x},\; \dot{x}]^\top$）。
<details>
<summary>点击查看解析</summary>

$\bar{u} = 1 \implies \bar{x} = 1,\; \dot{\bar{x}} = 0$。因为 $\left.\frac{d}{d\dot{x}}(\dot{x}|\dot{x}|)\right|_0 = 2|0| = 0$，非线性阻尼项在一阶线性化里**完全消失**！得 $\Delta\ddot{x} + \Delta x = \cos(2t)$，即：
$$A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}, \qquad B = \begin{bmatrix} 0 \\ 1 \end{bmatrix}, \qquad \delta u = \cos(2t)$$
</details>

3. **单摆多平衡点（`Lab 7` Ex. 3–4）**：单摆方程 $\ell\ddot{q} + g\cos q = 0$（$q$ 为与水平轴夹角），找出 $q\in[-\pi, \pi]$ 内的全部平衡点，并在 $q = +\frac{\pi}{2}$（正上方）处线性化判稳定性。
<details>
<summary>点击查看解析</summary>

令 $\ddot{q}=0 \implies \cos q = 0 \implies q_0 = \pm\frac{\pi}{2}$。
在 $q_0 = +\frac{\pi}{2}$ 处设 $q = \frac{\pi}{2} + \delta$：$\cos(\frac{\pi}{2}+\delta) = -\sin\delta \approx -\delta$，得 $\ell\ddot{\delta} - g\delta = 0 \implies \lambda = \pm\sqrt{g/\ell}$，存在正实根 $\implies$ **不稳定 (Unstable)**！
</details>

4. **Jacobian 矩阵实战**：已知非线性状态空间 $\dot{z}_1 = z_2,\;\; \dot{z}_2 = -\sin z_1 - 2z_2 + u$，在平衡点 $(\bar{z}_1, \bar{z}_2, \bar{u}) = (\pi, 0, 0)$ 处求线性化 Jacobian 矩阵 $A, B$。
<details>
<summary>点击查看解析</summary>

$$A = \left.\begin{bmatrix} \frac{\partial f_1}{\partial z_1} & \frac{\partial f_1}{\partial z_2} \\[4pt] \frac{\partial f_2}{\partial z_1} & \frac{\partial f_2}{\partial z_2} \end{bmatrix}\right|_{(\pi,0,0)} = \left.\begin{bmatrix} 0 & 1 \\ -\cos z_1 & -2 \end{bmatrix}\right|_{z_1=\pi} = \begin{bmatrix} 0 & 1 \\ +1 & -2 \end{bmatrix}, \qquad B = \begin{bmatrix} 0 \\ 1 \end{bmatrix}$$
*(特征方程 $\lambda^2+2\lambda-1=0$ 有一正根 $\lambda = -1+\sqrt{2}>0 \implies$ 不稳定！)*
</details>

5. **二次拉格朗日法为什么不能把 $\cos\theta$ 展开成 $1$？**
<details>
<summary>点击查看解析</summary>

在 $L_{\text{loc}}$ 里如果把 $\cos\theta$ 粗暴写成常数 $1$，势能 $V = -mgL\cos\theta$ 就变成纯常数，求偏导 $\frac{\partial L}{\partial \theta} = 0$，重力恢复力矩就丢光了！必须保留到**二阶二次项** $\cos\theta \approx 1 - \frac{1}{2}\theta^2$，求一次偏导后才会正好产生一阶线性项 $-mgL\theta$！
</details>

6. **常数项自检排雷**：某同学把 $\dot{x} + x^2 = 4 + \sin t$ 在 $\bar{x} = 2$ 处线性化，写成了 $\dot{\tilde{x}} + 4\tilde{x} + 4 = \sin t$。一眼看出哪里错了吗？
<details>
<summary>点击查看解析</summary>

左边多了个孤零零的常数 $+4$！他忘了右边拆出来的恒定输入 $\bar{u} = 4$ 已经和左边展开出来的常数 $\bar{x}^2 = 2^2 = 4$ **相互抵消**了！正确线性化方程是 $\dot{\tilde{x}} + 4\tilde{x} = \sin t$。
</details>
