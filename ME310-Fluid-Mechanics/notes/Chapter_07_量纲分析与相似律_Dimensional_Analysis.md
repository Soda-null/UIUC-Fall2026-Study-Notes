# ME 310 · Chapter 7 复习讲义：量纲分析、无量纲数与相似律 (Dimensional Analysis)

> **对应资料**：`ME 310/01 课件/chapter_07.pdf`（共 16 页，含 Buckingham Pi 定理手写讲义 + Prof. Gazzola 经典论文案例 *Scaling Macroscopic Aquatic Locomotion*）；对应作业 **HW11**。
>
> **阅读方式**：Chapter 7 是全书**最“四两拨千斤”**的一章——就算 Navier-Stokes 方程完全解不出来，靠量纲分析也能把几十万次实验压缩成 **1 条曲线**，甚至用一个小模型测出整架大飞机的受力！

---

## 1. 为什么要做量纲分析？(Why Dimensional Analysis?)

### 这一节在解决什么工程噩梦？
> **“假设你想研究一段水平圆管里单位长度的压降 $\Delta p_\ell$ 跟管径 $D$、密度 $\rho$、粘度 $\mu$、流速 $U$ 之间是什么关系（$\Delta p_\ell = f(D, \rho, \mu, U)$）。如果用笨办法做实验：每个变量测 10 个点，控制变量法需要做 $10^4 = 10{,}000$ 次实验，还要买几十种不同液体和管子！怎么办？”**

### 量纲分析的“降维打击”直觉（课件 p.2–3）
1. **去掉“尺码 (Scales)”的干扰**：物理规律根本不关心你是用米还是厘米、是大鲸鱼还是小蝌蚪、是风洞里的玩具模型还是天上的真飞机。
2. **智能打包 (Smart Packing)**：与其一个一个单独调 $D, \rho, \mu, U$，不如把它们打包成少数几个**无量纲组合 ($\Pi$ groups)**。
3. **奇迹发生**：如果两个大小完全不同的系统，所有无量纲 $\Pi$ 数值完全一样，那它们在流体力学眼里就是**完全一模一样 (IDENTICAL)** 的！上面的 5 变量圆管问题，打包后只需要测 **1 条单变量曲线 $\Pi_1 = \phi(\Pi_2)$**——实验量从 $10{,}000$ 次瞬间降到 **10 次**！

---

## 2. Buckingham $\Pi$ 定理与五步标准流程（必考计算 + 概念！）

### 这一节在解决什么问题？
> **“随便给我一个未知的物理问题，我怎么知道它最少能打包成几个无量纲 $\Pi$ 组？又该按什么傻瓜步骤把它们一个不漏地凑出来？”**

### Buckingham $\Pi$ 定理原文（课件 p.2）
> *"An equation involving $k$ variables can be reduced to a relationship among $k - r$ independent dimensionless groups, where $r$ is the number of reference dimensions required to describe the variables."*

一句话翻译：**原来有 $k$ 个物理变量、涉及 $r$ 个基本量纲（流体力学里通常是质量 $M$、长度 $L$、时间 $T$，所以 $r = 3$），就一定能压缩成 $k - r$ 个独立的无量纲 $\Pi$ 组：**
$$u_1 = f(u_2, u_3, \dots, u_k) \quad \Longrightarrow \quad \boxed{\Pi_1 = \phi(\Pi_2, \Pi_3, \dots, \Pi_{k-r})}$$

![Buckingham Pi 定理五步降维流程图](assets/ch7_01_buckingham_pi_workflow.svg)

### 课件经典例题完整走一遍：圆管压降 $\Delta p_\ell = f(D, \rho, \mu, U)$（p.3–5）

- **Step 1：列出所有独立变量 ($k$)**
  - 一般从 4 个抽屉里找齐：**几何** ($D$)、**运动学** ($U$)、**流体物性** ($\rho, \mu$)、**外部响应/因变量** ($\Delta p_\ell$)。
  - 本题共 **$k = 5$** 个变量。
