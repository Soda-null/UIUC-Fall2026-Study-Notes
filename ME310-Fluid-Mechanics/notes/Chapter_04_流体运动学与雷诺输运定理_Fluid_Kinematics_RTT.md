# ME 310 · Chapter 4 复习讲义：流体运动学与雷诺输运定理 (Fluid Kinematics & RTT)

> **对应资料**：`ME 310/01 课件/chapter_04.pdf`（共 12 页，对应 HW06–07；本章是连接“质点力学”与“Chapter 5 控制体三大守恒方程”的**最核心数学桥梁**）。
>
> **阅读方式**：每一节都先用大白话讲清**「这一节到底在解决什么物理/工程问题」**，再自然引出公式、老师亲画的经典对比与必考结论，绝不硬背。

---

## 1. 看懂流场的三种线条：流线、脉线、迹线 (Streamlines, Streaklines, Pathlines)（p.2–3）

### 这一节在解决什么问题？
> **“流体看不见摸不着，理论推导时我们画切线，做实验时我们往水里持续滴墨水，或者给一个荧光小颗粒拍长曝光照片——这三种方法画出来的线，到底是不是同一条线？”**

### 3 个定义 + 1 秒记住的直觉类比

1. **流线 (Streamline)** —— **理论分析最常用 (analytical work)**
   - 定义：在某一瞬间，处处与速度场 $\mathbf{u}(\mathbf{x}, t)$ **相切**的曲线（$\frac{dx}{ds} = u,\ \frac{dy}{ds} = v,\ \frac{dz}{ds} = w$）。
   - 类比：按下快门拍一张瞬间快照，把此时此刻空间里每个风向标的箭头连成光滑曲线。
2. **脉线 (Streakline)** —— **实验常用 (experimental)**
   - 定义：把**所有曾经经过同一个固定点**的流体质点，在当前瞬间连成的线。
   - 类比：在水流里的某一个固定针头持续滴红墨水（或在风洞里固定点持续放烟），某瞬间肉眼看到的那条彩色墨水丝/烟柱。
3. **迹线 (Pathline)** —— **实验常用 (experimental)**
   - 定义：**单个流体质点**在一段时间内走过的真实运动轨迹。
   - 类比：给一颗荧光小颗粒拍一张长曝光照片，它在空中划出的轨迹。

![摆动洒水器三线对比与拉格朗日欧拉视角](assets/ch4_01_lines_and_views.svg)

> [!IMPORTANT]
> **必考铁律（课件 p.2 方框原话！）**：
> - **一般情况下（非稳态流 Unsteady flow）**：$\text{Streamlines} \neq \text{Streaklines} \neq \text{Pathlines}$！
> - **只要是稳态流 (Steady flow, $\frac{\partial \mathbf{u}}{\partial t} = 0$)**：$\mathbf{\text{Streamlines} = \text{Streaklines} = \text{Pathlines}}$（三线完全重合）！

### 课件经典直观例子：摆动洒水器 (Oscillating Sprinkler, p.3)
草坪上左右摇摆喷水的洒水器，因为喷口方向一直在变，属于典型的**非稳态流动**：
- **迹线 (Pathline)**：每一滴水一旦离开喷口，在水平面上就沿着离开那一瞬间的方向**笔直飞出去** $\implies$ **是一条直线射线**！（不同时刻 $t_1, t_2$ 离开的水滴，射线角度不同。）
- **脉线 (Streakline)**：某瞬间你站在旁边看到的空中那条扭来扭去的水柱（它把所有曾经从喷口出来的水滴连在了一起）$\implies$ **是一条 S 形波浪曲线**！
- **流线 (Streamline)**：某瞬间把空间各处速度方向连起来的切线 $\implies$ **是另一条随时间摆动的曲线**。

---

## 2. 两种观测视角与物质导数 (Lagrangian vs Eulerian & Material Derivative)（p.4–6）

### 这一节在解决什么问题？
> **“牛顿第二定律 $F = ma$ 必须写在‘同一个流体质点’身上（盯着它算加速度）；可在流体力学里，我们几乎总是给出整个空间的固定速度场 $\mathbf{u}(x,y,z,t)$。怎么用‘固定坐标速度场’算出‘奔跑中的质点’的真实加速度？”**

