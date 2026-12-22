# ME 310 · Chapter 6 复习讲义：流体微分分析、势流与 Navier-Stokes 方程 (Differential Analysis)

> **对应资料**：`ME 310/01 课件/chapter_06.pdf`（共 29 页）+ 补充讲义 `correction_NS.pdf`（1 页）+ `poiseuille.pdf`（2 页）；对应作业 **HW09、HW10**。
>
> **阅读方式**：Chapter 6 是整门课数学符号最密集的一章，但别被偏导数吓住！每一节都先用大白话讲清**「这一节到底在解决什么物理问题」**，再自然引出公式和必考结论。

---

## 1. 为什么要从“控制体”缩小到“一个点”？+ 三个核心矢量工具

### 这一节在解决什么问题？
> **“Chapter 4 和 5 的控制体 (Control Volume) 就像只看一家超市的‘大门口进出多少人’，能算出总推力、总流量，却完全不知道超市里面每一排货架的流速和压强分布！想知道流场里**每一点**的速度 $u(x,y,z,t)$ 和压强 $p(x,y,z,t)$，怎么办？”**

### 核心思路：把控制体缩成一个无穷小微团 (Infinitesimal Fluid Element)
把“黑箱子”无限缩小到一个点，就能把积分方程变成**偏微分方程 (PDE)**。动手前，老师在课件 p.2–3 专门帮大家复习了 4 个必须秒懂物理直觉的数学工具：

1. **物质导数 / 拉格朗日导数 (Material / Lagrangian Derivative, $\frac{D(\cdot)}{Dt}$)**：
   $$\frac{D(\cdot)}{Dt} = \underbrace{\frac{\partial(\cdot)}{\partial t}}_{\text{当地变化 (时间项)}} + \underbrace{(\mathbf{u}\cdot\nabla)(\cdot)}_{\text{对流/迁移变化 (空间项, advection)}}$$
   - **直觉**：坐着小船顺流漂下去，你感受到的总加速度 = 河水自己随时间变快（时间项） + 你漂到了前面更窄更急的河段（空间项）。
2. **散度 (Divergence, $\nabla\cdot\mathbf{u}$)** = **体积膨胀率 (Volumetric Dilatation Rate)**：
   $$\nabla\cdot\mathbf{u} = \frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} + \frac{\partial w}{\partial z}$$
   - $\nabla\cdot\mathbf{u} > 0$：微团向外**膨胀 (dilatation)**；
   - $\nabla\cdot\mathbf{u} < 0$：微团向内**压缩 (compression)**；
   - **$\nabla\cdot\mathbf{u} = 0$**：不胀也不缩 $\implies$ **不可压缩流动 (incompressible flow)**！
3. **旋度 (Curl, $\nabla\times\mathbf{u}$) 与 涡量 (Vorticity, $\boldsymbol{\omega}$)**：
   $$\boldsymbol{\omega} = \nabla\times\mathbf{u} = 2\dot{\boldsymbol{\theta}}$$
   - **物理含义**：衡量流体微团自己**转圈（自转）**有多快！$\dot{\boldsymbol{\theta}}$ 是微团的 3D 角速度，涡量正好是角速度的 **2 倍**。
   - 若处处 $\nabla\times\mathbf{u} = 0$，称为**无旋流 (irrotational flow)**。
   - **超级易错直觉（必考！）**：**“流体绕着圆心公转” $\neq$ “有旋流”！**
     - 像**旋转木马**（刚体旋转，$v_\theta = \Omega r$，外快内慢）：微团公转时自己也在转 $\implies$ **有旋 ($\boldsymbol{\omega} = 2\Omega \ne 0$)**。
     - 像**摩天轮座舱**（自由涡 free vortex，$v_\theta = k/r$，内快外慢）：虽然绕着中心转大圈，但内侧快、外侧慢产生的剪切刚好抵消了公转带来的转动，微团始终“头朝上”不自转 $\implies$ **无旋 ($\nabla\times\mathbf{u} = 0$，除中心奇点 $r=0$)**！
4. **高斯散度定理 (Gauss Theorem)**：$\int_{\mathcal{V}} (\nabla\cdot\mathbf{A})\,d\mathcal{V} = \int_S (\mathbf{A}\cdot\mathbf{n})\,dS$（体积内的净膨胀 = 穿过表面的净通量），用来把控制体面积分变成微分方程。