- **Step 2：把每个变量拆成基本量纲 ($r$)**
  - $[\Delta p_\ell] = \frac{\text{N}/\text{m}^2}{\text{m}} = \frac{\text{kg}}{\text{m}^2\cdot\text{s}^2}$，$[D] = \text{m}$，$[\rho] = \frac{\text{kg}}{\text{m}^3}$，$[\mu] = \frac{\text{kg}}{\text{m}\cdot\text{s}}$，$[U] = \frac{\text{m}}{\text{s}}$。
  - 用到了 $\text{kg}, \text{m}, \text{s}$ 全部 3 个基本量纲 $\implies$ **$r = 3$**。
- **Step 3：算出需要几个 $\Pi$ 组**
  - $k - r = 5 - 3 = 2$ $\implies$ 只需写成 **$\Pi_1 = \phi(\Pi_2)$**！
- **Step 4：挑选 $r = 3$ 个重复变量 (Repeating Variables)** — **最容易踩坑的一步！**
  - 选出 **$D, U, \rho$**（剩下的 $\Delta p_\ell, \mu$ 是非重复变量）。
  > [!IMPORTANT]
  > **选重复变量的 3 条黄金铁律**：
  > 1. **必须量纲独立 (Dimensionally independent)**：你选出来的这 $r$ 个变量，**它们自己绝对不能互相抵消拼出一个无量纲数**！（比如绝不能同时选管径 $D$ 和管长 $\ell$，因为 $D/\ell$ 已经无量纲了！）
  > 2. **必须覆盖全部 $r$ 个基本量纲**：万能口诀 = **1 个几何 ($D$) + 1 个速度 ($U$) + 1 个密度 ($\rho$)**，刚好稳稳覆盖 $L, T, M$！
  > 3. **尽量选简单量，且绝不选因变量（如 $\Delta p_\ell$）**：这样因变量只出现在 $\Pi_1$ 中，方便最后解出 $\Pi_1 = \phi(\Pi_2, \dots)$。
- **Step 5：逐个拼出 $\Pi$ 组 + 强制量纲验算！**
  - **拼 $\Pi_1$**：$\Pi_1 = \Delta p_\ell \cdot D^a U^b \rho^c$，令 $\text{kg}, \text{m}, \text{s}$ 指数全为 $0$ $\implies a=1, b=-2, c=-1$：
    $$\Pi_1 = \frac{\Delta p_\ell D}{\rho U^2} \quad \text{（物理意义：压力 / 惯性力，正是 Ch 8 的摩擦因子 } f_D \text{ 形式！）}$$
  - **拼 $\Pi_2$**：$\Pi_2 = \mu \cdot D^a U^b \rho^c$，解得 $a=-1, b=-1, c=-1$：
    $$\Pi_2 = \frac{\mu}{DU\rho} = \frac{1}{Re} \quad \text{（物理意义：粘性力 / 惯性力，雷诺数的倒数！）}$$
  - **最终关系**：$\frac{\Delta p_\ell D}{\rho U^2} = \phi\left(\frac{\mu}{DU\rho}\right)$（或等价写成 $\phi(Re)$）。
  - *注意*：Buckingham $\Pi$ 定理只能告诉你**“$\Pi_1$ 只是 $\Pi_2$ 的函数”**，但**具体函数 $\phi(\cdot)$ 长什么样，必须靠实验、CFD 或理论求解**（这就是 Chapter 8 的 Moody Chart！）。

---

## 3. 常见无量纲数（力的比值）与 模型相似律 (Similarity)

### 这一节在解决什么问题？
> **“造一架真波音 747 或一艘巨轮太贵了，工程师都在风洞/水池里用 $1:20$ 的缩比模型先测。模型里的风速该开多大？模型测出来的阻力怎么换算成真飞机的阻力？”**