### 两种视角：漂流瓶 vs 气象站（p.4）
- **拉格朗日视角 (Lagrangian view)**：**坐在质点上跟着它一起跑** (follow the particle / sit on the particle)，记录它的速度 $\mathbf{u}_A(x(t), y(t), z(t), t)$ —— 就像往河里扔一个带 GPS 定位的漂流瓶。
- **欧拉视角 (Eulerian view)**：**死死盯住空间里的同一个固定点** (keep looking at the same location)，不管换了哪颗质点从这儿流过，只记录该处的流速场 $\mathbf{u}(x,y,z,t)$ —— 就像固定在桥墩上的气象站。

### 链式法则一键打通：物质导数 / 拉格朗日导数 (Material / Lagrangian Derivative, p.5–6)
追踪质点 $A$ 的真实加速度 $\mathbf{a}_A = \frac{d\mathbf{u}_A}{dt}$。注意 $\mathbf{u}_A(x(t), y(t), z(t), t)$ 里的坐标本身也是时间的函数（**BIG DIFFERENCE!**）。直接上多元微积分**链式法则 (chain rule)**：
$$\frac{d\mathbf{u}_A}{dt} = \frac{\partial \mathbf{u}_A}{\partial t}\frac{dt}{dt} + \frac{\partial \mathbf{u}_A}{\partial x}\underbrace{\frac{dx}{dt}}_{u} + \frac{\partial \mathbf{u}_A}{\partial y}\underbrace{\frac{dy}{dt}}_{v} + \frac{\partial \mathbf{u}_A}{\partial z}\underbrace{\frac{dz}{dt}}_{w} = \frac{\partial \mathbf{u}_A}{\partial t} + (\mathbf{u}\cdot\nabla)\mathbf{u}_A$$
这对任意质点、乃至**质点携带的任何物理量**（速度 $\mathbf{u}$、温度 $T$、化学浓度 $C$ 等）都完全成立！为了强调这是“跟着质点求全导数”，流体力学专门用大写 $D$ 记作**物质导数 (Material Derivative)**：
$$\boxed{\frac{D(\cdot)}{Dt} = \underbrace{\frac{\partial (\cdot)}{\partial t}}_{\text{局部项 Local term (时间变化)}} + \underbrace{(\mathbf{u}\cdot\nabla)(\cdot)}_{\text{对流项 Convective term (空间变化)}}}$$
*(注：老师在 p.4 特别强调，大写 $D/Dt$ 在数学上跟全导数 $d/dt$ 完全是一回事，只是为了提醒你它的拉格朗日含义！)*

![物质导数解剖：局部时间加速度与对流空间加速度对比](assets/ch4_02_material_derivative.svg)

### 两个绝杀反直觉场景（课件 p.6 老师亲画对比，高频必考！）

想象你开着车在高速上跑，你的车速为什么会变？只有两个原因：要么整条路的限速牌同时在变（**时间变**），要么你从慢速区开进了快速区（**空间变**）！流体一模一样：

1. **场景 A：脉动直管（$\mathbf{u} = \sin(t)$，仅随时间变，空间处处均匀）**
   - $\frac{\partial \mathbf{u}}{\partial t} \neq 0$（**有局部加速度**），但空间梯度 $\nabla \mathbf{u} = 0 \implies (\mathbf{u}\cdot\nabla)\mathbf{u} = 0$（**无对流加速度**）。
2. **场景 B：稳态渐缩喷管 (Steady Converging Nozzle) —— 最经典反直觉考点！**
   - 流动是**稳态的** $\implies \frac{\partial \mathbf{u}}{\partial t} = 0$（你盯住喷管里任意一个固定点，它的流速一万年都不变！）。
   - **但是流体质点有没有加速度？有！** 因为质点从宽口 (1) 走到窄口 (2) 时，速度从慢的 $u_1$ 变成了快的 $u_2$ —— 这完全来自**对流加速度 (convective acceleration)** $(\mathbf{u}\cdot\nabla)\mathbf{u} \neq 0$！

---

## 3. 系统 vs 控制体 & 雷诺输运定理 (System vs Control Volume & RTT)（p.7–12）

### 这一节在解决什么问题？
> **“质量守恒、牛顿第二定律、能量守恒这些物理基本定律，全都是针对‘固定的一团物质（System）’写的。可面对一台喷气发动机或者一个正在喷气的灭火器，你根本没法去追那团喷到天边的气体！怎么把‘系统定律’自动翻译成我们最爱的‘固定窗口（控制体）’方程？”**

