# ME 310 · Chapter 1 复习讲义：流体性质与基础概念 (Fluid Properties & Fundamentals)

> **对应资料**：`ME 310/01 课件/chapter_01.pdf`（共 20 页，对应 HW01–HW02；注：`补充讲义/correction_01.pdf` 为 Ch 5 角动量例题勘误，不属于本章）。
>
> **阅读方式**：每一节都先用大白话讲清**「这一节到底在解决什么物理/工程问题」**，再自然引出公式、老师手写强调的直觉和必考结论，绝不硬背。

---

## 1. 到底什么是“流体”？(What Is a Fluid?)

### 这一节在解决什么问题？
> **“水、油、蜂蜜一看就是流体，石头一看就是固体；但发胶 (hair gel)、橡皮泥 (silly putty)、沥青 (pitch) 到底算固体还是流体？流体和固体的本质分界线在哪里？”**

### 用“搓一搓”（剪切实验）一刀切清本质
往一块材料上表面轻轻施加一个**切向力 / 剪应力 (shear stress, $\tau = F/A$)**：
1. **固体 (Solid)**：稍微歪一点（产生有限变形），然后就**停住不动了**！
   - 抵抗变形的能力叫**弹性 (Elasticity, $G$)**——抵抗的是**变形量本身 (deformation)**。
2. **流体 (Fluid)**：只要剪应力 $\tau$ 不撤掉，它就会**一直变形下去，也就是“流起来” (keeps deforming, it "flows")**！
   - 抵抗流动的能力叫**粘度 (Viscosity, $\mu$)**——抵抗的不是变形量，而是**变形的速率 (rate of deformation)**。

### 课件里的“灰色地带”例子（p.2）
- **橡皮泥 (Silly putty)**：看时间尺度——**短时间**（猛地砸地上）像固体会弹起来；**长时间**（放桌上不管）像液体慢慢摊平！
- **发胶 (Hair gel) / 牙膏**：看剪应力大小——**低 $\tau$** 时像固体稳稳定型；**高 $\tau$**（用手一抹）像液体顺滑流开！

> [!IMPORTANT]
> **必考推论 (Corollary, p.2)**：
> **静止平衡的流体 (a fluid at equilibrium) 绝对不能承受任何剪应力！** 它只能承受自身重力，以及**垂直于边界的法向力（压强 pressure）**。（这就是整个 Chapter 2 流体静力学的地基！）

---

## 2. 量纲、单位制与量纲齐次性 (Dimensions, Units & Dimensional Homogeneity)

### 这一节在解决什么问题？
> **“物理公式那么多、符号那么杂，考场上忘了某个常数或平方怎么办？写错单位怎么一眼查出来？”**

### 4 个基本量纲撑起整个经典流体力学（p.3–4）
经典流体力学里**所有物理量**都可以用 **4 个基本量纲 (primary dimensions)** 拼出来：
- **长度 (Length, $L$)**：`[m]`（SI） / `[ft]`（British）
- **时间 (Time, $T$)**：`[s]` / `[s]`
- **质量 (Mass, $M$)**：`[kg]` / `[slug]` *(老师专门在英制 slug 旁边画了个吐槽表情 `?!#☠️`，整门课主力用 **SI 单位制**)*
- **温度 (Temperature, $\Theta$)**：`[K]` 或 `[°C]` / `[°F]`

### 几个高频导出量 (Secondary Dimensions) 与量级直觉
- **力 (Force)**：$F = m\cdot a \implies [\text{N}] = [\text{kg}\cdot\text{m/s}^2]$。
- **压强 (Pressure) / 应力 (Stress)**：$p = F/A \implies [\text{N/m}^2] = [\text{Pa}]$。
  - **老师的神级直觉（p.4）**：**$1\text{ Pa}$ 非常非常小，差不多相当于“桌子上放了一片火腿片 (a slice of ham on the desk)”产生的压强！** 所以正常大气压高达 $p_{\text{atm}} \approx 10^5\text{ Pa} = 101\text{ kPa}$。