![常见无量纲数与模型相似律](assets/ch7_02_dimensionless_groups_similarity.svg)

### 1. 流体力学 6 大常见无量纲数 = “两种物理力的拔河比赛”
每个无量纲数都不是瞎凑的符号，而是**分子上的力 $\div$ 分母上的力**：

| 无量纲数 | 符号与公式 | 物理力比值 | 什么时候必须管它？ |
|---|---|---|---|
| **雷诺数 (Reynolds)** | $Re = \dfrac{\rho U L}{\mu} = \dfrac{UL}{\nu}$ | $\dfrac{\text{惯性力}}{\text{粘性力}}$ | **几乎所有粘性流动**（管流、风洞、边界层、潜艇） |
| **弗劳德数 (Froude)** | $Fr = \dfrac{U}{\sqrt{gL}}$ | $\dfrac{\text{惯性力}}{\text{重力}}$ | **有自由液面 (free surface)** 的流动（轮船兴波、大坝溢洪道、明渠） |
| **欧拉数 (Euler)** | $Eu = \dfrac{\Delta p}{\rho U^2}$ | $\dfrac{\text{压力}}{\text{惯性力}}$ | 压降主导问题（管路、阀门、水泵空化） |
| **马赫数 (Mach)** | $Ma = \dfrac{U}{c}$ | $\dfrac{\text{惯性力}}{\text{可压缩力}}$ | 高速气体流动（$Ma > 0.3$ 必须考虑可压缩性） |
| **斯特劳哈尔数 (Strouhal)** | $St = \dfrac{fL}{U}$ (或 $\dfrac{fA}{U}$) | $\dfrac{\text{非定常振荡惯性}}{\text{定常对流惯性}}$ | 周期性流动（卡门涡街脱落频率、鱼游摆尾） |
| **韦伯数 (Weber)** | $We = \dfrac{\rho U^2 L}{\sigma}$ | $\dfrac{\text{惯性力}}{\text{表面张力}}$ | 微小液滴雾化、气泡、毛细波 |

### 2. 模型实验与相似三层级 (Modeling & Similarity Laws)
记缩比模型为下标 $m$ (model)，真实原型为下标 $p$ (prototype)。要让模型的实验结果能精确预测原型，必须满足 **相似三层级**：
1. **几何相似 (Geometric Similarity)**：模型与原型形状完全等比例缩放（所有长度比 $L_m/L_p$ 相同，连表面相对粗糙度 $\varepsilon/D$ 也要一致）。
2. **运动学相似 (Kinematic Similarity)**：对应点的速度方向相同、流线图形相似。
3. **动力学相似 (Dynamic Similarity — 最强条件)**：所有起主导作用的独立无量纲数相等！
   $$\Pi_{2,m} = \Pi_{2,p},\; \Pi_{3,m} = \Pi_{3,p},\; \dots \quad \Longrightarrow \quad \boxed{\Pi_{1,m} = \Pi_{1,p}}$$

### 3. 考场经典难题：当 $Re$ 和 $Fr$ 必须同时相等时，为什么会“打架”？
- 比如给一艘轮船做 $1:100$ 的水池缩比模型（既有水面波浪 $\implies$ 要匹配 $Fr$，又有船体摩擦 $\implies$ 要匹配 $Re$）：
  - 匹配 **Froude 数**：$\frac{U_m}{\sqrt{gL_m}} = \frac{U_p}{\sqrt{gL_p}} \implies U_m = U_p \sqrt{L_m/L_p} = \frac{1}{10} U_p$（模型要**变慢** 10 倍！）。
  - 匹配 **Reynolds 数**（同用水，$\nu_m = \nu_p$）：$\frac{U_m L_m}{\nu} = \frac{U_p L_p}{\nu} \implies U_m = U_p (L_p/L_m) = 100 U_p$（模型要**变快** 100 倍！）。
