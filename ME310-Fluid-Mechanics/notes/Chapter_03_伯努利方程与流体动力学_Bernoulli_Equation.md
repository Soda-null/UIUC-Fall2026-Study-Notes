# ME 310 · Chapter 3 复习讲义：伯努利方程与流体动力学 (The Bernoulli Equation)

> **对应资料**：`ME 310/01 课件/chapter_03.pdf`（共 24 页，对应 HW04 末尾 + HW05）。
>
> **阅读方式**：每一节都先用大白话讲清**「这一节到底在解决什么物理/工程问题」**，再自然引出公式、老师强调的适用条件与考场陷阱，绝不硬背。

---

## 1. 流线 (Streamlines) 与理想流体 (Ideal Fluid)（p.2–3）

### 这一节在解决什么问题？
> **“Chapter 2 里水是静止不动的；现在水终于动起来了！可流场里到处都是看不见的速度箭头，怎么把它画出来？又该先做哪些物理简化，才能写出第一条管用的运动方程？”**

### 2 个基础概念一次打通

1. **流线 (Streamline)** —— 给流场拍一张“瞬时风向标连线图”：
   - 定义：在**任意时刻**，处处与速度场 $\mathbf{u}(\mathbf{x}, t) = [u, v, w]$ **相切 (tangent)** 的曲线（用弧长 $s$ 参数化）：
     $$\frac{dx}{ds} = u, \qquad \frac{dy}{ds} = v, \qquad \frac{dz}{ds} = w \qquad \left(\text{即 }\frac{dx}{u} = \frac{dy}{v} = \frac{dz}{w}\right)$$
   - **稳态流动 (Steady flow, $\frac{\partial \mathbf{u}}{\partial t} = 0$) 的福利**：
     - 流线**不随时间变化**；
     - 站在某条流线上的流体质点，**永远会沿着这条流线走**（它可以加速或减速，但绝不会跑到别的流线上去）。

2. **理想流体 (Ideal Fluid) vs 静力学 (Hydrostatics) —— 老师专门对比的考点（p.3）**：
   - 在 **Chapter 2 流体静力学**里，我们其实允许流体是**真实粘性流体 ($\mu \neq 0$)**；剪应力 $\tau = 0$ 仅仅是因为流体质点之间**没有相对运动**。
   - 现在流体动起来了！为了先把主干规律抓出来，本章先考虑**理想流体 (Ideal Fluid)**（现实中并不存在，但在远离壁面的大量工程流动中极其好用）：
     - **不可压缩 (Incompressible)**：$\rho = \text{const}$；
     - **无粘 (Inviscid)**：$\mu = 0$（等价于 $\nu = 0$）。
   - **关键区别**：对于理想流体，**即使流体质点之间存在剧烈相对运动，剪应力 $\tau$ 也永远是 $0$**！所以流体内**只存在法向应力——也就是压强 $p$**。

---

## 2. 伯努利方程 (Bernoulli Equation) 的推导与四大限制（p.4–6）

### 这一节在解决什么问题？
> **“一滴水在管道里或者绕着机翼流动时，它的压强、流速和高度之间到底遵循什么‘能量交换账本’？”**

### 老师讲的两种推导（为什么必须“沿流线”？）

