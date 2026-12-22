# ME 310 · Chapter 5 复习讲义：有限控制体分析 (Finite Control Volume Analysis)

> **对应资料**：`ME 310/01 课件/chapter_05.pdf`（共 26 页；对应作业 HW07 后半 + HW08；*注：`补充讲义/lesson5.pdf` 实为第 2 章静水力学讲义，不属于本章*）。
>
> **阅读方式**：Chapter 5 是整门流体力学的**工程计算大动脉**——把第 4 章的**雷诺输运定理 (Reynolds Transport Theorem, RTT)** 变成四大守恒武器：**质量守恒、线动量守恒、角动量守恒、能量守恒**。每一节都先用大白话讲清**「这一节到底在解决什么工程问题」**，再拆解公式、符号陷阱和课件原题，绝不硬背。

---

## 1. 质量守恒 / 连续性方程：固定、运动与变形控制体 (Conservation of Mass)

### 这一节到底在解决什么问题？
> **“管子变粗变细、气体被压缩、水从三通分流、喷灌机一边转一边喷水、甚至注射器活塞一直在往前推——怎么快速算清‘进来的、出去的、留在里面的’流体到底怎么配平？”**

### 1 句话看懂本质（老师原话，p.2）
把 RTT 里的广延量设为质量（$B = m, b = 1$），因为封闭系统质量守恒 ($\frac{Dm_{\text{sys}}}{Dt} = 0$)，瞬间得到**连续性方程 (Continuity Equation)**：
$$\frac{\partial}{\partial t}\int_{CV}\rho\,d\mathcal{V} + \int_{\partial CV}\rho\,\mathbf{u}\cdot\mathbf{n}\,dA = 0$$
- **大白话翻译（课件 p.2 全大写金句）**：**控制体里质量的变化率 = 进来的质量流量 - 出去的质量流量** (*"What happens in the control volume is equal to what comes in minus what goes out!"*)。就像你的银行账户余额变化 = 收入 - 支出。
- **两层常用简化（p.3）**：
  1. **稳态 (Steady, $\frac{\partial}{\partial t} = 0$)**：无论是否可压缩，永远成立 $\sum \dot{m}_{\text{out}} - \sum \dot{m}_{\text{in}} = 0$；
  2. **稳态 + 不可压缩 ($\rho = \text{const}$)**：$\rho$ 直接约掉，化简为体积流量守恒 $\sum Q_{\text{out}} - \sum Q_{\text{in}} = 0$（例如三通管 $Q_1 = Q_2 + Q_3$）。

### 三种控制体 (CV) 怎么处理？+ 课件 5 个经典例题直觉

| 控制体类型 | 面积分里的速度 | 非稳态项 $\frac{\partial}{\partial t}\int_{CV}\rho\,d\mathcal{V}$ | 课件代表例题与必考坑 |
| :--- | :--- | :--- | :--- |
| **① 固定不变形 CV**<br>(Fixed, non-deforming) | 绝对速度 $\mathbf{u}$ | 稳态时为 $0$ | **可压缩管流 (p.4)**、**除湿机 (p.5)**、**抛物线剖面 (p.6–7)** |
| **② 运动不变形 CV**<br>(Moving, non-deforming) | **相对速度** $\mathbf{w} = \mathbf{u}_{\text{fluid}} - \mathbf{u}_{CV}$ | 稳态时为 $0$ | **旋转喷灌机 (p.8)**：$w = \frac{Q}{2A}$ 与 $\omega, \dot{\omega}$ 无关！ |
| **③ 变形 CV**<br>(Deforming) | **相对表面速度** $\mathbf{w} = \mathbf{u}_{\text{fluid}} - \mathbf{u}_{\partial CV}$ | **绝不能扔！**（体积在变） | **注射器推活塞 (p.9–10)**：$\frac{\partial \ell}{\partial t} = -V_p$（注意负号！） |

