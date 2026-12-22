# ME 310 · Chapter 8 复习讲义：内流与管流 (Internal Flows)

> **对应资料**：`ME 310/01 课件/chapter_08.pdf`（共 17 页，**本章无 HW**，概念与物理图像密度极高，期末非常容易考判断、画图与定性解释）。
>
> **复习定位**：本章承接 Chapter 6 的 Poiseuille 层流解析解，把管流推广到**入口段、湍流、Moody 图、沿程/局部损失与非圆管**。

---

## 1. 管流定义与流态划分 (Pipe Flow & Flow Regimes)

### 1.1 管流 (Pipe Flow) vs 明渠流 (Open Channel Flow)
- **管流 (Pipe flow)**：流体**完全充满 (completely filled)** 管道（截面可以是圆形、矩形或任意形状）。因为充满，管道内部可以维持压力，流动通常由**压差 (pressure differences)** 驱动。
- **明渠流 (Open channel flow)**：管道**未充满 (not completely filled)**，存在自由液面，液面压强恒为大气压，不能靠压差驱动（靠重力驱动）。

### 1.2 雷诺数 (Reynolds Number) 与三种流态
对圆管，雷诺数定义为：
$$Re = \frac{UD}{\nu} = \frac{\rho U D}{\mu}$$
其中 $U$（或 $V$）为截面平均速度，$D$ 为管径，$\nu = \mu/\rho$ 为运动粘度 (kinematic viscosity)。

| 流态 (Regime) | 圆管判定标准 | 墨水实验现象 (Ink Experiment) | 速度场维度 |
| :--- | :--- | :--- | :--- |
| **层流 (Laminar flow)** | $Re < 2100$ | 墨水线笔直光滑、不扩散 | **1D**：$\mathbf{u} = u\mathbf{i}$ |
| **过渡流 (Transitional flow)** | $2100 < Re < 4000$ | 墨水线开始抖动、间歇性失稳 | 3D（$v, w$ 很小）：$\mathbf{u} = u\mathbf{i} + v\mathbf{j} + w\mathbf{k}$ |
| **湍流 (Turbulent flow)** | $Re > 4000$ | 墨水剧烈翻滚混合，迅速充满管截面 | **强 3D 涡团**：$\mathbf{u} = u\mathbf{i} + v\mathbf{j} + w\mathbf{k}$ |

---

## 2. 入口段与充分发展流 (Entrance Region & Fully Developed Flow)

### 2.1 物理演化过程

![入口段与充分发展流及压强演变](assets/ch8_01_entrance_region.svg)

1. **入口处 ($z = 0$)**：流体以均匀速度剖面 (uniform velocity profile) 进入管口。
2. **入口段 (Entrance region, $z < \ell_e$)**：
   - 由于壁面**无滑移条件 (no-slip)** 和**粘性 (viscosity)**，管壁处形成**边界层 (boundary layer)** 并沿下游不断向管中心“长大”。
   - 边界层尚未汇合前，管道中心区域仍可视为**无粘核心 (inviscid core)**。
   - 因为边界层内流体减速、而总流量守恒，中心流体必须**加速**，再加上入口段壁面速度梯度更大，所以**入口段的压强下降比充分发展段更陡**（产生额外的 *initial pressure drop*）。
3. **充分发展区 (Fully developed flow, $z \ge \ell_e$)**：
   - 上下壁面的边界层在管中心线汇合后，速度剖面完全确立，**不再随轴向坐标 $z$ 变化**。
   - 核心特征：**速度剖面不变**、稳态、**轴向压强梯度为常数 ($\frac{\partial p}{\partial z} = \text{const}$)**（即 $p(z)$ 变成一条斜率恒定的下降直线）。

### 2.2 入口段长度 (Entrance Length, $\ell_e$)
- **层流 (Laminar)**：
  $$\frac{\ell_e}{D} = 0.06\,Re$$
  - 例：$Re = 1 \implies \ell_e = 0.06D$；$Re = 10^3 \implies \ell_e = 60D$。