1. **优雅推导：从 Navier-Stokes 方程出发（p.4–5）**
   - 写下 N-S 方程，套上 **稳态 ($\frac{\partial \mathbf{u}}{\partial t} = 0$)** + **理想流体 ($\nu = 0, \rho = \text{const}$)**，再把保守重力写成势能梯度 $\mathbf{g} = -\nabla(gz)$：
     $$(\mathbf{u}\cdot\nabla)\mathbf{u} = -\nabla\left(\frac{p}{\rho} + gz\right)$$
   - 用矢量恒等式拆开左边：$(\mathbf{u}\cdot\nabla)\mathbf{u} = (\nabla\times\mathbf{u})\times\mathbf{u} + \nabla\left(\frac{1}{2}u^2\right)$，移项得：
     $$(\nabla\times\mathbf{u})\times\mathbf{u} = -\nabla\left(\frac{p}{\rho} + \frac{u^2}{2} + gz\right)$$
   - **点睛一笔**：左边那个 $(\nabla\times\mathbf{u})\times\mathbf{u}$ 很讨厌，怎么把它干掉？利用混合积性质 $\mathbf{a}\cdot[(\nabla\times\mathbf{u})\times\mathbf{u}] = (\nabla\times\mathbf{u})\cdot(\mathbf{a}\times\mathbf{u})$——只要选一个**平行于速度 $\mathbf{u}$** 的方向（也就是**沿着流线**！）去点乘两边，右边叉乘归零，左边立刻变成 $0$！
   - 结论：**沿着流线 (along a streamline)**，括号里的总和导数为 $0$，即：
     $$\boxed{p + \frac{1}{2}\rho u^2 + \gamma z = \text{const} \qquad (\text{along a streamline})}$$
     *(注：$\gamma = \rho g$ 是重度 specific weight；课件 p.5 手写框内漏乘了一个 $\rho$，实际三项量纲均为压强 $\text{Pa}$！)*

2. **微元受力平衡推导（p.6）**
   - 沿流线切向 $\mathbf{s}$ 取一小块流体微元，列牛顿第二定律 $\sum F_s = m a_s$。
   - 利用几何关系 $\sin\theta = \frac{dz}{ds}$ 与链式法则 $a_s = \frac{du}{dt} = \frac{du}{ds}\frac{ds}{dt} = u\frac{du}{ds} = \frac{1}{2}\frac{d(u^2)}{ds}$，沿流线积分同样直接得到伯努利方程！

> [!IMPORTANT]
> **伯努利方程的四大适用条件 / 限制 (Limitations of Bernoulli Equation，必考简答！)**：
> 1. **稳态流 (Steady flow)**：$\frac{\partial \mathbf{u}}{\partial t} = 0$；
> 2. **不可压缩 (Incompressible)**：$\rho = \text{const}$；
> 3. **无粘 (Inviscid)**：$\mu = 0$（无摩擦能量损失、不能跨过强粘性边界层或剧烈涡流区）；
> 4. **沿同一条流线 (Along a streamline)**（除非流动还是无旋的 irrotational，否则不同流线的常数可以不同）；
> - *补充工程红线*：两点之间**不能有泵 (pump) 或涡轮 (turbine)** 额外加减能量，也**不能发生剧烈相变/空化 (cavitation)**。

---

## 3. 跨越流线压强怎么变？弯曲流线的法向压强梯度（p.7–8, p.12）

### 这一节在解决什么问题？
> **“伯努利方程只能‘顺着’流线用。可如果水流正在拐弯（比如弯管、龙卷风、机翼曲面），我想知道‘垂直于’流线方向——弯道外侧和内侧的压强谁更大，该怎么算？”**

### 物理直觉：谁给水流提供“转弯向心力”？
- 你开车左转弯时，整个人会被“甩”向右侧车门——其实是因为你需要一个**指向弯道圆心**的向心力，车门必须用力把你往里推！
- 流体拐弯一模一样：质点沿着曲率半径为 $r$ 的弯曲流线运动时，需要指向曲率中心（内法向 $\mathbf{n}$）的**向心加速度 (centripetal acceleration)** $a_c = \frac{u^2}{r}$。
- 无粘流体里只有压强能施力，所以必然是**弯道外侧压强更高、内侧压强更低**，靠外高压往里推来提供向心力！

![跨越流线的压强变化：弯曲流线离心效应与平直流线静水退化](assets/ch3_01_streamline_normal_pressure.svg)

### 核心公式与 2 个必考推论
在柱坐标径向写无粘稳态 N-S 方程（因为速度始终切于流线，故 $u_r = 0, u_\theta = u$），投影到**指向曲率中心的法向 $\mathbf{n}$** 上：
$$\frac{u^2}{r} = -\frac{1}{\rho}\frac{\partial p}{\partial n} - \frac{\partial (gz)}{\partial n}$$
沿法向微小段 $dn$ 积分，得到**跨越流线 (across streamlines)** 的压强方程：
$$\boxed{p + \gamma z + \rho\int \frac{u^2}{r}\,dn = \text{const} \qquad (\text{across streamlines})}$$