#### 课件 5 个神级细节（考试极爱考概念变体！）
1. **可压缩气体定径管流 (p.4)**：哪怕管径 $D$ 处处不变，只要气体压强或温度变了（理想气体 $\rho = \frac{p}{RT}$），**平均流速也会变**！由 $\rho_2 \bar{V}_2 A = \rho_1 \bar{V}_1 A$ 得：
   $$\bar{V}_1 = \left(\frac{p_2}{p_1}\right)\left(\frac{T_1}{T_2}\right)\bar{V}_2$$
   *(老师还教了考场验算大法 "Does it make sense?"：查量纲 $\to$ 查 $p_2/p_1 \uparrow$ 时出口变密，入口必须流得更快 $\to$ 查 $T_1/T_2 \uparrow$ 时入口更稀薄，也必须流得更快。)*
2. **除湿机 Dehumidifier (p.5) — 选 CV 的艺术 + 周期稳态**：
   - 湿空气 $\dot{m}_1$ 进、干空气 $\dot{m}_2$ 出、冷凝水 $\dot{m}_3$ 排走；内部还有冷却盘管 ($\dot{m}_4, \dot{m}_5$) 和旋转风扇。
   - **选 CV 绕开盘管**直接得 $\dot{m}_2 = \dot{m}_1 - \dot{m}_3$（即使把盘管包进去，因为冷却液只过不留 $\dot{m}_4 = \dot{m}_5$，结果完全一样！）。
   - **重要概念**：内部风扇在转，局部流场其实是非稳态的，但因为它是**周期性的 (periodic)**，可以当成**时间平均稳态 (steady on average)** 处理！
3. **非均匀速度剖面 (p.6–7)**：入口均匀流速 $U$，出口为圆管层流抛物线剖面 $u_2(r) = u_{\max}\left[1 - (r/R)^2\right]$。把圆截面切成薄圆环微元 $dA = 2\pi r\,dr$ 积分：
   $$\int_0^R u_{\max}\left[1 - \left(\frac{r}{R}\right)^2\right] 2\pi r\,dr = U \pi R^2 \implies \boxed{u_{\max} = 2U = 2\bar{V}_2}$$
   *(圆管层流的中心最大流速永远是平均流速的 **2 倍**！)*
4. **运动不变形 CV：旋转喷灌机 (p.7–8)**：
   - 想象一个装满空气的球以 $U_{\text{ball}}$ 往前飞，如果你的 CV 跟着球一起飞 ($U_{CV} = U_{\text{ball}}$)，那相对速度 $\mathbf{w} = \mathbf{u}_{\text{fluid}} - \mathbf{u}_{CV} = \mathbf{0}$，**没有任何空气穿过边界**！
   - 所以运动 CV 只需把面积分里的 $\mathbf{u}$ 换成相对速度 $\mathbf{w}$。
   - 对旋转喷灌机，只要进水流量 $Q$ 固定、出口截面积 $A_2 = A_3 = A$，不论喷头是**静止、匀速转动 ($\omega$) 还是加速转动 ($\dot{\omega}$)**，水流离开喷嘴的**相对速度永远是 $w = \frac{Q}{2A}$**，与 $\omega, \dot{\omega}$ **完全无关**！
5. **变形 CV：注射器推活塞 (p.9–10)**：
   - 活塞以 $V_p$ 往前推，针头流出 $Q_2$，活塞缝漏出 $Q_{\text{leak}} = 0.1Q_2$。
   - CV 选在注射器内部液体：随着活塞前进，腔体长度 $\ell$ 在缩短，体积在缩小 $\implies$ 非稳态项为：
     $$\frac{\partial}{\partial t}\int_{CV}\rho\,d\mathcal{V} = \frac{\partial}{\partial t}\left(\rho A_p \ell + \rho\mathcal{V}_{\text{needle}}\right) = \rho A_p \frac{\partial \ell}{\partial t} = -\rho A_p V_p$$
   - 代入连续性方程：$-\rho A_p V_p + \rho Q_2 + \rho Q_{\text{leak}} = 0 \implies V_p = \frac{1.1 Q_2}{A_p}$。（**千万别忘了 $\frac{\partial \ell}{\partial t} = -V_p$ 的负号！**）

---

## 2. 线动量守恒与“双重符号陷阱” (Linear Momentum Balance)