- **湍流 (Turbulent)**：
  $$\frac{\ell_e}{D} = 4.4\,Re^{1/6}$$
  - 例：$Re = 10^4 \implies \ell_e \approx 20D$；$Re = 10^5 \implies \ell_e \approx 30D$。

> [!TIP]
> **高频概念考点**：为什么 $Re = 10^4$ 的湍流入口段（约 $20D$）反而比 $Re = 10^3$ 的层流入口段（$60D$）**更短**？
> 因为湍流中有强烈的涡团径向混合 (eddy mixing)，动量传递远快于层流的分子扩散，所以边界层更快长满整根管道、更快进入充分发展状态。

---

## 3. 充分发展层流与 Darcy 摩擦系数 (Fully Developed Laminar Flow)

### 3.1 从 Navier-Stokes 到 Poiseuille 定律
在稳态 ($\frac{\partial \mathbf{u}}{\partial t} = 0$)、充分发展层流 ($\mathbf{u} = u(r)\mathbf{i}$) 下，非线性对流项**精确为 0**：$(\mathbf{u}\cdot\nabla)\mathbf{u} = 0$。柱坐标轴向 N-S 方程化简为：
$$\nu \frac{1}{r}\frac{\partial}{\partial r}\left(r\frac{\partial u}{\partial r}\right) = \frac{1}{\rho}\frac{\partial p}{\partial x}$$
积分并代入边界条件（$r = R$ 处无滑移 $u=0$，$r = 0$ 处速度有限/对称），记 $-\frac{\partial p}{\partial x} = \frac{\Delta p}{\ell}$，得到 **Poiseuille 定律**：
- **速度剖面（抛物线 parabolic）**：
  $$u(r) = \frac{1}{4\mu}\frac{\Delta p}{\ell}(R^2 - r^2) = u_{\max}\left[1 - \left(\frac{r}{R}\right)^2\right]$$
- **中心最大速度 ($r=0$)**：$u_{\max} = \frac{\Delta p\, R^2}{4\mu \ell}$
- **体积流量**：$Q = \frac{\pi R^4 \Delta p}{8\mu \ell}$ （注意 $R^4$ 的 4 次方！）
- **平均速度**：$V = \frac{Q}{\pi R^2} = \frac{u_{\max}}{2}$

### 3.2 Darcy 摩擦系数 (Darcy Friction Factor, $f_D$) 与水头损失 (Head Loss, $h_L$)
把 $Q = \pi R^2 V = \frac{\pi R^4 \Delta p}{8\mu \ell}$ 改写求 $\Delta p$，再用 $D = 2R$ 替换：
$$\Delta p = \frac{8\mu \ell V}{R^2} = \frac{32\mu \ell V}{D^2}$$
两边同除以动压 (kinetic energy per unit volume) $\frac{1}{2}\rho V^2$：
$$\frac{\Delta p}{\frac{1}{2}\rho V^2} = \frac{64\mu}{\rho V D}\left(\frac{\ell}{D}\right) = \frac{64}{Re}\left(\frac{\ell}{D}\right)$$
由此得到管流压降与沿程水头损失的**通用核心公式（Darcy-Weisbach 公式）**：
$$\Delta p = f_D \left(\frac{\ell}{D}\right)\left(\frac{\rho V^2}{2}\right), \qquad h_L = \frac{\Delta p}{\rho g} = f_D \left(\frac{\ell}{D}\right)\left(\frac{V^2}{2g}\right)$$
- **物理意义**：无量纲数 $f_D$ 把压降和管道长径比 ($\ell/D$) 及动能 ($\frac{1}{2}\rho V^2$) 联系起来。
- **层流精确值**：
  $$f_D = \frac{64}{Re} \qquad (\text{仅限层流 } Re < 2100)$$
- **湍流情况**：$\Delta p = f_D(\frac{\ell}{D})(\frac{\rho V^2}{2})$ **依然成立**，只是 $f_D$ 不再等于 $64/Re$，必须通过 Moody 图或 Colebrook / Haaland 公式求。

---

## 4. 管内剪应力分布 (Shear Stress Distribution) — 必考概念！