1. **推论 1（忽略高差时）**：离曲率中心越远 ($r \uparrow$)，压强越高 ($p \uparrow$)。
2. **推论 2（极重要特例：平直流线 $r \to \infty$）**：
   - 当流线是直的，曲率半径 $r \to \infty \implies \int \frac{u^2}{r}\,dn = 0$；
   - 方程瞬间退化为 **$p + \gamma z = \text{const}$（即 $\Delta p = \gamma h$）**！
   - **工程意义巨大**：只要流线是直的、平行的，哪怕流体在高速奔跑，**垂直于流动方向上的压强分布仍然完全遵守静水压强规律**！这就是后面测压管能直接测管内静压、自由射流内部压强等于大气压的根本依据。

### 课件经典例题：竖直 2D 弯管底部（p.12）
- 水在曲率内半径 $R_1$、管径 $D$ 的竖直弯管底部以均匀速度 $V$ 水平向右流过。底部点 (1) 在最外侧，向上沿内法向 $n$ 依次为管中心 (2) 和内壁 (3)。
- 关键几何代换：随着 $n$ 往上（朝向圆心）增加，曲率半径减小：$r = (R_1 + D) - n$。
- 代入跨流线方程积分（注意负号与对数积分 $\int_0^{n_2} \frac{1}{a-n}\,dn = \ln\frac{a}{a-n_2}$）：
  $$p_2 = p_1 - \gamma\frac{D}{2} - \rho V^2 \ln\left(\frac{R_1 + D}{R_1 + D - n_2}\right)$$
- **直觉校验**：从 (1) 往上走到 (2)、(3)，既变高了（重力减压 $-\gamma z$）又靠近圆心了（离心减压 $-\rho V^2 \ln(\cdot)$），两项同号叠加，所以必有 **$p_1 > p_2 > p_3$**！

---

## 4. 四种压强与皮托管测速 (Static, Stagnation, Dynamic, Total & Pitot Tube)（p.9–11）

### 这一节在解决什么问题？
> **“飞机的空速表怎么知道自己飞多快？实验室怎么测水管里的流速？为什么把一根弯管迎着风插进去，液柱就会飙得比直管更高？”**

### 拆解伯努利方程里的四种“压强”（每一项量纲都是 Pa）
$$p + \frac{1}{2}\rho u^2 + \gamma z = \text{const}$$
1. **静压 (Static pressure, $p$)**：如果你跟着流体一起漂流（或者在不打扰流动的情况下贴壁开小孔）测到的压强。
2. **动压 (Dynamic pressure, $\frac{1}{2}\rho u^2$)**：单位体积的流体动能。
3. **静水压 (Hydrostatic pressure, $\gamma z$)**：高度带来的重力势能项。
4. **驻点压强 (Stagnation pressure, $p_{\text{stag}} = p + \frac{1}{2}\rho u^2$)**：当流体一头撞到物体最前端的**驻点 (stagnation point)** 完全刹停 ($u = 0$) 时，所有动能全部转化成压强（忽略高差时）。
5. **总压 (Total pressure, $p + \frac{1}{2}\rho u^2 + \gamma z$)**：三项总和，沿流线守恒。

![皮托管测速原理与大水箱自由射流及缩脉](assets/ch3_02_pitot_and_free_jet.svg)

### 测速神器：测压管 + 皮托管（p.10–11）
- **测压管 (Piezometric tube)**：垂直平齐插在直管壁面，不挡水流。因为直管流线平直 ($r\to\infty$)，从液面 (0) 跨流线到管壁 (3) 再到管内点 (1) 均满足静水关系：$p_3 = \gamma h_1$，且 $h_2 \ll D \implies p_1 \approx p_3$（测的是**静压**）。
- **皮托管 (Pitot tube)**：弯头正对来流，管口点 (2) 是**驻点 ($V_2 = 0$)**！沿流线 (1)$\to$(2) 用伯努利：
  $$p_2 = p_1 + \frac{1}{2}\rho V^2 = \gamma H$$