### 这一节到底在解决什么工程问题？
> **“高压水流冲过一个 180° 弯管、或者高速水枪砸在挡板上、或者大坝闸门打开放水——水流对管子/支架/闸门到底产生了多大的冲击推力？得用多粗的螺栓才能把它死死拉住不被冲飞？”**

### 物理本质：牛顿第二定律 + RTT（p.11–12）
消防员拿着高压水枪必须拼命往前顶，因为水被加速往前喷出，根据作用力与反作用力，水会往后猛推水枪！把 RTT 里的广延量设为动量（$B = m\mathbf{u}, b = \mathbf{u}$），并取瞬时与系统重合的 CV ($\sum\mathbf{F}_{\text{sys}} = \sum\mathbf{F}_{CV}$)：
$$\frac{\partial}{\partial t}\int_{CV}\rho\mathbf{u}\,d\mathcal{V} + \int_{\partial CV}\mathbf{u}\,\rho(\mathbf{u}\cdot\mathbf{n})\,dA = \sum \mathbf{F}_{CV}$$

![线动量控制体受力与双重符号陷阱图解](assets/ch5_01_linear_momentum_cv.svg)

> [!CAUTION]
> **全章最容易算错正负号的“双重符号陷阱” (Double Sign Trap)**：
> 看上面公式里的面积分 $\int_{\partial CV} \underbrace{\mathbf{u}}_{\text{矢量分量}}\,\underbrace{\rho(\mathbf{u}\cdot\mathbf{n})\,dA}_{\text{标量质量通量}}$，它包含**两套完全独立的符号规则**，每次列式必须分别检查：
> 1. **速度分量 ($u, v, w$)**：只看**坐标轴正负方向**！顺着坐标轴正方向取 **`+`**，逆着坐标轴正方向取 **`-`**。
> 2. **质量通量 ($\rho(\mathbf{u}\cdot\mathbf{n})\,dA$)**：只看**进出控制体**！**流出 CV** 永远取 **`+ṁ`**，**流入 CV** 永远取 **`-ṁ`**。
>
> **压力外力铁律**：切开流体截面处的压力推力 $pA$ **永远垂直指向 CV 内部**！并且因为均匀大气压包围整个 CV 的净合力为 $0$，**所有压力统一用表压 (gage pressure)** 计算（自由射流暴露在大气中，$p_{\text{gage}} = 0$）。

### 课件 3 个必考经典例题

1. **自由射流偏转 (Flow Deflection / Stationary Vane, p.12–13)**
   - 水平射流 ($U_1, A_1$) 撞上无摩擦固定曲面，被向上偏转 $\theta$ 角。
   - **三步破题**：① 暴露在空气中的自由射流 $p_1 = p_2 = 0$（表压）；② 忽略重力和粘性，由 Bernoulli 得 $U_2 = U_1$，再由连续性得 $A_2 = A_1$；③ 分解速度 ($u_2 = U_1\cos\theta, w_2 = U_1\sin\theta$) 代入线动量：
     $$F_{Ax} = \rho U_1^2 A_1 (\cos\theta - 1) < 0 \text{（支架需向左顶住）}, \qquad F_{Az} = \rho U_1^2 A_1 \sin\theta > 0 \text{（支架需向上托住）}$$

2. **180° U 型弯管 (Elbow Pipe, p.14) — 符号陷阱巅峰（见上图）**
   - 已知定径定速 ($A=\text{const}, U=\text{const}$)，但 $p_1 > p_2$。
   - **老师框出来的思考题 (*"Why $p_1 > p_2$?!"*)**：管径不变故流速不变，但真实流体经过弯管存在**粘性摩擦和局部损失**，机械能损耗只能靠压强下降来买单，所以 $p_1 > p_2$！
   - **$y$ 方向（向右为正）逐项代号**：
     - 入口 (1) 向右进：$v_1 = +U$，流入为 $-\dot{m}$ $\implies -U\dot{m}$；
     - 出口 (2) 向左出：$v_2 = -U$，流出为 $+\dot{m}$ $\implies (-U)(+\dot{m}) = -U\dot{m}$；
     - 切面压力：$p_1 A$ 和 $p_2 A$ **全都是向右推入 CV**，所以右边是 $F_{Ay} + p_1 A + p_2 A$！
     - 最终：$F_{Ay} = -2U\dot{m} - p_1 A - p_2 A$（负号表示锚固螺栓必须**向左**死死拉住弯管！）。