在充分发展管流中，取一个半径为 $r$、长度为 $\ell$ 的同轴圆柱流体微元做轴向动量平衡（因为充分发展，进出口动量通量抵消，合力为 0）：
$$\Delta p \cdot \pi r^2 - \tau \cdot (2\pi r \ell) = 0 \implies \boxed{\tau(r) = \frac{1}{2}\frac{\Delta p}{\ell}\,r}$$

- **中心线 ($r = 0$)**：$\tau = 0$（由轴对称性也可直接看出）。
- **管壁 ($r = R$)**：剪应力达到最大值，称为**壁面剪应力 (wall shear stress)**：
  $$\tau_w = \frac{1}{2}\frac{\Delta p}{\ell} R$$
- **径向分布形状**：从中心 $0$ 到管壁 $\tau_w$ 呈**严格线性分布**。

> [!IMPORTANT]
> **老师全大写强调的核心考点**：
> `TRUE FOR LAMINAR AND TURBULENT FLOWS!`
> 公式 $\tau(r) = \frac{1}{2}\frac{\Delta p}{\ell} r$ 的推导**只用了控制体动量平衡**，完全没假设流动是层流还是湍流！因此无论是层流还是湍流，总剪应力 $\tau(r)$ 随半径 $r$ **都是线性增加的**；只是在湍流里，$\tau = \tau_{\text{lam}} + \tau_{\text{turb}}$ 数值大得多，对应的压降 $\Delta p/\ell$ 也大得多。

---

## 5. 充分发展湍流 (Fully Developed Turbulent Flow, $Re > 4000$)

![层流与湍流速度剖面及线性剪应力分布对比](assets/ch8_02_laminar_vs_turbulent.svg)

### 5.1 层流 vs 湍流全面对比（高频简答/判断题）

| 对比维度 | 层流 (Laminar, $Re < 2100$) | 湍流 (Turbulent, $Re > 4000$) |
| :--- | :--- | :--- |
| **速度剖面形状** | 尖锐的**抛物线 (parabolic)**，$u_{\max} = 2V$ | 中心平坦、近壁陡峭的**钝头剖面 (blunted average profile)**，$u_{\max} \approx 1.2V$ |
| **速度场维度** | 1D：$\mathbf{u} = u(r)\mathbf{i}$ | 瞬时为 **3D**：$\mathbf{u} = u\mathbf{i} + v\mathbf{j} + w\mathbf{k}$（只能定义时间平均剖面） |
| **对流项 $(\mathbf{u}\cdot\nabla)\mathbf{u}$** | $= 0$ | $\neq 0$（强非线性） |
| **解析解** | **有**（Poiseuille 解） | **无解析解 (NO analytical solutions)**，只能靠实验或数值计算 (CFD) |
| **剪应力物理机制** | 分子/粒子的无规则热运动 (random motion of particles) | 宏观**涡团的无规则混合 (random motion of eddies)** |
| **壁面剪应力与损失** | 较小 | **显著更大 $\implies$ 能量损失 (losses) 更大** |

### 5.2 湍流近壁三层结构 (Near-Wall Structure)
虽然湍流主体由涡团主导，但紧贴管壁处因为无滑移条件，涡团脉动被强烈抑制，所以截面从管壁到中心分为三层：
1. **粘性底层 (Viscous sublayer)**：紧贴管壁的极薄一层，流体几乎呈层流状态，**层流粘性剪应力 ($\tau_{\text{lam}}$) 占主导**。
2. **重叠层 (Overlap layer)**：$\tau_{\text{lam}}$ 和 $\tau_{\text{turb}}$ 均不可忽略的过渡区。
3. **外层 (Outer layer)**：靠近管中心的大部分区域，**湍流雷诺剪应力 ($\tau_{\text{turb}}$) 占主导**。

三层叠加的总剪应力 $\tau = \tau_{\text{lam}} + \tau_{\text{turb}}$ 依然满足线性关系 $\tau = \frac{1}{2}\frac{\Delta p}{\ell} r$。

---

## 6. Moody 图与经验公式 (Moody Chart, Colebrook & Haaland)