![流体微分运动学直觉：散度、旋度/涡量与流函数](assets/ch6_01_kinematics_vorticity.svg)

---

## 2. 微分连续方程 (Continuity) 与 流函数 (Stream Function, $\psi$)

### 这一节在解决什么问题？
> **“2D 不可压缩流动有两个未知速度分量 $u(x,y,t)$ 和 $v(x,y,t)$，而且它们必须死死满足 $\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = 0$ 这个苛刻约束。有没有办法把两个未知数打包成**一个**标量函数，而且让它天生自动满足质量守恒？”**

### Step 1：微分形式的质量守恒 (Continuity Equation)
对固定微小控制体用 RTT + 高斯定理（课件 p.4），立即得：
$$\frac{\partial \rho}{\partial t} + \nabla\cdot(\rho\mathbf{u}) = 0$$
若流体**不可压缩 ($\rho = \text{const}$)**，时间项为 $0$，直接化简为：
$$\boxed{\nabla\cdot\mathbf{u} = 0} \quad \xrightarrow{\text{2D}} \quad \frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = 0$$

### Step 2：天才打包术——流函数 (Stream Function, $\psi$)
定义单一标量函数 $\psi(x,y,t)$：
$$\text{直角坐标：}\quad \boxed{u = \frac{\partial\psi}{\partial y}, \quad v = -\frac{\partial\psi}{\partial x}} \qquad \text{极坐标：}\quad \boxed{v_r = \frac{1}{r}\frac{\partial\psi}{\partial\theta}, \quad v_\theta = -\frac{\partial\psi}{\partial r}}$$
代入连续方程验算：$\frac{\partial}{\partial x}\left(\frac{\partial\psi}{\partial y}\right) + \frac{\partial}{\partial y}\left(-\frac{\partial\psi}{\partial x}\right) \equiv 0$ —— **永远自动满足不可压质量守恒！**

> [!IMPORTANT]
> **老师在课件 p.5 亲手划掉并吐槽教材的必考坑点！**
> 教材说流函数需要“Steady + Incompressible + 2D”，老师直接把 **~~STEADY~~ 划掉**并写上：**"NO! NOT NECESSARY, THE BOOK IS WRONG!"**
> - **正确适用前提**：只要是 **2D + 不可压缩 (incompressible)**，**哪怕非稳态 (unsteady) 也能用流函数 $\psi$**！
> - 什么时候需要 Steady？只有说 **“$\psi = \text{const}$ 就是稳定不变的流线 (streamline)”** 时，才用到稳态（见 p.6）。

### 流函数 $\psi$ 的 3 个超级实用物理性质（p.6–7，考场看图秒杀！）
1. **$\psi = \text{const}$ 就是流线**：因为沿流线方向的方向导数 $(\mathbf{u}\cdot\nabla)\psi = u\frac{\partial\psi}{\partial x} + v\frac{\partial\psi}{\partial y} = 0$。
2. **两条流线之间的体积流量（单位深度）等于 $\psi$ 之差**：
   $$\boxed{Q = \psi_2 - \psi_1}$$
   - 不仅能算流量，**连流动方向都能看出来**（p.7：若上方 $\psi_2 > \psi_1$ 则向右流，反之向左流）！
3. **等间距 $\psi$ 等值线（如 $0.1, 0.2, 0.3, \dots$）越密的地方，流速越快！**
   - 直觉：相邻两条线之间流过的**流量 $\Delta\psi$ 是一样的**；同样的流量挤过更窄的缝，流速必然更快！（课件 p.7 底部专门画了提问图 *"where is the fastest flow??"*）

---

## 3. 微分动量方程、无粘 Euler 方程与“全场 Bernoulli”

### 这一节在解决什么问题？
> **“流体微团的牛顿第二定律 $F = ma$ 长什么样？如果先扔掉粘性（无粘流），能不能从微分方程里把 Chapter 3 的 Bernoulli 方程重新推出来，并且发现它一个隐藏的超级升级版？”**