- **两者一减，静压抵消，直接读出流速**：
  $$\boxed{V = \sqrt{\frac{2(p_{\text{stag}} - p_{\text{stat}})}{\rho}} = \sqrt{2g(H - h_1)}}$$
- **气体测速实操（p.11 航空皮托静压管例题）**：
  - 测空气流速时，因为气体密度 $\rho$ 极小，管路里的高度差项 **$\gamma z$ 直接忽略不计**！
  - 所以接在侧面静压孔 (1) 的表读数 $p_4 = p_1 = p$，接在前端驻点孔 (2) 的表读数 $p_3 = p_2 = p + \frac{1}{2}\rho V^2$；
  - 直接得 $V = \sqrt{\frac{2(p_3 - p_4)}{\rho}}$（注意必定有 $p_3 > p_4$，根号里才能开方！）。

---

## 5. 自由射流 (Free Jets)、缩脉 (Vena Contracta) 与 虹吸空化 (Siphon & Cavitation)（p.13–14, p.18–19）

### 这一节在解决什么问题？
> **“大水箱底下捅个洞，水喷出来有多快？用一根软管把高处水箱的水翻过墙虹吸出来，管子最高能拱多高才不会断流？”**

### 1. 自由射流 (Free Jet, p.13–14)
- 大水箱（水面高度 $h \gg$ 孔径 $d$）$\implies$ 水面下降极慢，近似为无限大水库 ($V_0 \approx 0$)，且敞口接触大气 ($p_0 = 0$ 表压)。
- **高频概念追问**：为什么喷口正中心点 (2) 的压强 $p_2$ 也是 $0$（大气压）？
  - **严格理由（跨越流线方程）**：喷口处流线已经拉直 ($r \to \infty$)，且孔径极小 ($h \gg d$)，从射流外表面（大气压）垂直跨到中心点 (2) 既无离心压差又无明显高差 $\implies p_2 = p_{\text{atm}} = 0$！
- 沿流线 (0)$\to$(2) 用伯努利，即得著名的**托里拆利流速**：
  $$V_2 = \sqrt{2gh}$$
- **射流继续自由下落 $H$（p.14）**：完全不需要算中间出口点 (1)！直接把流线从水面 (0) 连到下方落点 (2)（空气中射流依然 $p_2 = 0$），一步得出 $V_2 = \sqrt{2g(h+H)}$！
- **缩脉效应 (Vena Contracta, p.14)**：如果孔口边缘是尖锐的（非圆滑喷嘴），靠近管壁的流体惯性太大、来不及 90° 急转弯，导致射流离开孔口后继续向内收缩，最小直径 $d_1 < d_0$。工程上用经验**收缩系数** $C = \frac{A_1}{A_0}$ 修正流量面积。

### 2. 虹吸管与空化极限 (Siphon & Cavitation, p.18–19) —— 期末大题常客！
- 一根细软管把水箱（液面高 $h_1$）里的水先向上拱到最高点 (2)（高度 $H$），再向下排到地面下方 $h_3$ 处的出口 (3)。
- **反直觉第一问：出口流速 $U_3$ 是多少？**
  - 直接从液面 (1) 到自由射流出口 (3) 列伯努利：$U_3 = \sqrt{2g(h_1 + h_3)}$ —— **居然和最高点高度 $H$ 完全无关！**
- **反直觉反转：既然无关，那我能不能把管子拱到 100 米高？**
  - **绝对不行！** 伯努利方程“与路径无关”的前提是**沿途没有发生剧烈相变**！
  - 水爬到最高点 (2) 时，位置水头最高，压强降到最低（必然是**负表压 $p_2 < 0$**）。
  - 一旦压强低到水的**饱和蒸汽压 (vapor pressure, $p_{\text{vap}}$)** 以下（即 $p_2 < p_{\text{vap}}$），水在常温下就会**沸腾汽化——发生空化 (Cavitation)**！大量气泡聚集在管顶，把虹吸彻底截断！
  - 沿流线 (1)$\to$(2) 列伯努利，要求 $p_2 \ge p_{\text{vap}}$ 且速度平方非负，得最大允许拱起高度：
    $$\boxed{H \le h_1 - \frac{p_{\text{vap, gage}}}{\gamma}}$$
  - **物理校验**（$p_{\text{vap, gage}} < 0$）：蒸汽压越低（比如冷水比热水蒸汽压低），$-\frac{p_{\text{vap, gage}}}{\gamma}$ 越大，允许虹吸爬得越高！