在湍流区，Darcy 摩擦系数 $f_D$ 不再只取决于 $Re$，而是**雷诺数 $Re$** 和**相对粗糙度 (relative roughness) $\frac{\varepsilon}{D}$** 的函数（$\varepsilon$ 为管壁绝对粗糙度高度）。

### 6.1 看懂 Moody 图的四大分区（必考概念！）

![Moody 图四大分区与物理机制](assets/ch8_03_moody_regimes.svg)

**课件原图（`chapter_08.pdf` p.12，已扶正，查数与对照用）：**

![Moody 图课件原图](assets/ch8_moody_chart_original.png)

1. **层流区 (Laminar flow, $Re < 2100$)**：
   - 是一条斜率为 $-1$ 的直线：$f_D = \frac{64}{Re}$。
   - **关键概念**：**完全不受管壁粗糙度 $\varepsilon/D$ 影响**（粗糙管和光滑管在层流下 $f_D$ 完全相同）。
2. **临界区 (Critical zone, $2100 < Re < 4000$)**：
   - 层流向湍流转捩，流动不稳定，$f_D$ 出现大幅向上跃升。
3. **过渡湍流区 (Transition zone)**：
   - $f_D$ **同时依赖 $Re$ 和 $\varepsilon/D$**。
   - 最底部的曲线是**光滑管 (Smooth pipes, $\varepsilon/D = 0$)**，随 $Re$ 增大 $f_D$ 持续缓慢下降。
4. **完全湍流区 / 完全粗糙区 (Completely turbulent regime，虚线右侧)**：
   - 曲线变成**水平直线**！
   - **关键概念**：$f_D$ **不再依赖 $Re$**，**只取决于相对粗糙度 $\varepsilon/D$**！
   - **物理直觉**：$Re$ 非常高时，紧贴壁面的**粘性底层 (viscous sublayer)** 变得比管壁粗糙凸起 $\varepsilon$ 还要薄，凸起直接暴露在湍流中，粘性效应退居次要，压差阻力完全由粗糙度几何决定。

### 6.2 两个经验公式
- **Colebrook 公式**（高精度，但 $f_D$ 在等号两边都出现，**隐式方程，需要迭代 iterative method**）：
  $$\frac{1}{\sqrt{f_D}} = -2.0\log_{10}\left(\frac{\varepsilon/D}{3.7} + \frac{2.51}{Re\sqrt{f_D}}\right)$$
- **Haaland 公式**（精度略低，但**显式方程，可直接计算 directly computed**）：
  $$\frac{1}{\sqrt{f_D}} = -1.8\log_{10}\left[\left(\frac{\varepsilon/D}{3.7}\right)^{1.11} + \frac{6.9}{Re}\right]$$

---

## 7. 沿程损失、局部损失与管路能量方程 (Major & Minor Losses)

管路总水头损失分为两部分：
$$h_{L,\text{total}} = h_{L,\text{major}} + h_{L,\text{minor}}$$

1. **沿程损失 (Major losses)**：直管管壁摩擦引起，在**长直管**中占主导：
   $$h_{L,\text{major}} = f_D \left(\frac{\ell}{D}\right)\frac{V^2}{2g}, \qquad \Delta p_{\text{major}} = f_D \left(\frac{\ell}{D}\right)\frac{\rho V^2}{2}$$
2. **局部损失 (Minor losses)**：由阀门 (valves)、弯头 (elbows)、三通 (tees)、出入口、突扩/突缩等管件引起；这些几何突变会诱发**流动分离与回流区 (separated flow / recirculation)** 从而耗散机械能：
   $$h_{L,\text{minor}} = K\frac{V^2}{2g}, \qquad \Delta p_{\text{minor}} = K\frac{\rho V^2}{2}$$
   其中局部损失系数 $K$（或 $K_L$）由各管件几何通过**实验测定 (empirically determined)**。
   - **减阻直觉（课件 Fig. 8.31）**：$90^\circ$ 直角尖弯头内侧会产生大回流区，$K_L \approx 1.1$；如果在弯头里加装**导流叶片 (guide vanes)** 抑制分离，$K_L$ 可骤降到 $0.2$！
   - **阀门节流**：球阀 (ball valve) 全开时 $K_L = 0.05$，关掉 $2/3$ 时暴涨至 $K_L = 210$。