- **结论**：用同一种流体（水）时，**不可能同时满足 $Re$ 和 $Fr$ 相似**！要么换一种运动粘度 $\nu$ 极低的奇异流体（现实中几乎找不到），要么做**不完全相似 (Incomplete Similarity)**：船模实验优先匹配 $Fr$ 测兴波阻力，再用公式单独修正粘性摩擦阻力！

---

## 4. 课件压轴特色案例：水生生物游动标度律 (Aquatic Locomotion, p.6–16)

### 这一节在解决什么酷炫的科学问题？
> **“从几毫米的蝌蚪、鱼苗，到企鹅、鳄鱼，再到 30 米长的蓝鲸，体型跨越 $8$ 个数量级 ($Re \in [10^1, 10^9]$)！它们全都在水里甩尾巴往前游——有没有一条统一的标度律，把‘甩尾巴多快（输入）’和‘能游多快（输出）’连起来？”**

> [!NOTE]
> 这是授课老师 **Prof. Mattia Gazzola** 亲自发表在 *Nature Physics* 封面 (*"Swimming by numbers"*) 的经典研究，占了 Chapter 7 课件的后半本（p.6–16），极有可能作为概念题或标度分析题出现在期末卷里！

![水生生物游动标度律：Re 与 Sw 统一曲线](assets/ch7_03_aquatic_locomotion_scaling.svg)

### 3 步纯靠“标度分析 (Scaling Analysis)”推穿 50 年实验数据！
把游动的鱼抽象成体长 $L$、前进速度 $U$、尾鳍摆幅 $A$、摆尾角频率 $\omega = 2\pi f$ 的薄片。稳态匀速游动时，必然满足 **推力 $\sim$ 阻力 ($\text{Thrust} \sim \text{Drag}$)**：

1. **估算推力 (Thrust)**（p.10）：
   - 尾巴甩动时把一团水（bolus，质量 $\sim \rho L^2$，单位深度）以横向加速度 $\sim A\omega^2$ 往侧后方推，向前推进的投影倾角 $\alpha \sim A/L$：
     $$\text{Thrust} \sim (\rho L^2)\cdot(A\omega^2)\cdot\left(\frac{A}{L}\right) = \rho\omega^2 A^2 L$$
2. **估算阻力 (Drag)** — 分两个雷诺数区间（p.10）：
   - **层流区 ($Re < 10^3\text{–}10^4$，如幼鱼/蝌蚪)**：表面**粘性摩擦阻力 (skin drag)** 主导！套用 Blasius 边界层厚度 $\delta \sim L\,Re^{-1/2}$：
     $$\text{Skin Drag} \sim \mu\frac{U}{\delta}L \sim \rho(\nu L)^{1/2} U^{3/2}$$
   - **湍流区 ($Re > 10^3\text{–}10^4$，如鱼类/企鹅/海豚/蓝鲸)**：**压差阻力 (pressure drag)** 主导！
     $$\text{Pressure Drag} \sim \rho U^2 L$$
3. **令 推力 $\sim$ 阻力，引入“游动数 (Swimming number, $Sw$)”**（p.11）：
   定义输入无量纲数 **$Sw = \dfrac{\omega A L}{\nu}$**（横向雷诺数，纯由生物摆尾输入和水的粘性决定），输出无量纲数是 **$Re = \dfrac{UL}{\nu}$**：
   - **快速层流区 (Fast laminar)**：$\rho\omega^2 A^2 L \sim \rho(\nu L)^{1/2} U^{3/2} \implies \boxed{Re \sim Sw^{4/3}}$
   - **湍流区 (Turbulent)**：$\rho\omega^2 A^2 L \sim \rho U^2 L \implies \boxed{Re \sim Sw}$