3. **闸门开 vs 关的锚固力对比 (Sluice Gate: Closed vs Open, p.15–16) — 必考反直觉概念题！**
   - **考题**：渠道里有一扇宽为 $b$ 的闸门，上游水深恒为 $H$。问：**闸门关着 (closed) 时，还是打开放水 (open，下游水深 $h < H$) 时，支撑闸门的水平锚固力 $R_x$ 更大？**
   - **推导对比**：
     - **关着 (Closed)**：水静止不动，纯静水压三角形分布 $\implies R_x^{\text{closed}} = \left(\gamma\frac{H}{2}\right)(Hb) = \frac{1}{2}\gamma H^2 b$。
     - **开着 (Open)**：对闸门前后一段水体画 CV，列 $x$ 方向线动量：$u_2\dot{m} - u_1\dot{m} = \frac{1}{2}\gamma H^2 b - R_x^{\text{open}} - F_f - \frac{1}{2}\gamma h^2 b$，移项得：
       $$R_x^{\text{open}} = \underbrace{\frac{1}{2}\gamma H^2 b}_{R_x^{\text{closed}}} - \underbrace{\frac{1}{2}\gamma h^2 b}_{>0} - \underbrace{F_f}_{>0} - \underbrace{\dot{m}(u_2 - u_1)}_{>0\text{（因 }H>h \Rightarrow u_2 > u_1\text{）}}$$
   - **震撼结论**：**$\boxed{R_x^{\text{open}} < R_x^{\text{closed}}}$**（闸门**关着**时受力更大！）。
   - **物理直觉**：打开闸门后，不但下游水压和底面摩擦帮忙往回顶，更重要的是上游的高压有一部分被用来**把水流加速喷出去**了，而不是全都硬顶在闸门板上！

---

## 3. 角动量 / 动量矩守恒：旋转喷灌机与离心风扇 (Moment of Momentum)

### 这一节到底在解决什么工程问题？
> **“草坪上的旋转喷灌机为什么不用插电就能自己狂转？它最快能转多快？一台工业离心风扇或水泵要转起来，电机到底需要输出多大的扭矩 (Torque) 和功率 (Power)？”**

### 1 步推导 + 2 条防坑铁律（p.17）
把线动量方程两边同时左叉乘位置矢量 $\mathbf{r}$（因为力矩 $\mathbf{T} = \mathbf{r}\times\mathbf{F}$），直接得到**角动量守恒方程 (Moment of Momentum Equation)**：
$$\frac{\partial}{\partial t}\int_{CV}(\mathbf{r}\times\mathbf{u})\rho\,d\mathcal{V} + \int_{\partial CV}(\mathbf{r}\times\mathbf{u})\rho(\mathbf{w}\cdot\mathbf{n})\,dA = \sum \mathbf{T}_{CV}$$
轴功率 (Shaft Power) 与扭矩的关系（p.18）：
$$P = T_{\text{shaft}} \cdot \omega, \qquad \text{其中 } \omega = 2\pi\cdot\frac{\text{RPM}}{60} \text{ (rad/s)}$$

![角动量守恒：旋转喷灌机与绝对相对速度合成](assets/ch5_02_moment_of_momentum_sprinkler.svg)

> [!IMPORTANT]
> **做所有旋转机械题的 2 条黄金铁律（老师划线强调，p.19）**：
> 1. **叉乘 $(\mathbf{r}\times\mathbf{u})$ 里的 $\mathbf{u}$ 必须是【绝对速度 (absolute velocity)】**！即 $\mathbf{u}_{\text{abs}} = \mathbf{u}_{\text{blade/nozzle}} + \mathbf{w}_{\text{rel}}$（千万不能直接把相对喷嘴的速度 $\mathbf{w}$ 塞进去！）。
> 2. **只留切向速度分量 $u_\theta$！** 径向速度分量 $\mathbf{u}_r$ 与位置矢量 $\mathbf{r}$ 平行，叉乘 $\mathbf{r}\times\mathbf{u}_r = \mathbf{0}$ 自动消失！