### 7.1 课件例题复盘：House Pipe（家用供水管路，p.15–16）

![总水头线 H(x) 演变与 90° 弯头导流叶片减阻机制](assets/ch8_04_major_minor_losses.svg)
将水头损失代入稳态管流能量方程（质量守恒 $\dot{m}_1 = \dot{m}_2$）：
$$\frac{p_1}{\gamma} + \frac{V_1^2}{2g} + z_1 = \frac{p_2}{\gamma} + \frac{V_2^2}{2g} + z_2 + \sum h_{L,\text{major}} + \sum h_{L,\text{minor}}$$
出口为自由射流 (free jet) $\implies p_2 = 0$（表压）。对比三种情况所需入口压强 $p_1$：
- **(a) 忽略所有损失**：$p_1 = 10.7\text{ psi}$（仅克服高度差 + 出口动能增加；总水头线 $H$ 是一条**水平直线**）。
- **(b) 只计沿程损失**：先算 $Re = 45000$（湍流）$\to$ 查 Moody 图/Colebrook 得 $f_D$ $\to$ $p_1 = 21.3\text{ psi}$（**翻倍！** 每段直管对应总水头 $H$ 的**斜向下直线**）。
- **(c) 计入全部沿程 + 局部损失**：$p_1 = 30.5\text{ psi}$（**无损失时的 3 倍！**）。

> [!WARNING]
> **两个高频概念注意点**：
> 1. **“Minor” 不等于“数值一定小”**！在较短但弯头、阀门很多的家用管路中，minor losses 完全可以和 major losses 旗鼓相当。
> 2. **画能量线 $H(x)$ 与压强线 $p(x)$ 的规律**（课件 p.16 底部两张图）：
>    - 无损失时，总水头 $H$ 处处恒定（水平线），$p$ 仅在爬坡或加速变细时下降。
>    - 有损失时，直管沿程损失表现为 $H$ **斜向下掉**，每个弯头/阀门局部损失表现为 $H$ 和 $p$ 出现一次**竖直台阶骤降 (step drop)**。
>    - *(注：课件 p.16 上方手写 $\Delta p = f_D(\frac{\varepsilon}{D})(\frac{\rho V^2}{2})$ 是一处笔误，应为 $\frac{\ell}{D}$。)*

---

## 8. 水力直径 (Hydraulic Diameter) — 非圆管怎么算 $Re$

对于矩形风道、环形通道等**非圆形管道 (non-cylindrical pipes)**，不能直接用“直径 $D$”，而是用**水力直径 (hydraulic diameter)** $D_h$ 代替：
$$D_h = \frac{4 \times \text{Area}}{\text{Wetted Perimeter}} = \frac{4A}{P}, \qquad Re = \frac{UD_h}{\nu}$$
- **验算圆管**：$D_h = \frac{4(\pi R^2)}{2\pi R} = 2R = D$，完全自洽。
- **常见矩形管（边长 $a \times b$，充满）**：$D_h = \frac{4ab}{2(a+b)} = \frac{2ab}{a+b}$。
- **正方形管（边长 $a$，充满）**：$D_h = a$。

---

## 9. 英文题干高频关键词速查

- *"completely filled pipe"* vs *"partially filled / open channel"* $\to$ 管流（压差驱动）vs 明渠流（重力驱动）
- *"entrance region"* vs *"fully developed flow"* $\to$ 边界层是否汇合、$\frac{\partial p}{\partial z}$ 是否为常数
- *"inviscid core"* $\to$ 入口段中心尚未被边界层吞没的区域
- *"blunted velocity profile"* $\to$ 湍流时间平均速度剖面的典型特征
- *"viscous sublayer"* $\to$ 湍流紧贴管壁的极薄层流区（解释为什么光滑/粗糙过渡依赖它与 $\varepsilon$ 的相对大小）
- *"completely turbulent / wholly rough regime"* $\to$ Moody 图右侧水平区，$f_D$ 仅依赖 $\varepsilon/D$、与 $Re$ 无关
- *"guide vanes"* $\to$ 弯头导流叶片，减少分离，大幅降低 $K_L$
- *"hydraulic diameter"* $\to$ $D_h = 4A/P$