- **运动粘度 (Kinematic viscosity, $\nu$)**：从 Navier-Stokes 方程 $\frac{\partial \mathbf{u}}{\partial t} + (\mathbf{u}\cdot\nabla)\mathbf{u} = -\frac{\nabla p}{\rho} + \nu\nabla^2\mathbf{u}$ 反推量纲（p.6–7）：
  - 先查**矢量一致性 (vector consistency)**：$\mathbf{u}\cdot\nabla$ 是标量算子，$\nabla p$、$\frac{\partial\mathbf{u}}{\partial t}$、$\nabla^2\mathbf{u}$ 都是矢量，全式匹配！
  - 再查**单位**：等式各项单位都是加速度 $[\text{m/s}^2]$，而 $[\nabla^2\mathbf{u}] = \frac{[\text{m/s}]}{[\text{m}^2]} = \frac{1}{\text{m}\cdot\text{s}}$，所以：
    $$[\nu] = \left[\frac{\text{m}^2}{\text{s}}\right] \qquad \left(\text{本质上 }\nu = \frac{\mu}{\rho}\right)$$

### 考场保命法则：量纲齐次性 (Dimensional Homogeneity, p.5–7)
- **核心原则**：任何有物理意义的方程，**每一项的量纲必须完全相同**！
- **老师两次加框强调**：`ALWAYS WRITE DOWN UNITS! → less mistakes & you can "guess" your equation`（比如一眼从 $p = \rho\sqrt{gh}, m\sqrt{gh}, mgh, \rho g h$ 里用单位秒选出 $p = \rho g h$）。
- **一般齐次方程 (Generally homogeneous equation)**：方程里的系数如果**无量纲**（例如孔口出流公式 $Q = 0.61 A\sqrt{2gh}$ 中的 $0.61$），那么**不管你用哪套单位制（只要内部统一）**，方程都直接成立、不用改系数！

---

## 3. 基础物性：质量、重量、密度与几个“比重” (Basic Fluid Properties)

### 这一节在解决什么问题？
> **“同样一杯液体，水、油、水银轻重差那么多，怎么定量描述它们的‘份量’？为什么冬天湖面结冰是从上往下结、鱼不会冻死？”**

### 1. 质量 (Mass) vs 重量 (Weight)（p.8）
- **质量 ($m$, `[kg]`)**：物体的固有属性 (intrinsic property)——**你在地球上和木星 (Jupiter) 上质量完全一样**。
- **重量 ($W = mg$, `[N]`)**：是一种**力**，取决于当地重力加速度 $g$——**你在木星上重得多**！
- **课件例题（p.9）**：火箭助推器带着装满压缩气体（体积 $V$、密度 $\rho$）的储罐以加速度 $a$ 竖直向上加速，储罐压在支架上的力为：
  $$F - W = ma \implies F = (\rho V)(a + g)$$

### 2. 密度 ($\rho$) 与水的 $4^\circ\text{C}$ 奇迹（p.8–9）
- **密度 (Density)**：$\rho = \frac{\text{mass}}{\text{volume}}$ (`[kg/m³]`) —— 老师标注 `very useful in fluid mechanics`。
- **水的反常密度曲线（必考概念！）**：水的密度随温度变化，在 **$4^\circ\text{C}$ 达到最大值**（$1000\text{ kg/m}^3$）。温度降到 $0^\circ\text{C}$ 结冰时密度反而变小 $\implies$ **冰会浮在水面上！** 这对地球生命至关重要（冬天湖面结冰隔热，湖底 $4^\circ\text{C}$ 的水不结冰）。
- **三个衍生量**（老师调侃为 *"kinda useless"*，但题目经常用它们给已知条件，必须秒换算成 $\rho$！）：
  - **比容 (Specific volume)**：$v = \frac{1}{\rho}$ (`[m³/kg]`)
  - **重度 / 比重 (Specific weight)**：$\gamma = \frac{\text{weight}}{\text{volume}} = \rho g$ (`[N/m³]`)
  - **相对密度 / 比重 (Specific gravity)**：$SG = \frac{\rho}{\rho_{\text{H}_2\text{O at }4^\circ\text{C}}}$（无量纲；$SG > 1$ 下沉，$SG < 1$ 上浮）。