---

## 6. 受限流动、连续性方程与流量测量 (Confined Flows, Continuity & Venturi)（p.15–17, p.20–21）

### 这一节在解决什么问题？
> **“流体被关在管道里（受限流动），管子变粗变细或者分叉时，流量和压强怎么联动？怎么造一个流量计来测每秒流过多少水？”**

### 流量定义与连续性方程（p.15–16）
- **体积流量 (Volume flow rate)**：$Q = \int_A U\,dA = UA\ [\text{m}^3/\text{s}]$（速度均匀时）。
- **质量流量 (Mass flow rate)**：$\dot{m} = \int_A \rho U\,dA = \rho UA\ [\text{kg}/\text{s}]$。
- 质量守恒（进来多少出去多少）：$\dot{m}_1 = \dot{m}_2 \implies \rho_1 U_1 A_1 = \rho_2 U_2 A_2$。
- **不可压缩流 ($\rho = \text{const}$) 连续性方程**：
  $$\boxed{U_1 A_1 = U_2 A_2 \qquad \text{即} \qquad Q_1 = Q_2}$$
- **分叉管道 (Branching pipes, p.20–21)**：总管 (1) 分成 (2)、(3)、(4) 三条支管时，**每条支路各自沿流线用伯努利**（(1)$\to$(2)，(1)$\to$(3)），最后用体积守恒 **$Q_1 = Q_2 + Q_3 + Q_4$** 求解未知支路流量。

### 经典流量计：文丘里管 (Venturi Meter, p.16–17)
- **原理**：在水平管道里人为做一段**圆滑平顺的缩颈 (smooth neck，保证无能量损失)**，截面从宽口 $A_1$ 收窄到喉部 $A_2$。
- 流体被挤进窄口 $\implies$ 流速飙升 ($U_2 > U_1$) $\implies$ 根据伯努利，喉部静压必然骤降 ($p_2 < p_1$)！
- 联立 $p_1 + \frac{1}{2}\rho U_1^2 = p_2 + \frac{1}{2}\rho U_2^2$ 与 $U_1 = Q/A_1, U_2 = Q/A_2$，消去流速直接用压差 $\Delta p = p_1 - p_2$ 算流量：
  $$\boxed{Q = A_2 \sqrt{\frac{2(p_1 - p_2)}{\rho\left(1 - \frac{A_2^2}{A_1^2}\right)}}}$$

---

## 7. 能量线 (EL) 与水力坡度线 (HGL) — 把能量“画”在管线上（p.22–24）

### 这一节在解决什么问题？
> **“面对一条又拐弯、又变粗变细、又上坡下坡的长管道，工程师能不能不靠死算，直接画两条线就一眼看出哪段流速最快、哪段压强最低、哪段会出现负压？”**

### 几何化视角：把伯努利方程除以 $\gamma$，全变成“水头高度 (Heads)”！
$$\underbrace{\frac{p}{\gamma}}_{\text{压强水头 pressure head}} + \underbrace{\frac{U^2}{2g}}_{\text{速度水头 velocity head}} + \underbrace{z}_{\text{位置水头 elevation head}} = H \text{ (总水头 total head)}$$
每一项的量纲都是**长度 (m)**，于是可以直接画在管道剖面图上方！

![能量线 EL 与水力坡度线 HGL 读图铁律](assets/ch3_03_el_and_hgl.svg)

### 两条线的定义与物理测量（p.22, p.24）
1. **能量线 (Energy Line, EL)**：
   - 高度 $= \frac{p}{\gamma} + \frac{U^2}{2g} + z = H$（三项水头总和）。
   - 理想无粘、无泵/涡轮流动中，**EL 是一条绝对水平的直线**！
   - **怎么实测 EL？** 沿管道插一排 **皮托管 (Pitot tubes)**，所有皮托管里的自由液面连成的线就是 **EL**！