---

## 10. 本章概念自测（模拟期末非计算题）

试着不看上面内容，用 1–2 句话回答下面 6 题，再点开核对：

1. **判断并解释**：公式 $\tau(r) = \frac{1}{2}\frac{\Delta p}{\ell} r$ 只对层流管流成立，对湍流不成立，对吗？
<details>
<summary>点击查看解析</summary>

**错 (False)**。它对**充分发展的层流和湍流都成立**，因为它直接来自对圆柱体流体微元的轴向动量平衡，没有用到任何层流速度剖面假设。
</details>

2. **定性比较**：在层流管流 ($Re = 1000$) 中，把一根很光滑的玻璃管换成内壁粗糙的铸铁管（管径、长度、流量都不变），沿程压降 $\Delta p$ 会明显增大吗？如果换成 $Re = 10^6$ 的完全湍流呢？
<details>
<summary>点击查看解析</summary>

- **$Re = 1000$（层流）**：**不会变化**。层流区 $f_D = 64/Re$ 与相对粗糙度 $\varepsilon/D$ 完全无关。
- **$Re = 10^6$（完全湍流）**：**会明显增大**。此时处于 Moody 图右侧完全粗糙区，$f_D$ 主要由 $\varepsilon/D$ 决定，粗糙度越大 $f_D$ 越大，$\Delta p$ 随之显著上升。
</details>

3. **物理图像**：为什么入口段 ($z < \ell_e$) 的压强下降梯度 $|\frac{\partial p}{\partial z}|$ 比充分发展段 ($z > \ell_e$) 更大？
<details>
<summary>点击查看解析</summary>

两个原因叠加：(1) 入口段边界层很薄，壁面速度梯度 $\frac{\partial u}{\partial r}$ 极大，壁面剪应力 $\tau_w$ 更大；(2) 随着边界层变厚、近壁流体减速，为满足质量守恒，中心无粘核心流体必须**加速**，需要额外的压降来提供加速度（动能增加）。
</details>

4. **Moody 图机制**：在 Moody 图最右侧的 *completely turbulent* 区域，为什么 $f_D$ 变成水平线（不再随 $Re$ 变化）？
<details>
<summary>点击查看解析</summary>

当 $Re$ 足够高时，近壁的**粘性底层 (viscous sublayer)** 变得比管壁粗糙度高度 $\varepsilon$ 还薄，粗糙凸起完全暴露在湍流中，阻力完全由粗糙凸起引起的压差/涡团耗散主导，粘性效应（即 $Re$）不再起决定作用，因此 $f_D$ 仅取决于 $\varepsilon/D$。
</details>

5. **画图/概念**：同样平均流速 $V$ 下，画出圆管充分发展层流与湍流的速度剖面对比，并指出哪个的壁面剪应力 $\tau_w$ 更大、为什么？
<details>
<summary>点击查看解析</summary>

- 层流是尖抛物线（$u_{\max} = 2V$），湍流中心更扁平（blunted，$u_{\max} \approx 1.2V$），但在紧贴管壁处速度从 $0$ 骤升到接近中心速度。
- **湍流的壁面剪应力 $\tau_w$ 更大**：因为近壁速度梯度 $|\frac{\partial u}{\partial r}|_{r=R}$ 远比层流陡峭（且涡团混合带来更强动量交换），所以损失也更大。
</details>

6. **快速计算概念**：一个横截面为 $0.2\text{ m} \times 0.4\text{ m}$ 的矩形风管充满空气流动，求它的水力直径 $D_h$。
<details>
<summary>点击查看解析</summary>

$$D_h = \frac{4A}{P} = \frac{4 \times (0.2 \times 0.4)}{2 \times (0.2 + 0.4)} = \frac{0.32}{1.2} \approx 0.267\text{ m}$$
</details>