### 1. 最一般的微分动量方程（Cauchy 方程，p.9–10）
把微小正方体六个面上的法向应力 ($\sigma_{xx}, \sigma_{yy}, \sigma_{zz}$)、切应力 ($\tau_{xy}, \dots$) 打包成 **Cauchy 应力张量 (Cauchy stress tensor, $\underline{\underline{\sigma}}$)**，做泰勒展开得：
$$\rho\frac{D\mathbf{u}}{Dt} = \nabla\cdot\underline{\underline{\sigma}} + \rho\mathbf{g} \iff \frac{\partial\mathbf{u}}{\partial t} + (\mathbf{u}\cdot\nabla)\mathbf{u} = \frac{1}{\rho}\nabla\cdot\underline{\underline{\sigma}} + \mathbf{g}$$
- 记住老师在 p.10 写的大白话：**应力张量的散度 ($\nabla\cdot\underline{\underline{\sigma}}$) 就是作用在微团上的净表面力！**

### 2. 无粘流 ($\mu = 0$) $\implies$ Euler 方程（p.11）
如果流体完全没有粘性 ($\mu = 0$)，那么所有切应力 $\tau = 0$，只剩各向同性的压强压在六个面上 ($\sigma_{xx} = \sigma_{yy} = \sigma_{zz} = -p$)，于是 $\nabla\cdot\underline{\underline{\sigma}} = -\nabla p$，瞬间得到 **Euler 方程**：
$$\boxed{\frac{\partial\mathbf{u}}{\partial t} + (\mathbf{u}\cdot\nabla)\mathbf{u} = -\frac{\nabla p}{\rho} + \mathbf{g}}$$
- *注（p.11 细节对比）*：我们在流体静力学见过长得一样的方程，区别是静力学里假设“流体静止没有剪切应变”，而这里是直接假设“流体无粘 ($\mu = 0$)”。

### 3. 从 Euler 方程推出 Bernoulli 方程的“普通版” vs “全场升级版”（p.12，必考！）
在**稳态 ($\frac{\partial}{\partial t}=0$)、不可压缩 ($\rho = \text{const}$)** 下，用矢量恒等式把对流项拆开，Euler 方程变成一条极其漂亮的方程：
$$(\nabla\times\mathbf{u})\times\mathbf{u} = -\nabla\left(\frac{p}{\rho} + \frac{u^2}{2} + gz\right)$$
盯着左边看，有两种方式能让左边等于 $0$：
- **方式 A（点乘沿流线的单位矢量 $\mathbf{e}_\parallel$）**：因为 $(\nabla\times\mathbf{u})\times\mathbf{u}$ 永远垂直于 $\mathbf{u}$，点乘后为 $0$ $\implies$ **$p + \frac{1}{2}\rho u^2 + \gamma z = \text{const}$ 仅沿同一条流线成立**（不同流线的常数可能不同）。
- **方式 B（如果流动本身是无旋的，$\nabla\times\mathbf{u} = 0$）**：左边直接恒等于 $0$，连点乘都不需要！$\implies$
  $$\boxed{p + \frac{1}{2}\rho u^2 + \gamma z = \text{const EVERYWHERE!!（全场处处成立，跨流线也能用！）}}$$

---

## 4. 势流 (Potential Flow)：速度势 $\phi$、正交流网与“乐高叠加”

### 这一节在解决什么问题？
> **“既然无旋、无粘、不可压的流动这么好用（Bernoulli 全场通用！），能不能像流函数一样，把速度场打包成一个极其简单的线性方程，甚至像搭乐高一样，把几个简单流场直接相加拼出绕圆柱、绕机翼的复杂流场？”**

### 1. 速度势 (Velocity Potential, $\phi$) 与 Laplace 方程（p.13–14, 21）
- 因为流动**无旋 ($\nabla\times\mathbf{u} = 0$)**（*注意：这只对无粘流有意义，因为粘性剪切天然会搓出旋转*），数学上必然存在一个标量函数 $\phi$，使得：
  $$\boxed{\mathbf{u} = \nabla\phi} \implies u = \frac{\partial\phi}{\partial x},\; v = \frac{\partial\phi}{\partial y},\; w = \frac{\partial\phi}{\partial z} \quad \Big(\text{极坐标：} v_r = \frac{\partial\phi}{\partial r},\; v_\theta = \frac{1}{r}\frac{\partial\phi}{\partial\theta}\Big)$$
  > [!TIP]
  > **$\phi$ vs $\psi$ 的核心区别（考场高频对比）**：
  > - **流函数 $\psi$**：要求 **2D + 不可压缩**（可以有粘、有旋、非稳态）。
  > - **速度势 $\phi$**：要求 **无旋 ($\nabla\times\mathbf{u}=0$)**，**在 3D 也成立**（unlike $\psi$!）。