---

## 4. 动力粘度 ($\mu$)、牛顿粘性定律与非牛顿流体（本章最核心！）

### 这一节在解决什么问题？
> **“搅一杯茶轻轻松松，搅一杯枫糖浆 (maple syrup) 却费劲得很，而且一松手糖浆瞬间就停了——这个‘粘稠阻力’怎么量化？温度升高时，液体和气体的粘度为什么反向变化？”**

### 物理直觉：粘度 = 抵抗变形速率 = 能量耗散
搅枫糖浆比搅茶费劲 $\implies$ 更粘稠 (more viscous) $\implies$ 对**变形速率**的阻力更大 $\implies$ **粘性耗散 (dissipation)** 越强，流体的动能 ($\propto v^2$) 死得越快（转化为热量）。

![牛顿粘性定律与非牛顿流体流变曲线](assets/ch1_01_viscosity_rheology.svg)

### 平板剪切实验的 3 个实验事实（p.10–12）
把一层厚度为 $b$ 的流体夹在固定底板和以速度 $U$ 平移的上板之间：
1. **实验事实 #1 — 无滑移条件 (No-slip condition)**：流体分子会牢牢“粘”在固体壁面上，与壁面同速：
   $$u|_{y=0} = 0, \qquad u|_{y=b} = U$$
2. **实验事实 #2 — 线性速度剖面（稳态层流特例）**：速度从 $0$ 线性涨到 $U$，$u(y) = U\frac{y}{b}$，速度梯度 $\frac{\partial u}{\partial y} = \frac{U}{b} = \text{const}$。
   - 经几何推导，微小时间 $\delta t$ 内液柱偏转的剪切角（**剪应变 shear strain** $\delta\beta$，无量纲）满足 $\tan(\delta\beta) \approx \delta\beta = \frac{U\delta t}{b}$，因此**剪切应变率 (strain rate)** 就是速度梯度：
     $$\dot{\gamma} \equiv \frac{\partial \beta}{\partial t} = \frac{U}{b} = \frac{\partial u}{\partial y} \qquad \left[\frac{1}{\text{s}}\right]$$
3. **实验事实 #3 — 牛顿粘性定律 (Newton's Law of Viscosity)**：对于水、油、空气等常见**牛顿流体 (Newtonian fluids)**，剪应力与应变率成正比，比例系数就是**动力粘度 (dynamic viscosity, $\mu$)**：
   $$\boxed{\tau = \mu\frac{\partial u}{\partial y}} \qquad \left(\mu\text{ 单位：}\text{Pa}\cdot\text{s} = \frac{\text{kg}}{\text{m}\cdot\text{s}}\right)$$
   - **关键特征（Note #2）**：牛顿流体的 $\mu$ **与所加剪应力 $\tau$ 或应变率 $\dot{\gamma}$ 无关**（$\tau$-$\dot{\gamma}$ 图上是过原点的直线，斜率越大越粘：原油 > 水 > 空气）。

### 必考概念 1：温度升高 ($T \uparrow$) 对粘度 $\mu$ 的**相反**影响（Note #3, p.13）
| 流体类型 | 温度 $T \uparrow$ 时 $\mu$ 的变化 | 敏感程度 | 微观物理解释（考场原话模板！） |
| :--- | :--- | :--- | :--- |
| **液体 (Liquids)** | **$\mu \downarrow$（变稀）** | **强依赖 (strong)** | 分子间距近，阻力主要来自**分子间引力/化学键**；升温使分子键变松 (bonds become looser) $\implies$ 阻力变小！（比如热蜂蜜比冷蜂蜜好倒） |
| **气体 (Gases)** | **$\mu \uparrow$（变粘）** | **温和依赖 (mild)** | 分子本来就很松散，阻力主要来自**分子无规则碰撞带来的动量交换 (collisions / momentum exchange)**；升温使分子跑得更快、碰撞更频繁 $\implies$ 阻力变大！ |