### 两大高频应用一次打通
1. **课件原题：离心风扇功率 (Power of a Fan, p.18–19)**
   - 空气从内半径 $R_1$ **纯径向**进入叶片，从外半径 $R_2$ 离开（叶片高 $h$，出口相对叶片速度 $\mathbf{w}_2$ 与切线夹角 $\theta$，转速 $\omega$）。
   - **入口角动量直接归零**：$\mathbf{u}_1$ 纯径向 $\implies \mathbf{R}_1 \parallel \mathbf{u}_1 \implies \mathbf{R}_1 \times \mathbf{u}_1 = \mathbf{0}$！
   - **出口切向绝对速度**：由连续性得出口径向速度 $w_{2r} = \frac{Q_1}{2\pi R_2 h} \implies w_2 = \frac{w_{2r}}{\sin\theta}$；叶片切向线速度 $U_b = R_2\omega$，故出口绝对切向速度 $= U_b - w_2\cos\theta$。
   - **扭矩与功率**：
     $$T_{\text{fan}} = \dot{m}_1 R_2 (U_b - w_2\cos\theta), \qquad P = T_{\text{fan}}\cdot\omega = \omega\dot{m}_1 R_2 (U_b - w_2\cos\theta)$$

2. **作业/考场常客：旋转喷灌机 (Rotating Lawn Sprinkler，联动 p.8 + p.17)**
   - 水从底部中心轴进入 ($r_1 = 0 \implies$ 入口角动量为 $0$)，从半径 $R$ 的两个对称喷嘴水平向后喷出，相对喷嘴速度 $w = \frac{Q}{2A}$。
   - 喷嘴往前转的速度是 $\omega R$，水往后喷的相对速度是 $w$ $\implies$ 水离开喷嘴的**绝对切向速度** $u_{\theta,\text{abs}} = w - \omega R$（若喷嘴向后偏折 $\theta$ 角则是 $w\cos\theta - \omega R$）。
   - 稳态轴阻力矩：**$T_{\text{shaft}} = \dot{m} R (w - \omega R)$**（$\dot{m} = \rho Q$ 为两臂总质量流量）：
     - **锁死不转 ($\omega = 0$)**：需要最大固定力矩 $T_{\max} = \dot{m} R w$；
     - **无摩擦自由空转 ($T_{\text{shaft}} = 0$)**：水绝对速度降为 $0$，达到最高稳态转速 **$\omega_{\max} = \frac{w}{R}$**！

---

## 4. 能量方程、水泵/水轮机水头与热力学第二定律 (Energy Equation)

### 这一节到底在解决什么工程问题？
> **“Chapter 3 的 Bernoulli 方程要求‘无粘、无泵、无水轮机’，可现实里的管网既有水泵加压、又有水轮机发电，还有躲不掉的管壁摩擦损失！怎么把 Bernoulli 升级成能算真实工程系统的万能能量账本？”**

### 3 步从热力学第一定律升级出“广义 Bernoulli”（p.20–24）
1. **热力学第一定律 + RTT（p.20）**：
   - 单位质量流体总能量 $e = \phi + \frac{u^2}{2} + gz$（*注：本课程课件用 $\phi$ 表示比内能 internal energy，避免与速度 $u$ 混淆*）。
   - 净功率包含**轴功/剪切功** ($\dot{W}_{\text{shaft}}$，如水泵、风扇、水轮机) 和**边界法向压力功** ($\dot{W}_{\text{normal}} = -\int_{\partial CV} p\,\mathbf{u}\cdot\mathbf{n}\,dA$，即把流体推进/挤出控制体做的流动功，p.21)。
2. **把压力功移到左边，得到通用流体能量方程（p.22）**：
   $$\frac{\partial}{\partial t}\int_{CV} e\rho\,d\mathcal{V} + \int_{\partial CV}\left(\phi + \frac{p}{\rho} + \frac{u^2}{2} + gz\right)\rho(\mathbf{u}\cdot\mathbf{n})\,dA = \dot{Q}_{\text{net}} + \dot{W}_{\text{shaft}}$$
   - **符号约定**：$\dot{Q}_{\text{net}}$ 吸热为正；$\dot{W}_{\text{shaft}}$ **外界对流体做功（水泵/风扇）为正**，**流体对外做功（水轮机）为负**！