### 1. 系统 (System) vs 控制体 (Control Volume)（p.7, p.9）
- **系统 (System)** = **固定的一团物质 (a collection of matter)** $\longleftrightarrow$ **Lagrangian 视角**。
  - *例子*：喷气发动机 $t_1$ 时刻里面的那团空气，到了 $t_2$ 时刻已经高速喷出到尾部很远的地方；灭火器 $t_1$ 时刻罐里的全部气体，到了 $t_2$ 时刻一部分留在罐里、另一部分喷散在空气中。
- **控制体 (Control Volume, CV)** = **空间里划出的一个假想区域 (just a volume in space)** $\longleftrightarrow$ **Eulerian 视角**。它可以取任意形状，甚至可以移动或变形（比如给发动机外壳或灭火器罐子画一个虚线框）。
- **灭火器灵魂对比（p.9）**：
  - 定义任意广延量 $B = \int \rho b\,d\mathcal{V}$，System 和 CV 的唯一区别在于**积分区域 (integration domain)** 不同！
  - 取质量（$B = m,\ b = 1$）：
    - **对系统**：无论喷到哪儿，这团物质总质量守恒 $\implies \frac{dB_{\text{sys}}}{dt} = 0$；
    - **对控制体（罐子）**：气体不断往外喷，罐里质量越来越少 $\implies \frac{dB_{\text{CV}}}{dt} < 0$！

### 2. 广延量 $B$ 与强度量 $b$ 的万能映射表（p.8）
RTT 适用于**任何可以写成“单位质量 $\times$ 质量” ($B = b \cdot m$) 的物理量**：

| 物理守恒对象 | 广延量 $B$ (Extensive property) | 强度量 $b = B/m$ (Intensive property，单位质量) | Chapter 5 对应的方程 |
| :--- | :--- | :--- | :--- |
| **质量 (Mass)** | $B = m$ | $b = 1$ | 连续性方程 ($\frac{Dm_{\text{sys}}}{Dt} = 0$) |
| **线动量 (Linear Momentum)** | $B = m\mathbf{u}$ | $b = \mathbf{u}$ | 动量方程 ($\frac{D\mathbf{P}_{\text{sys}}}{Dt} = \sum\mathbf{F}$) |
| **动能 (Kinetic Energy)** | $B = \frac{1}{2}m u^2$ | $b = \frac{u^2}{2}$ | 能量方程（总能量 $e = \hat{u} + \frac{u^2}{2} + gz$） |

### 3. 雷诺输运定理 (Reynolds Transport Theorem, RTT) 推导与终极公式（p.10–12）

![雷诺输运定理 RTT 推导与外法向矢量符号规则](assets/ch4_03_rtt_cv_sys.svg)

- **一维滑移推导（3 步秒懂，p.10–11）**：
  1. 在 $t$ 时刻，故意让控制体和系统**完全重合**：$B_{\text{sys}}(t) = B_{\text{CV}}(t)$。
  2. 经过极短时间 $\delta t$，控制体待在原地不动，但系统往右滑了一点：左边露出新进来的区域 $\text{I}$（流入），右边滑出去一块区域 $\text{II}$（流出）。于是：
     $$B_{\text{sys}}(t+\delta t) = B_{\text{CV}}(t+\delta t) - B_{\text{I}}(t+\delta t) + B_{\text{II}}(t+\delta t)$$
  3. 两式相减、除以 $\delta t$ 并取 $\delta t \to 0$ 极限：
     $$\frac{DB_{\text{sys}}}{Dt} = \frac{\partial B_{\text{CV}}}{\partial t} + \underbrace{(\dot{B}_{\text{out}} - \dot{B}_{\text{in}})}_{\dot{B}_{\text{net}} \text{ 净流出通量}}$$
     *(其中一维通量 $\dot{B}_{\text{in}} = \rho_1 b_1 A_1 U_1$，$\dot{B}_{\text{out}} = \rho_2 b_2 A_2 U_2$；总体流出越多，$\dot{B}_{\text{net}}$ 为正！)*