### 必考概念 2：非牛顿流体 (Non-Newtonian Fluids) 与流变学 (Rheology)（Note #4, p.14）
不是所有流体都听牛顿的话！当 $\tau$ 与 $\dot{\gamma}$ 不再成正比（$\tau = f(\dot{\gamma})$），研究它们的学科叫**流变学 (Rheology)**，记住 3 种典型曲线（见上图右）：
1. **宾汉塑性流体 (Bingham plastic)**（如牙膏、发胶）：有**初始屈服应力 (yield stress)**，剪应力不够大时纹丝不动（像固体），超过阈值才开始流。
2. **剪切变稀 (Shear-thinning)**（如油漆 paint）：越用力刷（$\dot{\gamma}\uparrow$），表观斜率越小、越顺滑；停手不动时又变稠不会流挂。
3. **剪切变稠 (Shear-thickening)**（如流沙 quicksand、玉米淀粉糊）：越剧烈挣扎（$\dot{\gamma}\uparrow$），斜率越陡、阻力猛增变得像石头一样硬！

### 课件经典例题：平行板油膜耗散功率（p.14–16）
上板面积 $A$、匀速 $U$ 滑过厚度 $b$ 的 SAE 原油膜，需要多少功率 $P$？
- **灵魂拷问**：牛顿第一定律不是说匀速运动不需要力吗，为什么这里要持续输入功率？
  - **答**：因为**粘性在不断耗散能量 (viscosity dissipates)**！
- **推导**：$P = F\cdot U = (\tau A)\cdot U = \left(\mu\frac{U}{b}\right) A U = \boxed{\frac{\mu A}{b} U^2}$。
- **物理合理性自检 (Sanity Check, p.16)**：
  - $\mu\uparrow \Rightarrow P\uparrow$；$A\uparrow \Rightarrow P\uparrow$；
  - **$b\uparrow \Rightarrow P\downarrow$**（油膜越厚，速度坡度 $\frac{U}{b}$ 越缓，粘性耗散越小！）；
  - **为什么是 $U^2$？** 因为粘性阻力本身正比于 $U$，功率 $P = F\cdot U$ 再乘一个 $U$，所以速度翻倍，摩擦耗散功率变 **4 倍**！

---

## 5. 表面张力 ($\sigma$)、液滴压差与毛细现象 (Surface Tension & Capillarity)

### 这一节在解决什么问题？
> **“为什么水黾能在水面上轻功水上漂？为什么失重时的水滴自动缩成圆球？为什么把细玻璃管插进水里水会自己往上爬，插进水银里反而被压下去？”**

### 微观直觉：表面分子的“不平衡拉力”（p.17）
- 液体**内部**的分子：四面八方都被邻居拉着，合力为 $0$。
- 液体**表面**的分子：外面没有液体邻居了，受力极不平衡，被强行**往液体内部拉 (pulled back in)**！
- 结果：液体表面像绷紧的橡皮膜一样，拼命想**最小化表面积 (minimize surface area)**（同等体积下球体表面积最小 $\implies$ 液滴/气泡呈球形）。
- **表面张力系数 (Surface tension, $\sigma$)**：沿表面任意一条接触线、且**切于液面、垂直于接触线**的单位长度拉力：
  $$\sigma = \frac{\text{Force}}{\text{Length}} \left[\frac{\text{N}}{\text{m}}\right] = \frac{\text{Energy}}{\text{Area}} \left[\frac{\text{J}}{\text{m}^2}\right], \qquad F_{\text{surface}} = \sigma \cdot L_{\text{contact line}}$$

![表面张力：液滴内部压差与毛细管亲水疏水对比](assets/ch1_02_surface_tension_capillary.svg)

### 两大必考模型（全靠画 FBD 列 $\sum F = 0$！）