3. **稳态、不可压缩、一进一出，同除以 $\dot{m}$ — 瞬间看清与 Bernoulli 的关系（p.24）**：
   $$\left(\frac{p_2}{\rho} + \frac{u_2^2}{2} + gz_2\right) = \left(\frac{p_1}{\rho} + \frac{u_1^2}{2} + gz_1\right) - \underbrace{(\phi_2 - \phi_1 - q_{\text{net}})}_{\text{能量损失 LOSSES}} + w_{\text{net}}$$
   - **老师原话金句**：**`ENERGY AT OUTLET = ENERGY AT INLET - LOSSES + WORK`**

![能量方程：水泵增能、摩擦损失与水轮机抽能水头变化图](assets/ch5_03_energy_equation_pump_turbine.svg)

### 工程最常用的“水头形式 (Head Form)”（两边再同除以 $g$）
$$\boxed{\left(\frac{p_1}{\gamma} + \frac{\alpha_1 \bar{V}_1^2}{2g} + z_1\right) + h_p = \left(\frac{p_2}{\gamma} + \frac{\alpha_2 \bar{V}_2^2}{2g} + z_2\right) + h_t + h_L}$$
- **左右位置铁律（绝不记反！）**：
  - **$h_p = \frac{\dot{W}_{\text{pump}}}{\dot{m}g} = \frac{\dot{W}_{\text{pump}}}{\gamma Q}$**（水泵扬程 / pump head）：给流体**充能**，放在**入口左边**；
  - **$h_t = \frac{\dot{W}_{\text{turbine}}}{\dot{m}g} = \frac{\dot{W}_{\text{turbine}}}{\gamma Q}$**（水轮机水头 / turbine head）：从流体**抽能**，放在**出口右边**；
  - **$h_L = \frac{\phi_2 - \phi_1 - q_{\text{net}}}{g}$**（水头损失 / head loss）：粘性摩擦耗散，放在**出口右边**；
  - **$\alpha$（动能修正系数, kinetic energy coefficient）**：均匀流或湍流管流 $\alpha \approx 1$；圆管层流抛物线剖面 $\alpha = 2$。
- **热力学第二定律 (Second Law of Thermodynamics) 的一票否决权**：
  - 在任何真实（不可逆）流动中，**$h_L \ge 0$ 永远成立**！机械能可以通过粘性摩擦耗散成内能（升温 $\phi_2 > \phi_1$）或向外界散热 ($q_{\text{net}} < 0$)，但**绝不可能反过来**让摩擦凭空给流体增加压能！

### 课件 3 个能量方程原题速览
1. **水泵功率 (Pump, p.22–23)**：稳态绝热 ($\dot{Q}=0$)，进出口同高 ($z_1 = z_2$)，已知 $D_1, D_2, Q, p_1, p_2$ 及内能升 $(\phi_2 - \phi_1)$ $\implies$ $\dot{W}_{\text{pump}} = \dot{m}\left[(\phi_2 - \phi_1) + \frac{p_2 - p_1}{\rho} + \frac{u_2^2 - u_1^2}{2}\right]$。
2. **风机反推损失 (Fan, p.25)**：已知输入功率 $\dot{W}_{\text{fan}}$、静压升 $(p_2 - p_1)$ 和管径，直接倒推内部能量损失：$\text{LOSSES} = \frac{\dot{W}_{\text{fan}}}{\dot{m}} - \frac{p_2 - p_1}{\rho} - \frac{u_2^2 - u_1^2}{2}$。
3. **瀑布温升 (Waterfall, p.26)**：稳态绝热 ($\dot{Q}=0$)、无机械功 ($\dot{W}=0$)，上游水面 (1) 与下游水池面 (2) 都是大气压且速度极小 ($u_1 \approx u_2 \approx 0$) $\implies$ 跌落的重力势能全部转化成水的内能升温：
   $$\phi_2 - \phi_1 = g(z_1 - z_2) \implies \Delta T = T_2 - T_1 = \frac{g(z_1 - z_2)}{c}$$
   *(因为水的比热容 $c \approx 4186\text{ J/(kg}\cdot\text{K)}$ 极大，哪怕跌落 $100\text{ m}$，水温也只升高约 $0.23^\circ\text{C}$，非常微小！)*