- **推广到任意三维控制体（p.11–12）**：
  在控制体表面 $\partial\text{CV}$ 的每个微小面积元 $dA$ 上定义**指向控制体外部的单位法向量 $\mathbf{n}$ (outward normal)**：
  - **流出**时，$\mathbf{u}$ 与 $\mathbf{n}$ 夹角 $< 90^\circ \implies \mathbf{u}\cdot\mathbf{n} > 0$（正通量）；
  - **流入**时，$\mathbf{u}$ 与 $\mathbf{n}$ 夹角 $> 90^\circ \implies \mathbf{u}\cdot\mathbf{n} < 0$（负通量）。
  - 于是把所有表面微元通量 $\rho b\,(\mathbf{u}\cdot\mathbf{n})\,dA$ 积分起来，就得到全课最重要的通用公式之一 **RTT**：
    $$\boxed{\frac{DB_{\text{sys}}}{Dt} = \frac{\partial}{\partial t}\int_{\text{CV}} \rho b\,d\mathcal{V} + \int_{\partial\text{CV}} \rho b\,(\mathbf{u}\cdot\mathbf{n})\,dA}$$

> [!IMPORTANT]
> **老师在 p.11 写下的终极顿悟（打通整章任督二脉！）**：
> **RTT 本质上就是“一群质点集合版”的物质导数！**
> - $\frac{DB_{\text{sys}}}{Dt} \iff \frac{D(\cdot)}{Dt}$（拉格朗日视角：物质总变化率）；
> - $\frac{\partial B_{\text{CV}}}{\partial t} \iff \frac{\partial (\cdot)}{\partial t}$（局部项：固定控制体内部随时间的变化率，**稳态流直接为 $0$**）；
> - $\int_{\partial\text{CV}} \rho b\,(\mathbf{u}\cdot\mathbf{n})\,dA \iff (\mathbf{u}\cdot\nabla)(\cdot)$（对流项：穿过控制体边界的净流出通量，**流出为正、流入为负**！）。

---

## 4. 英文题干高频关键词速查

- *"streamline / streakline / pathline"* $\to$ 瞬时切线 / 过同一点质点连线 / 单质点轨迹；**steady flow 时三线重合**
- *"Lagrangian vs Eulerian description"* $\to$ 追踪质点 (System) vs 盯住空间固定点 (Control Volume)
- *"material derivative / total acceleration ($\frac{D\mathbf{u}}{Dt}$)"* $\to$ 局部加速度 $\frac{\partial \mathbf{u}}{\partial t}$ + 对流加速度 $(\mathbf{u}\cdot\nabla)\mathbf{u}$
- *"steady converging nozzle / convective acceleration"* $\to$ 稳态下 $\frac{\partial \mathbf{u}}{\partial t}=0$，但质点仍有非零对流加速度！
- *"extensive property ($B$) / intensive property ($b$)"* $\to$ $B = b\cdot m$；质量 $b=1$，动量 $b=\mathbf{u}$，动能 $b=u^2/2$
- *"Reynolds Transport Theorem (RTT) / outward normal ($\mathbf{n}$)"* $\to$ $\mathbf{n}$ 必须指向**控制体外部**，确保流出为正 ($\mathbf{u}\cdot\mathbf{n}>0$)、流入为负 ($\mathbf{u}\cdot\mathbf{n}<0$)

---

## 5. 本章概念自测（模拟期末非计算题，共 7 题）

1. **概念判断**：在非稳态流场中（比如左右摆动的草坪洒水器），streamline、streakline 和 pathline 分别代表什么？在什么条件下这三条线才会完全重合？
<details>
<summary>点击查看解析</summary>

- **Streamline（流线）**：某瞬间处处与速度场相切的曲线；
- **Streakline（脉线）**：某瞬间把所有曾经经过同一喷口的水滴连成的曲线（肉眼看到的波浪水柱）；
- **Pathline（迹线）**：单个水滴离开喷口后的真实运动轨迹（笔直射线）。
- 只有当流动为**稳态流 (steady flow, $\frac{\partial \mathbf{u}}{\partial t} = 0$)** 时，三条线才完全重合。
</details>

2. **高频反直觉题**：“既然流动是稳态的 ($\frac{\partial \mathbf{u}}{\partial t} = 0$)，那么流场里所有流体质点的加速度一定都等于 $0$。” 这句话对吗？请举一个反例。
<details>
<summary>点击查看解析</summary>

**错！大错特错！**
- 稳态只保证**局部加速度** $\frac{\partial \mathbf{u}}{\partial t} = 0$，但质点的总加速度 $\mathbf{a} = \frac{\partial \mathbf{u}}{\partial t} + (\mathbf{u}\cdot\nabla)\mathbf{u}$ 还包含**对流加速度**！
- **反例**：水流以恒定流量流过一个**渐缩喷管 (converging nozzle)**。管内每个固定点的流速永不随时间变化（稳态），但水滴从宽口流到窄口时流速越来越快，具有显著的对流加速度 $(\mathbf{u}\cdot\nabla)\mathbf{u} \neq 0$。
</details>