2. **水力坡度线 (Hydraulic Grade Line, HGL)**：
   - 高度 $= \frac{p}{\gamma} + z = H - \frac{U^2}{2g}$（**不是常数！NOT CONSTANT!**）。
   - HGL 永远在 EL 下方，**EL 与 HGL 之间的垂直距离恰好等于速度水头 $\frac{U^2}{2g}$**。
   - **怎么实测 HGL？** 沿管道插一排 **测压管 (Piezometric tubes)**，所有测压管里的自由液面连成的线就是 **HGL**！

> [!WARNING]
> **考场读图三大铁律（p.23 经典例题，极爱考画图与简答！）**：
> 1. **管径决定 HGL 的高低**：管子变细 $\implies$ 流速变快 $\implies \frac{U^2}{2g}$ 变大 $\implies$ **HGL 往下掉**；管子变粗 $\implies$ 流速变慢 $\implies$ **HGL 往上贴近 EL**；大水箱静止液面处 $U=0 \implies$ **HGL 与 EL 重合**。
> 2. **负压警报线**：HGL 与管道中心线的垂直距离就是 $\frac{p}{\gamma}$。如果 **HGL 掉到了管道下方**（即管道中心线高出 HGL），说明 $\frac{U^2}{2g} + z > H \implies \mathbf{p < 0}$（负表压 / 真空区，极易触发空化！）。
> 3. **自由射流出口**：出口处 $p = 0$（表压），所以 **HGL 必须精准穿过自由射流的中心线**（高度 $= z$）。

---

## 8. 英文题干高频关键词速查

- *"steady, incompressible, inviscid flow along a streamline"* $\to$ 伯努利方程的四大标准前提
- *"pressure variation across streamlines / curved bend"* $\to$ 用法向方程 $p + \gamma z + \rho\int\frac{u^2}{r}\,dn = \text{const}$，外侧高压、内侧低压；平直流线 ($r\to\infty$) 退化为静水压强
- *"stagnation point / Pitot-static tube / piezometric tube"* $\to$ 驻点 $V=0$，动压转化为压差 $V = \sqrt{2(p_{\text{stag}}-p_{\text{stat}})/\rho}$；气体忽略 $\gamma z$
- *"free jet / large tank ($h \gg d$) / vena contracta"* $\to$ 水面 $V_0 \approx 0$，出口 $p = p_{\text{atm}} = 0$，尖锐孔口有缩脉 $C = A_1/A_0$
- *"siphon / vapor pressure / cavitation"* $\to$ 出口流速与拱高 $H$ 无关，但最高点压强必须满足 $p_2 \ge p_{\text{vap}}$ 防止沸腾断流
- *"Venturi meter / smooth neck"* $\to$ 联立伯努利与连续性方程 $Q = A_1 U_1 = A_2 U_2$，由压差 $\Delta p$ 测流量
- *"Energy Line (EL) / Hydraulic Grade Line (HGL)"* $\to$ 理想流 EL 水平（Pitot 管液面），HGL 在下方 $\frac{U^2}{2g}$ 处（测压管液面）；HGL 低于管道代表负压 ($p<0$)

---

## 9. 本章概念自测（模拟期末非计算题，共 7 题）

1. **概念辨析**：Chapter 2 的流体静力学和 Chapter 3 的理想流动中，剪应力 $\tau$ 都等于 $0$。这两者导致 $\tau = 0$ 的物理原因一样吗？
<details>
<summary>点击查看解析</summary>

**不一样！**
- **流体静力学**：允许是真实粘性流体 ($\mu \neq 0$)，$\tau = 0$ 是因为流体质点之间**没有相对运动**（速度梯度为 $0$）。
- **理想流动**：强行假设流体**无粘 ($\mu = 0$)**，所以**即使流体之间存在剧烈相对运动**，$\tau$ 也永远为 $0$。
</details>

2. **推导直觉**：在从 Navier-Stokes 方程优雅推导伯努利方程的过程中，为什么最后结论强调必须“**沿着同一条流线 (along a streamline)**”才成立？
<details>
<summary>点击查看解析</summary>