---

## 5. 英文题干高频关键词速查

- *"steady, incompressible flow"* $\to$ $\frac{\partial}{\partial t} = 0$ 且 $\rho = \text{const}$，连续性方程直接化为 $\sum Q_{\text{out}} = \sum Q_{\text{in}}$
- *"steady on a time-average basis / periodic"* $\to$ 虽然内部有风扇/叶轮在转，但周期平均后 $\frac{\partial}{\partial t} = 0$（如除湿机、离心风扇）
- *"deforming control volume / moving boundary"* $\to$ 必须保留 $\frac{\partial}{\partial t}\int_{CV}\rho\,d\mathcal{V}$，且注意体积缩短时导数为负（如注射器）
- *"anchoring force / force required to hold the bend in place"* $\to$ 画 CV 切开管口，列**线动量方程**；切面压力 $pA$ 指向 CV 内部，统一用**表压 (gage pressure)**
- *"free jet / discharged to atmosphere"* $\to$ 射流暴露在大气中，$p_{\text{gage}} = 0$，忽略粘性与重力时 Bernoulli 给出射流速率不变
- *"shaft torque / power required to run the fan / rotating sprinkler"* $\to$ 列**角动量方程**，$(\mathbf{r}\times\mathbf{u})$ 必须用**绝对速度**且只留切向分量，$P = T\cdot\omega$
- *"adiabatic / head loss / pump head ($h_p$) / turbine head ($h_t$)"* $\to$ 绝热即 $\dot{Q}_{\text{net}} = 0$；水头形式左边加 $h_p$，右边加 $h_t + h_L$，热力学第二定律保证 $h_L \ge 0$

---

## 6. 本章概念自测（模拟期末非计算题，共 8 题）

1. **概念判断**：在一个直径恒定 ($D = \text{const}$) 的直管中发生稳态流动，是不是一定有入口平均流速 $\bar{V}_1$ 等于出口平均流速 $\bar{V}_2$？
<details>
<summary>点击查看解析</summary>

**不一定！** 只有在**不可压缩 ($\rho = \text{const}$)** 时才有 $\bar{V}_1 = \bar{V}_2$。如果是**可压缩气体**（见课件 p.4），只要压强或温度变化导致密度 $\rho = p/(RT)$ 变化，稳态质量守恒只保证 $\rho_1 \bar{V}_1 = \rho_2 \bar{V}_2$，流速仍会改变。
</details>

2. **反直觉判断**：对称双臂旋转喷灌机进水流量 $Q$ 恒定。当喷头从“用手按住不动 ($\omega = 0$)”松手变成“高速匀速旋转 ($\omega > 0$)”，甚至正在“加速旋转 ($\dot{\omega} > 0$)”时，水流离开喷嘴的**相对喷嘴速度 $w$** 会变大、变小还是不变？
<details>
<summary>点击查看解析</summary>

**完全不变！** 选跟着喷头一起转的不变形控制体，稳态质量守恒只与穿过喷嘴出口的相对速度 $w$ 有关，永远满足 $w = \frac{Q}{2A}$，与喷头的转速 $\omega$ 或角加速度 $\dot{\omega}$ 无关（课件 p.8）。*(注意：变的是水流相对地面的**绝对速度** $u_{\text{abs}} = w - \omega R$！)*
</details>

3. **高频易错**：在线动量方程的通量项 $\int_{\partial CV} v\,\rho(\mathbf{u}\cdot\mathbf{n})\,dA$ 中，如果有一股流体在出口处沿着 $-y$ 方向**流出**控制体，那么这一项最终贡献的正负号是什么？为什么？
<details>
<summary>点击查看解析</summary>