- 如果流动**同时满足无旋 + 不可压缩**（即 **势流 Potential Flow**），把 $\mathbf{u}=\nabla\phi$ 代入 $\nabla\cdot\mathbf{u}=0$，同时把 $\psi$ 代入 $\nabla\times\mathbf{u}=0$，惊人地发现**两者都满足同一个线性 Laplace 方程**：
  $$\boxed{\nabla^2\phi = 0}, \qquad \boxed{\nabla^2\psi = 0}$$
- **正交流网 (Orthogonal Flow Net)**：在势流中，**流线 ($\psi = \text{const}$) 与 等势线 ($\phi = \text{const}$) 处处成 $90^\circ$ 垂直相交**，织成一张正交网格！

![势流正交流网与四大经典线性叠加](assets/ch6_02_potential_flow_superposition.svg)

### 2. 三大基础 2D 势流“乐高积木”（p.22–24）
因为 Laplace 方程 $\nabla^2\phi = 0$ 是**线性 PDE**，只要 $\phi_1, \phi_2$ 是解，**$\phi_3 = \phi_1 + \phi_2$ 也是解**！我们只需记住 3 块基础积木：

| 基础势流 | 物理画面 | 速度场 | 速度势 $\phi$ | 流函数 $\psi$ | 关键注意点 |
|---|---|---|---|---|---|
| **均匀流 (Uniform Flow)** | 整齐平行的直风 | $u = U,\; v = 0$ | $\phi = Ux$ | $\psi = Uy$ | 流线水平，等势线竖直 |
| **点源 / 点汇 (Source / Sink)** | 针孔往外喷水 ($q>0$) 或往里吸水 ($q<0$) | $v_r = \frac{q}{2\pi r},\; v_\theta = 0$ | $\phi = \frac{q}{2\pi}\ln r$ | $\psi = \frac{q}{2\pi}\theta$ | **原点 $r=0$ 是奇点 (singularity)**，其余处处 $\nabla\cdot\mathbf{u}=0$ |
| **自由涡 (Free Vortex)** | 浴缸排水漩涡（内快外慢） | $v_r = 0,\; v_\theta = \frac{k}{r}$ | $\phi = k\theta$ | $\psi = -k\ln r$ | **处处无旋 ($\nabla\times\mathbf{u}=0$)**（除 $r=0$），流线是同心圆，等势线是射线 |

### 3. 四大经典“乐高叠加”组合（p.25–26，必考连线/画图！）
1. **源 + 汇（间距 $\to 0$ 的极限）** $=$ **偶极子 (Dipole)**（流线像一个“8”字）。
2. **均匀流 + 点源** $=$ **半体绕流 (Flow past a Half Body)**（前端有 1 个驻点，尾部敞开无限延伸）。
3. **均匀流 + 点源 + 点汇** $=$ **椭圆体绕流 (Flow past an Ellipse / Rankine Oval)**（前后对称封闭，各有 1 个驻点）。
4. **均匀流 + 偶极子** $=$ **圆柱绕流 (Flow past a Cylinder)**（前后完全对称，2 个驻点，理想无粘阻力 $= 0$ —— 这正是 Chapter 9 引出边界层的伏笔！）。

---

## 5. 粘性流动与 Navier-Stokes 方程：三大假设 + 三大经典解析解

### 这一节在解决什么问题？
> **“现实流体都有粘性！把粘性切应力加回动量方程就得到了流体力学终极 BOSS——Navier-Stokes (N-S) 方程。它什么时候成立？为什么通常解不出来？在哪些简单几何里我们能把它精确解出来？”**

### 1. Navier-Stokes 方程的推导与 3 大前提假设（p.15–16，必背！）
在一般动量方程里把应力拆成压强 + 粘性剪切：$\nabla\cdot\underline{\underline{\sigma}} = -\nabla p + \nabla\cdot\underline{\underline{\tau}}$。
只要流体满足 **3 个条件**：
1. **不可压缩 (Incompressible)**：$\nabla\cdot\mathbf{u} = 0$；
2. **牛顿流体 (Newtonian fluid)**：剪应力与速度梯度成正比 ($\tau \propto \mu\nabla\mathbf{u}$)；
3. **各向同性 (Isotropic fluid)**：切应力张量对称 ($\tau_{xy} = \tau_{yx}, \tau_{xz} = \tau_{zx}, \dots$)。