#### 模型一：球形液滴/气泡的内部附加压强（p.18）
把半径为 $R$ 的球形液滴（单液面）拦腰切开成半球，看水平受力平衡：
- **内部超压往外推**：$F_p = \Delta p \cdot (\pi R^2)$
- **表面张力沿圆周往回拽**：$F_{\text{surface}} = \sigma \cdot (2\pi R)$
- 两力平衡 $\Delta p\cdot \pi R^2 = 2\pi R\sigma \implies$
  $$\boxed{\Delta p = \frac{2\sigma}{R}}$$
- **直觉与提醒**：液滴**越小 ($R\downarrow$)**，内部压强**越高**！*(注：若是空气中的**肥皂泡**，因为有内、外**两个**液-气界面，拉力翻倍，则 $\Delta p = \frac{4\sigma}{R}$。)*

#### 模型二：毛细管上升/下降高度 (Capillary Rise Height, p.19–20)
毛细现象是**两个物理机制**共同作用的结果：**表面张力 ($\sigma$)** + **液体-管壁相互作用 (liquid-wall interaction)**，后者由**接触角 (contact angle, $\theta$)** 刻画：
- **亲水 / 润湿 (Hydrophilic, $\theta < \frac{\pi}{2}$)**：如水与干净玻璃，液体爱贴壁 $\implies$ 形成**凹液面**，表面张力向上拉着液柱往上爬（$h > 0$）。
- **疏水 / 不润湿 (Hydrophobic, $\theta > \frac{\pi}{2}$)**：如水银与玻璃，液体讨厌管壁 $\implies$ 形成**凸液面**，表面张力往下压（$h < 0$，**毛细下降**！）。

对半径为 $R$ 的细管内液柱做竖直力平衡（向上的表面张力竖直分量 = 液柱重力）：
$$2\pi R \sigma \cos\theta = \rho g (\pi R^2 h) \implies \boxed{h = \frac{2\sigma\cos\theta}{\rho g R}}$$
- **Sanity Check（p.20）**：管越细 ($R\downarrow$) 爬得越高 ($h\uparrow$)；密度越大 ($\rho\uparrow$) 爬得越矮；一旦 $\theta > 90^\circ$，$\cos\theta < 0 \implies h < 0$（管内液面低于外部液面）。

---

## 6. 英文题干高频关键词速查

- *"fluid vs. solid / continuous deformation under shear stress"* $\to$ 流体在任意微小剪应力下持续变形；静止平衡流体只能承受法向力（压强），剪应力必为 0
- *"dimensional homogeneity / generally homogeneous equation"* $\to$ 方程各项量纲必须一致；无量纲系数方程在任何一致单位制下通用
- *"kinematic viscosity ($\nu$) vs. dynamic viscosity ($\mu$)"* $\to$ $\nu = \mu/\rho$ (`[m²/s]`)，$\mu$ (`[Pa·s]`)
- *"no-slip condition / linear velocity profile"* $\to$ 壁面处流体速度等于壁面速度；稳态层流平行板间隙内 $\frac{\partial u}{\partial y} = \frac{U}{b}$
- *"Newtonian / shear-thinning / shear-thickening / Bingham plastic"* $\to$ 识别 $\tau$-$\dot{\gamma}$ 曲线形状与生活实例（水/油漆/流沙/牙膏）
- *"viscosity dependence on temperature (liquids vs. gases)"* $\to$ 液体升温 $\mu\downarrow$（分子键变松），气体升温 $\mu\uparrow$（分子碰撞加剧）
- *"surface tension ($\sigma$) / contact angle ($\theta$) / hydrophilic vs. hydrophobic"* $\to$ $\Delta p = \frac{2\sigma}{R}$，$h = \frac{2\sigma\cos\theta}{\rho g R}$

---

## 7. 本章概念自测（模拟期末非计算题，共 7 题）

1. **本质定义**：固体和流体在承受恒定剪应力 $\tau$ 时有什么本质区别？由此推出静止平衡的流体能承受什么力？
<details>
<summary>点击查看解析</summary>

- **固体**：产生有限变形后停止（抵抗变形量，由弹性模量 $G$ 刻画）。
- **流体**：只要剪应力存在就会持续不断变形、流动（抵抗变形速率，由粘度 $\mu$ 刻画）。
- **推论**：静止平衡的流体内部**不可能存在剪应力**，它只能承受自身重量和垂直于边界的法向应力（即压强 $p$）。
</details>