无粘稳态 N-S 方程化简后左边剩下一个 $(\nabla\times\mathbf{u})\times\mathbf{u}$ 项。为了把这项消成 $0$，我们用速度矢量 $\mathbf{u}$ 去点乘方程两边（因为 $\mathbf{u}$ 垂直于 $(\nabla\times\mathbf{u})\times\mathbf{u}$），而 $\mathbf{u}$ 处处相切于流线，所以点乘后的梯度为 $0$ 只能保证总量**沿着流线方向**保持常数。
</details>

3. **物理机制**：水流高速流过一个水平弯管时，弯管**外壁**和**内壁**哪一侧的压强更高？如果水流流过一段平直水平管，垂直于流动方向的压强又服从什么规律？
<details>
<summary>点击查看解析</summary>

- 水平弯管：**外壁压强更高**（离曲率中心越远 $r\uparrow \implies p\uparrow$），因为需要外壁高压往里推，给转弯的水流提供指向圆心的向心加速度 $a_c = u^2/r$。
- 平直管：曲率半径 $r \to \infty$，离心项归零，垂直于流线方向退化为**静水压强分布** ($p + \gamma z = \text{const}$)。
</details>

4. **常见陷阱**：大水箱侧壁小孔喷出一股水平自由射流，为什么我们说喷口**正中心**（还没完全暴露在空气里）的压强也等于大气压 $p_{\text{atm}}$？
<details>
<summary>点击查看解析</summary>

依据**跨越流线压强方程**！在出口处流线已经基本平直 ($r\to\infty$)，且孔径极小 ($h \gg d$)，从射流外边缘（直接接触大气，压强为 $p_{\text{atm}}$）垂直跨到射流中心既没有离心压差、高差也可忽略，所以整个射流截面的压强都等于 $p_{\text{atm}}$（表压为 $0$）。
</details>

5. **反直觉高频题**：理想无粘虹吸管的出口流速 $U_3 = \sqrt{2g(h_1+h_3)}$ 与管顶拱起高度 $H$ 无关。那为什么现实中虹吸管不能无限抬高？如果把冷水换成较热的水，最大允许拱高 $H_{\max}$ 会变大还是变小？
<details>
<summary>点击查看解析</summary>

- 因为管顶 (2) 是压强最低的负压区，若 $H$ 过高会导致 $p_2$ 跌破水的**饱和蒸汽压 $p_{\text{vap}}$**，引发**空化/沸腾 (cavitation)**，气泡会截断水流。
- 换成**热水**后，水的饱和蒸汽压 $p_{\text{vap}}$ **升高**（负表压绝对值变小），更容易沸腾，因此最大允许拱高 $H_{\max} = h_1 - \frac{p_{\text{vap, gage}}}{\gamma}$ 会**变小**！
</details>

6. **画图与读图**：在一条理想无粘、无泵无涡轮的水平变径管道中，突然出现一段**极细的喉部**。请问 **EL** 和 **HGL** 经过这段喉部时分别怎么变化？
<details>
<summary>点击查看解析</summary>

- **EL（能量线）**：保持**绝对水平不变**（无摩擦损失、无外功）。
- **HGL（水力坡度线）**：**明显向下凹陷（下降）**。因为喉部变细 $\implies$ 流速 $U$ 剧增 $\implies$ 速度水头 $\frac{U^2}{2g}$ 暴涨，而 HGL $= \text{EL} - \frac{U^2}{2g}$。
</details>

7. **工程警报**：如果在某段管道的画图中，你发现 **HGL 落在了管道中心线的下方**，这说明管道内该处的压强有什么特点？如果把一根测压管和一根皮托管同时插在管道同一位置，两者的液面高度分别对应哪条线？
<details>
<summary>点击查看解析</summary>

- HGL 在管道下方意味着 $\frac{p}{\gamma} = \text{HGL} - z < 0$，即该处处于**负表压（真空/低于大气压）**状态，需要注意防漏气或防空化。
- **测压管 (Piezometric tube)** 的液面对应 **HGL**；**皮托管 (Pitot tube)** 的液面对应 **EL**。
</details>