粘性力项就漂亮地化简为 $\nabla\cdot\underline{\underline{\tau}} = \mu\nabla^2\mathbf{u}$，得到不可压 **Navier-Stokes 方程组**：
$$\boxed{\rho\left(\frac{\partial\mathbf{u}}{\partial t} + (\mathbf{u}\cdot\nabla)\mathbf{u}\right) = -\nabla p + \mu\nabla^2\mathbf{u} + \rho\mathbf{g}}, \qquad \boxed{\nabla\cdot\mathbf{u} = 0}$$
（两边同除以 $\rho$，粘性项写成 $\nu\nabla^2\mathbf{u}$，其中运动粘度 $\nu = \mu/\rho$。）

> [!NOTE]
> **补充讲义 `correction_NS.pdf` 重点（矢量与量纲验算）**：
> - N-S 方程每一项都必须是**矢量 (vector)**，量纲都是加速度 $[\text{m/s}^2]$；
> - $(\mathbf{u}\cdot\nabla)$ 和 $\nabla^2$ 都是**标量算子**，作用在矢量 $\mathbf{u}$ 上结果仍是矢量；
> - 由 $\nu\nabla^2\mathbf{u} \sim [\text{m/s}^2]$ 可直接验算出运动粘度 $\nu$ 的单位是 **$[\text{m}^2/\text{s}]$**（扩散系数的单位！）。

### 2. 为什么 N-S 方程通常解不出来？什么时候能解？（p.26）
- **罪魁祸首**：**对流项 $(\mathbf{u}\cdot\nabla)\mathbf{u}$ 是非线性的 (non-linear)**，导致绝大多数流动没有解析解（甚至拿去申领百万美元千禧年大奖）。
- **破局时刻**：在**稳态、充分发展、单向平行层流**中（如 $\mathbf{u} = u(y)\mathbf{i}$），速度沿流动方向不变 ($\frac{\partial u}{\partial x}=0$) 且横向速度 $v=w=0$ $\implies$ **讨厌的非线性对流项 $(\mathbf{u}\cdot\nabla)\mathbf{u} \equiv 0$ 自动消失**！方程退化为极其简单的二阶常微分方程 $\frac{d^2 u}{dy^2} = \frac{1}{\mu}\frac{\partial p}{\partial x}$，连积分两次 + 代入**无滑移边界条件 (no-slip BC)** 就能拿到精确解析解！

![Navier-Stokes 三大经典解析解对比：平行平板、Couette、圆管 Poiseuille](assets/ch6_03_couette_poiseuille.svg)

### 3. 三大必考解析解速查表（p.26–29 + `poiseuille.pdf`）

1. **固定平行平板间层流 (Fixed Parallel Plates, $y \in [-h, +h]$)**
   - 边界条件：$u(y = \pm h) = 0$。
   - 抛物线速度剖面：$u(y) = \frac{1}{2\mu}\left(\frac{\partial p}{\partial x}\right)(y^2 - h^2)$。
   - 单位宽度流量与速度：$Q = \frac{2h^3\Delta p}{3\mu\ell} \propto h^3$，$V = \frac{h^2\Delta p}{3\mu\ell}$，**$u_{\max} = \frac{3}{2}V$**。

2. **Couette 流动（下板固定，上板以恒定速度 $U$ 拖动，p.28）**
   - 微分方程和通解跟上面**完全一样**，只是上板边界条件变成 $u = U$！
   - **3 种典型速度剖面（必考画图/判断！）**：
     - **$\Delta p = 0$（零压差，纯剪切）**：速度从 $0$ 到 $U$ 呈**完美直线**；
     - **$\Delta p^+ > 0$（顺压降，前高后低）**：上板往前拽 + 压差往前推 $\implies$ 剖面**向右鼓出**（中间流速甚至可以超过 $U$！）；
     - **$\Delta p^- < 0$（逆压，前低后高）**：上板往前拽，压差往后顶 $\implies$ 剖面**向左凹陷**，逆压足够强时**近下壁处会出现倒流 (backflow)**！