最终是**负号 (`-`)**！
- 速度分量 $v$ 沿 $-y$ 方向 $\implies$ 取负 (`-U`)；
- 流体是**流出**控制体 $\implies$ 质量通量 $\rho(\mathbf{u}\cdot\mathbf{n})\,dA$ 取正 (`+ṁ`)；
- 两者相乘：$(-U)(+\dot{m}) = -U\dot{m}$。这就是“双重符号陷阱”！
</details>

4. **课件原问**：180° 等径 U 型弯管中，稳态不可压缩流体的平均流速 $U$ 在入口和出口完全相等，为什么课件上还专门写着 $p_1 > p_2$？
<details>
<summary>点击查看解析</summary>

因为真实流体流过弯管时存在**粘性摩擦与局部水头损失 ($h_L > 0$)**。由于管径不变（动能项相等）且同高程（势能项相等），根据能量方程，不可逆损失只能由压强下降来支付，因此必然有 $p_1 > p_2$。
</details>

5. **经典概念大题**：渠道里的平板闸门，上游水深 $H$ 保持不变。问：闸门**完全关闭**时，还是**稍微打开放水**（下游水深 $h < H$）时，支撑闸门所需的水平锚固力 $R_x$ 更大？请简述物理原因。
<details>
<summary>点击查看解析</summary>

**闸门完全关闭时受力更大 ($R_x^{\text{closed}} > R_x^{\text{open}}$)**。
由线动量方程可得 $R_x^{\text{open}} = R_x^{\text{closed}} - \frac{1}{2}\gamma h^2 b - F_f - \dot{m}(u_2 - u_1)$。打开后，不仅下游静水压和渠道底面摩擦帮忙抵消了一部分推力，更重要的是上游水压要分出一部分来**加速水流** ($u_2 > u_1$)，从而减轻了作用在闸门板上的净推力。
</details>

6. **角动量防坑**：在离心风扇或水泵的角动量分析中，(a) 如果入口流体是纯径向进入叶轮的，入口项对扭矩的贡献是多少？(b) 出口项 $(\mathbf{r}_2 \times \mathbf{u}_2)$ 中的 $\mathbf{u}_2$ 应该用相对叶片的速度 $\mathbf{w}_2$ 还是绝对速度？
<details>
<summary>点击查看解析</summary>

(a) **贡献为 0**！因为纯径向速度 $\mathbf{u}_1$ 与位置矢量 $\mathbf{r}_1$ 平行，叉乘 $\mathbf{r}_1 \times \mathbf{u}_1 = \mathbf{0}$。
(b) 必须用**绝对速度** ($\mathbf{u}_2 = \mathbf{u}_{\text{blade}} + \mathbf{w}_2$)，且叉乘后只保留其**切向分量**。
</details>

7. **水头方程左右位置**：在写管网水头形式能量方程时，水泵水头 $h_p$、水轮机水头 $h_t$ 和水头损失 $h_L$ 分别应该加在“上游入口侧 (1)”还是“下游出口侧 (2)”？若计算结果算出 $h_L < 0$ 说明什么？
<details>
<summary>点击查看解析</summary>

- **$h_p$ 加在入口侧 (1)**（给流体输入能量）；**$h_t$ 和 $h_L$ 加在出口侧 (2)**（被抽走或耗散的能量）。
- 如果算出 $h_L < 0$，说明**违反了热力学第二定律**（实际流动不可逆，水头损失必 $\ge 0$），通常意味着流向假设反了或代数符号写错了！
</details>

8. **能量转化直觉**：一个绝热的大瀑布从高度 $H$ 跌落到下游平静水池中（上下水面压强均为大气压、流速均近似为 $0$）。跌落损失的机械能去哪了？为什么下游水温几乎感觉不到变热？
<details>
<summary>点击查看解析</summary>

跌落的重力势能通过剧烈湍流耗散，**全部转化成了水的内能 ($\phi_2 - \phi_1 = gH$)**，导致水温升高 $\Delta T = gH/c$。但由于水的比热容 $c$ 极大，即使百米瀑布也只升温约 $0.2^\circ\text{C}$，人手几乎感觉不到。
</details>