2. **量纲检验**：为什么说孔口出流公式 $Q = 0.61 A\sqrt{2gh}$ 是一个“一般齐次方程 (generally homogeneous equation)”？如果换用英制单位（ft, s）计算，前面的 $0.61$ 需要改吗？
<details>
<summary>点击查看解析</summary>

检查单位：$[A\sqrt{2gh}] = [\text{m}^2]\sqrt{[\text{m/s}^2][\text{m}]} = [\text{m}^3/\text{s}] = [Q]$，说明系数 $0.61$ 是**无量纲的**。因此只要公式里所有物理量在同一套单位制内保持一致，换用英制单位时 **$0.61$ 不需要做任何修改**。
</details>

3. **高频概念**：温度升高时，**液体**和**气体**的动力粘度 $\mu$ 分别怎么变化？请各用一句话说出微观物理原因。
<details>
<summary>点击查看解析</summary>

- **液体**：$T\uparrow \implies \mu\downarrow$（显著降低），因为液体阻力主要来自紧密排列的分子间引力/化学键，升温使分子键变松、更易滑移。
- **气体**：$T\uparrow \implies \mu\uparrow$（温和升高），因为气体分子原本松散，阻力来自热运动碰撞产生的动量交换，升温使分子速度加快、碰撞更频繁。
</details>

4. **曲线识别**：在 $\tau$（纵轴）对 $\dot{\gamma}$（横轴）的流变图上，牙膏 (Bingham plastic)、油漆 (shear-thinning) 和流沙 (shear-thickening) 的曲线分别长什么样？
<details>
<summary>点击查看解析</summary>

- **牙膏（宾汉塑性）**：不从原点出发，在纵轴 $\tau$ 上有一个正截距（屈服应力），超过该值后近似直线上升。
- **油漆（剪切变稀）**：过原点，曲线**向上凸**（斜率随 $\dot{\gamma}$ 增大而减小，越刷越稀）。
- **流沙（剪切变稠）**：过原点，曲线**向下凹**（斜率随 $\dot{\gamma}$ 增大而增大，越挣扎越硬）。
</details>

5. **物理直觉**：用平板以恒定速度 $U$ 拖着一层厚度为 $b$ 的牛顿油膜匀速滑动。如果把油膜厚度 $b$ 加倍、同时把拖行速度 $U$ 也加倍，维持匀速所需的功率 $P$ 会变成原来的几倍？
<details>
<summary>点击查看解析</summary>

由 $P = \frac{\mu A}{b} U^2$：
- $b$ 加倍使 $P$ 变为 $\frac{1}{2}$；
- $U$ 加倍使 $U^2$ 变为 $4$ 倍；
- 综合结果：$P$ 变为原来的 $\frac{4}{2} = \mathbf{2\text{ 倍}}$。
</details>

6. **生活与工程现象**：两个用同种液体吹出的微小液滴，大液滴半径是小液滴的 2 倍。哪个液滴内部的压强更高？为什么？
<details>
<summary>点击查看解析</summary>

**小液滴内部压强更高**（超压 $\Delta p$ 是大液滴的 2 倍）。因为 $\Delta p = \frac{2\sigma}{R}$，半径越小，表面弯曲越剧烈，表面张力向内“勒紧”产生的附加压强越大。
</details>

7. **毛细现象**：把一根极细的玻璃管插入水银槽中（玻璃-水银接触角 $\theta \approx 140^\circ > 90^\circ$），管内水银液面会比槽外液面高还是低？弯液面是向上凸还是向下凹？
<details>
<summary>点击查看解析</summary>

管内水银液面会**低于**槽外液面（毛细下降，$h = \frac{2\sigma\cos\theta}{\rho g R} < 0$），且弯液面呈**向上凸 (convex)** 的形状。因为 $\theta > 90^\circ$ 属于疏水/不润湿情况，表面张力沿管壁向下拉扯液面。
</details>