3. **圆管 Poiseuille 层流 (Circular Pipe Poiseuille Flow, p.28–29 + `poiseuille.pdf` 重点！)**
   - 在柱坐标下同样求解 N-S（注意 $\frac{\partial p}{\partial z} = -\frac{\Delta p}{\ell}$，$\ell$ 为管长），得**旋转抛物面剖面**：
     $$v_z(r) = \frac{1}{4\mu}\left(\frac{\partial p}{\partial z}\right)(r^2 - R^2) = \boxed{u_{\max}\left[1 - \left(\frac{r}{R}\right)^2\right]} \quad \text{（老师标了 IMPORTANT!!）}$$
   - **核心流量与速度公式**：
     $$\boxed{Q = \frac{\pi R^4 \Delta p}{8\mu\ell}}, \qquad V = \frac{R^2\Delta p}{8\mu\ell}, \qquad \boxed{u_{\max} = 2V}$$
   - **两大考试必杀考点（`poiseuille.pdf` 专门圈出）**：
     1. **恐怖的 $R^4$ 四次方律**：**管径翻倍 ($2R$)，在同样压降下流量暴增 $2^4 = 16$ 倍 ($2R \to 16Q$)**！（反过来，血管斑块把半径堵窄一半，维持同样血流需要 **16 倍**的血压！）
     2. **适用雷诺数上限**：`poiseuille.pdf` 贴纸特别强调——流动必须足够慢，满足 **$Re = \frac{UD}{\nu} < 2100$**（保证是层流；超过就会转捩为湍流，Poiseuille 解彻底失效）。

---

## 6. 英文题干高频关键词速查

- *"incompressible flow / divergence-free"* $\to$ $\nabla\cdot\mathbf{u} = 0$（流体微团不膨胀也不压缩）
- *"vorticity ($\boldsymbol{\omega} = \nabla\times\mathbf{u}$) / irrotational flow"* $\to$ $\boldsymbol{\omega} = 2\dot{\boldsymbol{\theta}}$；无旋即 $\nabla\times\mathbf{u} = 0$（自由涡 $v_\theta = k/r$ 是无旋的！）
- *"stream function ($\psi$) / volumetric flow rate between streamlines"* $\to$ 仅需 **2D + 不可压**（不需稳态！），$Q = \psi_2 - \psi_1$，等间距流线越密越快
- *"velocity potential ($\phi$) / potential flow / orthogonal flow net"* $\to$ $\mathbf{u} = \nabla\phi$（**3D 也成立**），$\nabla^2\phi = \nabla^2\psi = 0$，流线 $\perp$ 等势线，**Bernoulli 全场处处成立**
- *"superposition of elementary potential flows (dipole, half body, cylinder)"* $\to$ Laplace 是线性方程，可叠加：均匀流 + 偶极子 = 圆柱绕流
- *"Navier-Stokes assumptions"* $\to$ **Incompressible + Newtonian + Isotropic**
- *"non-linear advection / convection term vanishes"* $\to$ $(\mathbf{u}\cdot\nabla)\mathbf{u} = 0$，这是平行平板、Couette、Poiseuille 能拿到精确解析解的关键！
- *"Couette flow with favorable / adverse pressure gradient"* $\to$ $\Delta p = 0$ 直线，$\Delta p^+ > 0$ 前鼓，$\Delta p^- < 0$ 后凹甚至倒流
- *"Poiseuille flow / $R^4$ scaling / $Re < 2100$"* $\to$ $Q = \frac{\pi R^4\Delta p}{8\mu\ell}$，$u_{\max} = 2V$（平板是 $\frac{3}{2}V$），仅限层流 $Re < 2100$

---

## 7. 本章概念自测（模拟期末非计算题，共 8 题）

1. **概念排雷**：使用流函数 (stream function, $\psi$) 必须要求流动是稳态 (steady) 的吗？速度势 (velocity potential, $\phi$) 和流函数 $\psi$ 在维度限制上有什么区别？
<details>
<summary>点击查看解析</summary>

- **不需要稳态！** 老师在课件专门划掉了 Steady 并指出教材有误：流函数 $\psi$ 的真正前提只是 **2D + 不可压缩**（非稳态也能用）。
- **维度区别**：流函数 $\psi$ **仅限 2D**；而速度势 $\phi$ ($\mathbf{u}=\nabla\phi$) **在 3D 同样成立**（前提是无旋 $\nabla\times\mathbf{u}=0$）。
</details>