### 为什么老师说 $Sw$ 比传统的 Strouhal 数 ($St = \frac{fA}{U}$) 更好？（p.15 必考对比！）
生物学家以前常用 $St = \frac{fA}{U}$（发现动物游动大多落在 $0.2 < St < 0.4$ 几乎是个常数，且层流区 $St \sim Re^{-1/4}$）。但老师指出 $St$ 有 **3 个致命缺点**：
1. **$St$ 把输入 ($f, A$) 和输出 ($U$) 混在一起了**（而 $Sw$ 纯是输入，$Re$ 纯是输出，因果清晰！）；
2. **$St$ 只捕捉了一个长度尺度**（忽略了体长 $L$ 和摆幅 $A$ 的区分）；
3. **$St$ 完全没有包含环境流体的性质 ($\nu$)**（换个更粘的液体，$St$ 看不出来，但 $Sw$ 直接体现！）。

---

## 5. 英文题干高频关键词速查

- *"Buckingham Pi theorem / $k - r$ independent dimensionless groups"* $\to$ 列出 $k$ 个变量、$r$ 个基本量纲，共 $k-r$ 个 $\Pi$ 组
- *"repeating variables (dimensionally independent)"* $\to$ 选 $r$ 个不能自己拼出无量纲数的简单变量（常用 $D, U, \rho$），绝不选因变量
- *"Reynolds / Froude / Euler / Mach / Strouhal / Weber number"* $\to$ 分别对应 惯性/粘性、惯性/重力、压力/惯性、惯性/可压、振荡/惯性、惯性/表面张力
- *"geometric / kinematic / dynamic similarity"* $\to$ 几何等比 $\to$ 流线相似 $\to$ 对应力比值相等 ($\Pi_{i,m} = \Pi_{i,p}$)
- *"model vs. prototype / scale model testing"* $\to$ 先令独立 $\Pi$ 相等算出模型测试条件（如 $U_m$），再由因变量 $\Pi_{1,m} = \Pi_{1,p}$ 反推原型受力/压降
- *"scaling analysis / Swimming number ($Sw = \omega AL/\nu$)"* $\to$ 推力 = 阻力推出层流 $Re \sim Sw^{4/3}$、湍流 $Re \sim Sw$

---

## 6. 本章概念自测（模拟期末非计算题，共 7 题）

1. **核心局限**：用 Buckingham $\Pi$ 定理把圆管压降问题简化成了 $\Pi_1 = \phi(\Pi_2)$ 之后，定理本身能不能告诉你函数 $\phi$ 的具体数学表达式（比如 $\phi(\Pi_2) = 64\Pi_2$）？
<details>
<summary>点击查看解析</summary>

**不能！** Buckingham $\Pi$ 定理只告诉你有哪些独立的无量纲组合、把自变量维度从 $k$ 降到 $k-r$；但具体函数关系 $\phi(\cdot)$ 必须通过**实验测量、数值模拟 (CFD) 或理论求解**（如层流解 N-S 得 $64/Re$）来确定。
</details>

2. **选重复变量排雷**：在一个涉及管径 $D$、管长 $\ell$、流速 $U$、密度 $\rho$、粘度 $\mu$、压降 $\Delta p$ 的问题中（$r=3$），为什么不能选 $\{D, \ell, \rho\}$ 作为 3 个重复变量？
<details>
<summary>点击查看解析</summary>

违反了重复变量的**两条铁律**：
1. **$D$ 和 $\ell$ 不量纲独立**（它们自己就能拼出无量纲数 $D/\ell$）；
2. **没有覆盖全部基本量纲**（$\{D, \ell, \rho\}$ 里完全没有时间量纲 $T$，导致后面永远消不掉速度 $U$ 或粘度 $\mu$ 里的秒 $\text{s}$）。
</details>

3. **力比值速答**：以下场景分别由哪一个无量纲数主导？① 潜艇在水下深处巡航；② 水面快艇兴起大浪；③ 超音速战斗机；④ 喷油嘴液滴雾化。
<details>
<summary>点击查看解析</summary>