3. **反向场景**：能不能举一个**有局部加速度、但对流加速度为 $0$** 的流动例子？
<details>
<summary>点击查看解析</summary>

可以！比如课件 p.6 的**等截面直管脉冲流** $\mathbf{u}(t) = \sin(t)$：流速只随时间变化，但同一时刻管道内空间处处流速完全相同（$\nabla \mathbf{u} = 0$），因此 $\frac{\partial \mathbf{u}}{\partial t} \neq 0$ 而 $(\mathbf{u}\cdot\nabla)\mathbf{u} = 0$。
</details>

4. **概念辨析**：物质导数 $\frac{D(\cdot)}{Dt}$ 只能用来求速度的加速度吗？它和普通全导数 $\frac{d(\cdot)}{dt}$ 有什么区别？
<details>
<summary>点击查看解析</summary>

- **不是！** 它适用于流体质点携带的**任何物理量**（如温度 $T$、化学物质浓度 $C$、压强 $p$ 等），表示跟着质点运动时该物理量的总变化率。
- 在数学本质上，$\frac{D}{Dt}$ 与跟着质点求全导数 $\frac{d}{dt}$ **完全相同**，改用大写 $D$ 只是为了醒目地提醒它代表拉格朗日视角的随体导数。
</details>

5. **概念对比**：拿一个正在喷气的灭火器来说，如果我们把控制体 (CV) 选为灭火器罐子内部，而系统 (System) 选为初始时刻罐内的全部气体。对于质量 ($B=m, b=1$)，$\frac{dB_{\text{sys}}}{dt}$ 和 $\frac{dB_{\text{CV}}}{dt}$ 分别是正、负还是零？为什么不同？
<details>
<summary>点击查看解析</summary>

- $\frac{dB_{\text{sys}}}{dt} = 0$（系统的总质量永远守恒，不管气体喷到哪里）；
- $\frac{dB_{\text{CV}}}{dt} < 0$（因为气体不断从喷口流出，固定罐子里的质量在不断减少）。
- 两者不同是因为**积分域不同**（$\int_{\text{sys}}$ 跟着物质跑，而 $\int_{\text{CV}}$ 守着固定空间）。
</details>

6. **符号陷阱**：在雷诺输运定理的边界通量积分 $\int_{\partial\text{CV}} \rho b\,(\mathbf{u}\cdot\mathbf{n})\,dA$ 中，单位法向量 $\mathbf{n}$ 的方向必须怎么规定？如果流体从某截面**流入**控制体，$\mathbf{u}\cdot\mathbf{n}$ 是正还是负？
<details>
<summary>点击查看解析</summary>

- $\mathbf{n}$ 必须规定为**指向控制体外部 (outward normal)**，以保证净通量 $\dot{B}_{\text{net}} = \dot{B}_{\text{out}} - \dot{B}_{\text{in}}$ 在总体流出时为正。
- 当流体**流入**控制体时，速度 $\mathbf{u}$ 指向内部，与外法向 $\mathbf{n}$ 相反（夹角 $>90^\circ$），因此 **$\mathbf{u}\cdot\mathbf{n} < 0$（负值）**。
</details>

7. **宏观打通**：为什么老师说雷诺输运定理 (RTT) 是物质导数 (Material Derivative) 的“宏观兄弟版”？请一一对应它们的三个项。
<details>
<summary>点击查看解析</summary>

物质导数是针对**单个流体质点**，而 RTT 是针对**一群质点集合（系统）**，三项一一对应：
1. **拉格朗日总变化率**：$\frac{DB_{\text{sys}}}{Dt} \iff \frac{D(\cdot)}{Dt}$；
2. **局部时间变化率**：$\frac{\partial B_{\text{CV}}}{\partial t} \iff \frac{\partial (\cdot)}{\partial t}$（稳态时均为 $0$）；
3. **空间对流输运项**：$\int_{\partial\text{CV}} \rho b\,(\mathbf{u}\cdot\mathbf{n})\,dA \iff (\mathbf{u}\cdot\nabla)(\cdot)$（穿过控制面的净对流流出）。
</details>