2. **看图直觉**：给你一张 2D 不可压流场的流函数等值线图（$\psi = 0.1, 0.2, 0.3, 0.4, 0.5$），哪里流速最快？为什么？
<details>
<summary>点击查看解析</summary>

**流线最密集的地方流速最快**。因为相邻两条等值线之间的流量 $Q = \Delta\psi$ 完全相等；同样的流量要挤过更窄的间距，流速必然最大。
</details>

3. **反直觉高频题**：自由涡 (free vortex, $v_\theta = k/r$) 中流体质点都在绕着中心画圆，为什么它却是**无旋流 (irrotational)**？
<details>
<summary>点击查看解析</summary>

“绕圆心公转”不等于“微团自转”！自由涡内侧流速快、外侧流速慢 ($v_\theta \propto 1/r$)，内外速度差产生的反向剪切刚好抵消了沿圆周公转的转向，流体微团就像**摩天轮座舱**一样始终保持自身朝向不变，因此除中心奇点 $r=0$ 外处处 $\nabla\times\mathbf{u} = 0$。
</details>

4. **条件升级**：从 Euler 方程推 Bernoulli 方程时，加上哪一个条件，就能把“仅沿同一条流线成立”升级成“**全场处处成立 (EVERYWHERE)**”？
<details>
<summary>点击查看解析</summary>

加上**无旋条件 (irrotational, $\nabla\times\mathbf{u} = 0$)**！此时 $(\nabla\times\mathbf{u})\times\mathbf{u} \equiv 0$，无需沿流线投影就能推出 $\nabla(p/\rho + u^2/2 + gz) = 0$，因此 Bernoulli 常数全场相同、可以跨流线直接用。
</details>

5. **势流叠加**：为什么势流可以把“均匀流 + 偶极子”直接相加就得到圆柱绕流，而 Navier-Stokes 方程却**不能**把两个解直接相加？
<details>
<summary>点击查看解析</summary>

因为势流满足的 Laplace 方程 $\nabla^2\phi = 0$ 是**线性偏微分方程 (linear PDE)**，线性方程的解满足叠加原理；而 Navier-Stokes 方程含有**非线性对流项 $(\mathbf{u}\cdot\nabla)\mathbf{u}$**，两个解相加后不再满足原方程。
</details>

6. **推导前提**：写出把一般 Cauchy 动量方程化简为课本标准 Navier-Stokes 方程所需要的 **3 个假设**。
<details>
<summary>点击查看解析</summary>

1. **不可压缩 (Incompressible)**：$\nabla\cdot\mathbf{u} = 0$；
2. **牛顿流体 (Newtonian)**：剪应力与速度梯度成线性正比；
3. **各向同性 (Isotropic)**：切应力张量对称 ($\tau_{xy} = \tau_{yx}$ 等)。
</details>

7. **剖面判断**：在 Couette 流动（上板以 $U$ 向右运动，下板静止）中，什么情况下板间会出现**向左的倒流 (backflow)**？
<details>
<summary>点击查看解析</summary>

当存在足够强的**逆压梯度 / 负压降 ($\Delta p^- < 0$，即右边压强高于左边)** 时。压力梯度向左顶着流体，在远离上板（靠近静止下板）的地方压倒了上板的向右拖拽，速度剖面就会向左凸出穿过零线产生倒流。
</details>

8. **对比与标度**：同样是充分发展的稳态层流，固定平行平板和圆管 Poiseuille 流中，$u_{\max}/V$ 分别是多少？如果把圆管半径扩大为原来的 2 倍（压降和管长不变），层流流量会变几倍？这公式在什么雷诺数下会失效？
<details>
<summary>点击查看解析</summary>

- 平行平板：$u_{\max} = \frac{3}{2}V$；圆管 Poiseuille：$u_{\max} = 2V$（圆管四周都有壁面拖慢，中心更尖）。
- 由 $Q = \frac{\pi R^4\Delta p}{8\mu\ell} \propto R^4$，半径变 $2$ 倍，流量暴增 **$2^4 = 16$ 倍**！
- 当 **$Re = \frac{UD}{\nu} \ge 2100$** 时流动不再保持层流，Poiseuille 精确解失效。
</details>