- ① 水下深处（无自由液面，粘性摩擦主导）：**雷诺数 ($Re$)**；
- ② 水面兴波（自由液面 + 重力主导）：**弗劳德数 ($Fr$)**；
- ③ 超音速飞行（可压缩性主导）：**马赫数 ($Ma$)**；
- ④ 液滴雾化（表面张力主导）：**韦伯数 ($We$)**。
</details>

4. **相似律应用**：在风洞中用 $1:10$ 缩比汽车模型测阻力，模型和真车都用常压空气（$\rho, \mu$ 相同）。为了实现 $Re$ 动力学相似，风洞风速 $U_m$ 应该是真车速度 $U_p$ 的几倍？此时模型测得的阻力 $\mathcal{D}_m$ 和真车阻力 $\mathcal{D}_p$ 相比怎么样？
<details>
<summary>点击查看解析</summary>

- 由 $Re_m = Re_p \implies U_m L_m = U_p L_p$，尺寸缩小到 $1/10$，风速必须**加大到 $10$ 倍 ($U_m = 10 U_p$)**！
- 阻力系数相同：$C_{D,m} = C_{D,p} \implies \frac{\mathcal{D}_m}{\rho U_m^2 L_m^2} = \frac{\mathcal{D}_p}{\rho U_p^2 L_p^2}$。神奇的是 $U_m L_m = U_p L_p$，所以 **$\mathcal{D}_m = \mathcal{D}_p$（小模型承受的绝对阻力竟然和真车一模一样大！）**
</details>

5. **经典矛盾**：为什么在水池里做缩比轮船模型实验时，如果仍然用水做介质，不可能同时做到 Reynolds 相似和 Froude 相似？
<details>
<summary>点击查看解析</summary>

因为当模型尺寸缩小（$L_m < L_p$）且流体不变（$\nu_m = \nu_p$）时：
- 匹配 **$Fr$** 要求 $U_m \propto \sqrt{L_m}$（模型速度要**变小**）；
- 匹配 **$Re$** 要求 $U_m \propto 1/L_m$（模型速度要**变大**）。
两者对模型速度的要求完全背道而驰，无法同时满足。
</details>

6. **课件特色案例**：在 Prof. Gazzola 的水生生物游动标度分析中，为什么层流区满足 $Re \sim Sw^{4/3}$，而湍流区变成线性关系 $Re \sim Sw$？
<details>
<summary>点击查看解析</summary>

因为两个区间主导的**阻力机制不同**：
- 推力始终是 $\text{Thrust} \sim \rho\omega^2 A^2 L$；
- **层流区**由 Blasius 表面摩擦阻力主导（$\text{Drag} \propto U^{3/2}$），令推力 $=$ 阻力得 $U^{3/2} \propto (\omega A)^2 \implies U \propto (\omega A)^{4/3}$，即 **$Re \sim Sw^{4/3}$**；
- **湍流区**由压差阻力主导（$\text{Drag} \propto U^2$），令推力 $=$ 阻力得 $U^2 \propto (\omega A)^2 \implies U \propto \omega A$，即 **$Re \sim Sw$**。
</details>

7. **课件深度对比**：相比传统的 Strouhal 数 ($St = fA/U$)，为什么说 Swimming number ($Sw = \omega AL/\nu$) 是刻画水生游动更好的无量纲数？
<details>
<summary>点击查看解析</summary>

主要有 3 个优势：
1. **输入输出解耦**：$St$ 把输入 ($f,A$) 和输出 ($U$) 混在了一起，而 $Sw$ 纯代表输入、$Re$ 纯代表输出；
2. **区分两个长度尺度**：$Sw$ 同时保留了摆幅 $A$ 和体长 $L$，而 $St$ 只含一个尺度；
3. **包含环境介质物性**：$Sw$ 显式包含流体运动粘度 $\nu$，能反映不同粘性环境的影响，而 $St$ 看不出环境变化。
</details>
