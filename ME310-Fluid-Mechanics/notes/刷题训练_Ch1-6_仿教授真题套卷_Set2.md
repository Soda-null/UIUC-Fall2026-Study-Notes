# ME 310 仿教授真题刷题卷 · Set 2（Chapter 1–6 · 中英双语）
# ME 310 Ch 1–6 Mock Practice Exam — Set 2 (Prof. Gazzola Style)

> **使用说明 / Instructions**：
> - **与 Set 1 零重复、全互补**：本卷专攻 Set 1 未覆盖的教授高频考法，同时精准回炉日志里的 `[待巩固]` 易错点（伯努利跨流线无旋条件、同心圆筒粘性扭矩/功率、毛细管、静力学假设陷阱、铰接平面闸门、浮力加载、皮托管与能量校核、不可行虹吸陷阱、水下螺旋桨开放式空化估算、竖直喷嘴控制体动量、带倾角旋转洒水器角动量、水轮机效率功率、速度场势函数判定、以及圆管 Hagen-Poiseuille N-S 柱坐标求解）。
> - **做题规则**：闭卷无公式表，独立做完再翻到 **Part II** 对照防坑拆解与中英文满分答案。**每个最终答案请画框（BOX EVERY FINAL RESULT）！**
> - **配套可打印 / iPad 刷题 PDF**：[ME310_Ch1-6_仿教授真题刷题卷_Set2.pdf](ME310_Ch1-6_仿教授真题刷题卷_Set2.pdf)

---

## Part I: Exam Questions (Closed Book, No Formula Sheet)

*(Throughout this exam, unless otherwise stated, assume water has $\rho = 1000\text{ kg/m}^3$, $g = 9.81\text{ m/s}^2$, $\gamma = \rho g = 9810\text{ N/m}^3$, and $p_{\text{atm}} = 101.3\text{ kPa}$.)*

---

### Problem 1 — Short Conceptual & Trap Questions (Ch 1–6)

Answer briefly and concisely. Show reasoning!

**(a)** A solid cylindrical shaft of radius $R$ and length $L$ rotates at steady angular speed $\omega$ inside a fixed concentric outer cylinder, separated by a thin oil film of thickness $b \ll R$ and viscosity $\mu$.
1. What is the fluid velocity right at the surface of the rotating shaft? (Name the physical boundary condition.)
2. Write expressions for the viscous **torque** $T$ and **power** $P$ required to maintain steady rotation. How do $T$ and $P$ scale with $\omega$ and $R$?

**(b)** A clean glass capillary tube of inner diameter $D$ is dipped vertically into an open beaker of water (wetting, contact angle $\theta < 90^\circ$), and an identical tube is dipped into mercury (non-wetting, $\theta > 90^\circ$). Explain briefly why water rises while mercury drops inside the tube. If the tube diameter $D$ is doubled to $2D$, by what factor does the capillary rise $h$ change?

**(c)** Answer both parts in 1–2 sentences each:
1. Can the hydrostatic equation $-\nabla p - \gamma\hat{\mathbf{k}} = \rho\mathbf{a}$ be applied to a **highly viscous** liquid (like honey) spinning steadily inside a bucket in rigid-body rotation? Why or why not?
2. Three open tanks of completely different shapes (flared wide, straight cylinder, and tapered narrow at the top) have the same base area $A$ and are filled with water to the same depth $H$. Compare the pressure and total hydrostatic force at the bottom of the three tanks.

**(d)** List the **four** assumptions required to apply Bernoulli's equation along a streamline. What **single additional assumption** allows you to apply Bernoulli's equation **across different streamlines** with the same constant everywhere in the flow? Justify briefly using $(\nabla\times\mathbf{u})\times\mathbf{u} = -\nabla\!\left(\frac{p}{\rho} + \frac{1}{2}u^2 + gz\right)$.

**(e)** A Pitot-static tube is placed in a steady, incompressible airstream of density $\rho$ and measures stagnation pressure $p_0$ and static pressure $p$. Write the formula for the airstream velocity $U$, and explain physically what happens to the fluid velocity and pressure right at the stagnation nose.

**(f)** Under what flow condition do **streamlines**, **pathlines**, and **streaklines** all coincide? Also, for a steady 1D converging nozzle with velocity field $u(x) = U_0(1 + x/L)$, compute the fluid particle acceleration $a_x(x)$ (show why it is nonzero even though $\frac{\partial u}{\partial t} = 0$).

**(g)** Consider the steady engineering head-form energy equation for a pipe system with a pump, a turbine, and friction losses:
1. On which side of the equation (inlet or outlet) do $h_p$, $h_t$, and $h_L$ appear?
2. What value does the kinetic energy correction factor $\alpha$ take for fully developed **laminar** circular pipe flow vs. uniform/turbulent flow?
3. Can the head loss $h_L$ ever be negative in a real flow? Why?

**(h)** In 2D potential flow using the **method of images** to represent a flat, impermeable solid wall:
1. If a **point source** of strength $m$ is placed at distance $d$ from the wall, what image singularity (type, strength, and sign) must be placed behind the wall?
2. What if the real singularity is a **point vortex** of circulation $+\Gamma$ instead?

---

### Problem 2 — Hydrostatics: Hinged Plane Gate, Buoyancy & Layered Tank (Ch 2)

**(a)** A vertical rectangular gate of width $b = 2.0\text{ m}$ (into the page) and height $H = 3.0\text{ m}$ holds back water on its left side, with the free surface flush with the **top** edge of the gate. The gate is hinged along its top edge ($A$) and held closed by a horizontal stopper along its bottom edge ($B$). Air ($p_{\text{gage}} = 0$) is on the right side.
1. Compute the magnitude of the resultant hydrostatic force $F_R$ exerted by the water on the gate, and the vertical depth $h_R$ of its center of pressure (CP) below the free surface.
2. By taking moments about hinge $A$, compute the horizontal holding force $F_B$ exerted by the bottom stopper on the gate.

**(b)** A solid wooden cube of side length $L = 0.40\text{ m}$ and specific gravity $SG = 0.65$ floats upright in freshwater.
1. Compute the submerged depth $d$ of the block below the water surface.
2. What minimum mass $M$ (in kg) of a dense weight placed on top of the cube will just barely submerge the top face flush with the water surface?

**(c)** A closed pressurized tank contains air at gage pressure $p_{\text{air, gage}} = 15\text{ kPa}$ above a $1.0\text{ m}$ layer of oil ($SG_{\text{oil}} = 0.80$), which rests on top of a $2.0\text{ m}$ layer of water. Compute the **gage pressure** (in kPa) at the bottom of the tank.

---

### Problem 3 — Bernoulli, Pitot Tube, Physical Trap & Open-Ended Cavitation (Ch 3)

**(a)** Water flows steadily through a horizontal pipe of diameter $D_1 = 0.10\text{ m}$ and enters a smooth converging nozzle that discharges freely into the atmosphere as a horizontal jet of diameter $D_2 = 0.05\text{ m}$. At section (1) upstream of the nozzle, a Pitot tube facing into the flow reads a water column height $h_{\text{stag}} = 3.2\text{ m}$ above the pipe centerline, while a static wall piezometer at the same section reads $h_{\text{stat}} = 3.0\text{ m}$ above the centerline.
1. Compute the pipe velocity $V_1$ and the volume flow rate $Q$ (in $\text{m}^3/\text{s}$ and $\text{L/s}$).
2. Compute the exit jet velocity $V_2$ using continuity, and compare it with the ideal inviscid Bernoulli prediction $\sqrt{2g h_{\text{stag}}}$ to check whether viscous losses in the nozzle are negligible.

**(b)** *(Physical Sanity Check)* A student attempts to siphon water from a large open tank (free surface at $z_1 = 1.5\text{ m}$) using a hose whose open exit is held at $z_3 = 2.0\text{ m}$ (above the tank free surface). What does Bernoulli's equation yield for $U_3^2$, and what actually happens physically?

**(c)** *(Open-Ended Estimate — Prof. Gazzola Style)* A ship propeller of blade radius $R = 0.50\text{ m}$ rotates underwater at a depth $h = 2.0\text{ m}$ below the sea surface. Taking $\rho \approx 1000\text{ kg/m}^3$, $p_{\text{atm}} = 101.3\text{ kPa}$, and water vapor pressure $p_v = 2.3\text{ kPa}$, crudely estimate the maximum angular speed $\omega_{\max}$ (in rad/s and rpm) before **cavitation** begins at the blade tip. State your key assumptions clearly!

---

### Problem 4 — Control Volume Mastery: Vertical Nozzle, Angled Sprinkler & Turbine (Ch 5)

**(a)** Water flows steadily **upward** through a vertical converging nozzle bolted to a pipe flange. At the flange inlet (section 1), $A_1 = 0.03\text{ m}^2$, $V_1 = 4.0\text{ m/s}$, and gage pressure $p_1 = 70\text{ kPa}$. At the nozzle exit (section 2), water discharges upward into the atmosphere as a **free jet** ($p_2 = 0$ gage) through area $A_2 = 0.01\text{ m}^2$. The combined weight of the nozzle and the water inside it is $W = 200\text{ N}$.
1. Compute the mass flow rate $\dot{m}$ and exit velocity $V_2$.
2. Compute the vertical anchoring force $R_z$ exerted by the flange bolts on the nozzle. Are the bolts pulling downward (in **tension**) or pushing upward (in **compression**)?

**(b)** A horizontal two-arm rotating lawn sprinkler has arm radius $R = 0.30\text{ m}$ and receives water vertically at its center ($r_{\text{in}} = 0$) at total volume flow rate $Q = 0.003\text{ m}^3/\text{s}$. Each nozzle has exit area $A = 1.5 \times 10^{-4}\text{ m}^2$ and is angled backward at $\theta = 30^\circ$ relative to the tangential direction (so the backward tangential component of relative exit velocity is $w\cos 30^\circ$).
1. Compute the relative exit speed $w$ from each nozzle.
2. Assuming zero bearing friction ($T_{\text{shaft}} = 0$), compute the steady maximum angular speed $\omega_{\max}$ (in rad/s and rpm).
3. If an external brake holds the sprinkler at a steady speed $\omega = 15\text{ rad/s}$, compute the braking torque $T_{\text{shaft}}$ and the mechanical power $P_{\text{brake}}$ absorbed by the brake.

**(c)** Water flows at $Q = 0.20\text{ m}^3/\text{s}$ from a large open upper reservoir ($z_1 = 50\text{ m}$) down through a pipeline and a hydroelectric **turbine** into a large open lower reservoir ($z_2 = 10\text{ m}$). The total head loss in the pipeline is $h_L = 6\text{ m}$. If the turbine mechanical efficiency is $\eta_t = 85\%$, compute the turbine head $h_t$ and the **actual electrical power output** $\dot{W}_{t,\text{out}}$ (in kW).

---

### Problem 5 — Differential Analysis: Potential Flow & Circular Pipe Poiseuille N-S Solution (Ch 6)

**(a)** Consider the 2D steady velocity field
$$u(x,y) = 3x^2 - 3y^2, \qquad v(x,y) = -6xy.$$
1. Verify whether this flow satisfies the 2D incompressible continuity equation.
2. Check whether the flow is **irrotational** ($\omega_z = 0$).
3. If irrotational, find the **velocity potential** $\phi(x,y)$ (up to an additive constant $C$).

**(b)** Consider steady, fully developed, axisymmetric ($v_r = v_\theta = 0$, $\frac{\partial}{\partial\theta} = 0$), incompressible laminar flow of a Newtonian fluid of viscosity $\mu$ in a horizontal circular pipe of radius $R$ and length $\ell$, driven by a constant pressure drop $\Delta p = p_1 - p_2 > 0$ (so $\frac{dp}{dz} = -\frac{\Delta p}{\ell}$). The simplified axial Navier-Stokes equation in cylindrical coordinates is:
$$\frac{1}{r}\frac{d}{dr}\!\left(r\frac{du}{dr}\right) = \frac{1}{\mu}\frac{dp}{dz}.$$
1. Integrate twice and apply the two boundary conditions (**finite velocity / symmetry at $r = 0$** and **no-slip at $r = R$**) to derive the velocity profile $u(r)$.
2. Identify the centerline maximum velocity $u_{\max}$, show that the cross-sectional average velocity is $V = \frac{1}{2}u_{\max}$, and obtain Poiseuille's law for the volume flow rate $Q = \frac{\pi R^4 \Delta p}{8\mu\ell}$.
3. Compute the wall shear stress magnitude $|\tau_w|$ at $r = R$, and state the Reynolds number criterion for this laminar solution to remain valid.

---

## Part II: 逐题防坑拆解与中英双语参考答案

### Problem 1 参考答案

- **(a)**
  - **中文防坑**：贴壁速度直接用**无滑移条件 (no-slip condition)**，$U = \omega R$；同心圆筒柱面面积 $A = 2\pi R L$，扭矩记得比拖动力多乘一个力臂 $R$，功率再乘 $\omega$：
    $$T = (\tau A)R = \left(\mu\frac{\omega R}{b}\cdot 2\pi R L\right)R = \frac{2\pi\mu\omega R^3 L}{b} \propto \omega R^3$$
    $$P = T\omega = \frac{2\pi\mu\omega^2 R^3 L}{b} \propto \omega^2 R^3$$
  - **Exam-Ready English**: (1) By the **no-slip condition**, the fluid velocity at the shaft surface equals the wall speed, $\boxed{V = \omega R}$ (tangential). (2) $\boxed{T = \frac{2\pi\mu\omega R^3 L}{b}}$ ($\propto \omega R^3$) and $\boxed{P = \frac{2\pi\mu\omega^2 R^3 L}{b}}$ ($\propto \omega^2 R^3$).

- **(b)**
  - **中文防坑**：毛细高度公式 $h = \frac{2\sigma\cos\theta}{\gamma R} = \frac{4\sigma\cos\theta}{\gamma D} \propto \frac{1}{D}$。水对玻璃亲水 ($\theta < 90^\circ \Rightarrow \cos\theta > 0$)，表面张力向上拉起液柱；水银疏水 ($\theta > 90^\circ \Rightarrow \cos\theta < 0$)，表面张力向下压液面。直径翻倍 ($2D$)，高度减半 ($h/2$)。
  - **Exam-Ready English**: Capillary height is $h = \frac{4\sigma\cos\theta}{\gamma D}$. Water wets glass ($\theta < 90^\circ$, $\cos\theta > 0$) so surface tension pulls the meniscus **up** ($h>0$), whereas mercury is non-wetting ($\theta > 90^\circ$, $\cos\theta < 0$) so it is depressed ($h<0$). Doubling $D$ reduces $h$ by a factor of **2** (to $\boxed{h/2}$).

- **(c)**
  - **中文防坑**：静力学是否成立不看 $\mu$ 大小，只看流体微团之间**有没有相对运动 (relative motion)**！刚体旋转时蜂蜜像一整块固体一起转，无相对滑动 $\Rightarrow \tau = 0$，完全适用！水静力学悖论 (Hydrostatic paradox)：底部压强只取决于深度 $H$，与容器形状无关。
  - **Exam-Ready English**: (1) **Yes.** Even though honey is highly viscous, steady rigid-body rotation has **zero relative motion** between fluid particles, so all shear stresses vanish ($\tau = 0$) and the hydrostatic equation holds exactly. (2) By the **hydrostatic paradox**, all three tanks have the **exact same** bottom pressure ($p = \gamma H$) and the **exact same** bottom force ($F = \gamma H A$), independent of container shape.

- **(d)** *(针对 `[待巩固]` 考点！)*
  - **中文防坑**：沿流线四条件 = **Steady, Incompressible, Inviscid, Along a streamline**。想要**跨流线**且全流场伯努利常数处处相等，只需额外加一个条件：**无旋 (Irrotational, $\nabla\times\mathbf{u} = \mathbf{0}$)**，左边直接归零，右边梯度为 $\mathbf{0}$ 即伯努利常数全域恒定！
  - **Exam-Ready English**: Four assumptions along a streamline: **(1) steady, (2) incompressible, (3) inviscid, (4) along a streamline**. The single additional assumption to apply Bernoulli **across streamlines** (globally) is **irrotational flow** ($\boxed{\nabla\times\mathbf{u} = \mathbf{0}}$): substituting $\nabla\times\mathbf{u} = \mathbf{0}$ into $(\nabla\times\mathbf{u})\times\mathbf{u} = -\nabla(\frac{p}{\rho} + \frac{1}{2}u^2 + gz)$ forces the gradient to be identically zero, so $\frac{p}{\rho} + \frac{1}{2}u^2 + gz = \text{const}$ everywhere.

- **(e)**
  - **Exam-Ready English**: $\boxed{U = \sqrt{\frac{2(p_0 - p)}{\rho}}}$. Right at the stagnation nose, the fluid is brought smoothly to **zero velocity** ($u = 0$), converting all its kinetic energy ($\frac{1}{2}\rho U^2$) into a pressure rise up to the **stagnation pressure** $p_0 = p + \frac{1}{2}\rho U^2$.

- **(f)**
  - **中文计算**：稳态流中三线重合！虽然 $\frac{\partial u}{\partial t} = 0$，但对流加速度 $u\frac{\partial u}{\partial x} \neq 0$：
    $$a_x = \cancel{\frac{\partial u}{\partial t}}^{0} + u\frac{\partial u}{\partial x} = U_0\!\left(1 + \frac{x}{L}\right)\!\left(\frac{U_0}{L}\right) = \boxed{\frac{U_0^2}{L}\!\left(1 + \frac{x}{L}\right)}$$
  - **Exam-Ready English**: Streamlines, pathlines, and streaklines coincide in **steady flow** ($\frac{\partial\mathbf{u}}{\partial t} = \mathbf{0}$). Even with $\frac{\partial u}{\partial t} = 0$, the **convective acceleration** is nonzero: $\boxed{a_x(x) = u\frac{\partial u}{\partial x} = \frac{U_0^2}{L}\left(1 + \frac{x}{L}\right)}$.

- **(g)** *(针对 `[待巩固]` 考点！)*
  - **Exam-Ready English**: (1) Pump head **$h_p$** is on the **inlet (left)** side (adds energy); turbine head **$h_t$** and head loss **$h_L$** are on the **outlet (right)** side (extract/dissipate energy). (2) $\boxed{\alpha = 2}$ for fully developed **laminar** pipe flow; $\boxed{\alpha \approx 1}$ for uniform/turbulent flow. (3) **No**, $h_L \ge 0$ always in real flows by the **2nd Law of Thermodynamics** (viscous friction irreversibly converts mechanical energy into thermal energy).

- **(h)**
  - **中文防坑**：镜像法防混口诀——**点源同号 ($+m$)，涡旋反号 ($-\Gamma$)**！这样两边的法向速度在壁面上刚好抵消成 $0$（满足不可穿透条件）。
  - **Exam-Ready English**: (1) Place an identical **point source of the same sign ($+m$)** symmetrically at distance $d$ behind the wall. (2) Place a **point vortex of opposite sign ($-\Gamma$)** symmetrically at distance $d$ behind the wall.

---

### Problem 2 参考答案

- **(a)** **竖直矩形铰接闸门（压强棱柱秒杀）**：
  1. 液面齐平顶边 ($p_{\text{top}} = 0$)，压强分布是直角三角形，底边压强 $p_{\text{bot}} = \gamma H$：
     $$F_R = \frac{1}{2}\gamma H (Hb) = \frac{1}{2}(9810)(3.0)(3.0 \times 2.0) = \boxed{88.29\text{ kN}}$$
     三角形压强棱柱形心在距底边 $H/3$ 处，即距自由液面（顶边 $A$）深度：
     $$h_R = \frac{2}{3}H = \frac{2}{3}(3.0) = \boxed{2.00\text{ m}}$$
  2. 对顶部铰链 $A$ 取力矩平衡（$\sum M_A = 0$）：
     $$F_B \cdot H = F_R \cdot h_R \implies F_B = F_R\frac{2/3\,H}{H} = \frac{2}{3}(88.29) = \boxed{58.86\text{ kN}}$$
     *(指向左侧，顶住闸门不让水冲开。)*

- **(b)** **浮力与加载沉没**：
  1. 漂浮平衡：浮力 $=$ 木块重力 $\Rightarrow \rho_w g (L^2 d) = (SG\cdot\rho_w)g L^3$：
     $$d = SG \cdot L = 0.65 \times 0.40 = \boxed{0.260\text{ m}}$$
  2. 刚好完全浸没时，排开水的总质量 $=$ 木块质量 $+$ 重物质量 $M$：
     $$M = \rho_w L^3 - (SG\cdot\rho_w)L^3 = \rho_w (1 - SG)L^3 = 1000(0.35)(0.40)^3 = \boxed{22.40\text{ kg}}$$

- **(c)** **密闭分层油水罐底压**：
  - 从上往下逐层加 $\gamma_i h_i$（气体表压直接叠加）：
    $$p_{\text{bot, gage}} = p_{\text{air, gage}} + (SG_{\text{oil}}\gamma_w)h_{\text{oil}} + \gamma_w h_{\text{water}}$$
    $$= 15{,}000 + (0.80 \times 9810)(1.0) + (9810)(2.0) = 15{,}000 + 7{,}848 + 19{,}620 = \boxed{42.47\text{ kPa}}$$

---

### Problem 3 参考答案

- **(a)** **皮托管 + 连续性 + 无粘校核**：
  1. 驻点水头减静压水头直接等于动压水头 $\frac{V_1^2}{2g} = h_{\text{stag}} - h_{\text{stat}}$：
     $$V_1 = \sqrt{2g(h_{\text{stag}} - h_{\text{stat}})} = \sqrt{2(9.81)(3.2 - 3.0)} = \sqrt{3.924} \approx \boxed{1.98\text{ m/s}}$$
     $$Q = \frac{\pi D_1^2}{4}V_1 = \frac{\pi (0.10)^2}{4}(1.981) \approx \boxed{0.0156\text{ m}^3/\text{s}\ (= 15.6\text{ L/s})}$$
  2. 由不可压缩连续性方程：
     $$V_2 = V_1\left(\frac{D_1}{D_2}\right)^2 = 1.981 \times \left(\frac{0.10}{0.05}\right)^2 = 4(1.981) \approx \boxed{7.92\text{ m/s}}$$
     对比无粘伯努利预测（出口自由射流 $p_{2,\text{gage}} = 0$，上游总水头 $H_1 = h_{\text{stag}} = 3.2\text{ m}$）：
     $$V_{2,\text{ideal}} = \sqrt{2g h_{\text{stag}}} = \sqrt{2(9.81)(3.2)} \approx 7.92\text{ m/s}$$
     两者完全一致，说明喷嘴内**粘性损失可忽略** (viscous losses are negligible)。

- **(b)** **防坑物理直觉题**：
  - 套伯努利得 $U_3^2 = 2g(z_1 - z_3) = 2(9.81)(1.5 - 2.0) = \boxed{-9.81\text{ m}^2/\text{s}^2 < 0}$！
  - **物理解释**：速度平方为负在物理上不可能！水无法在无外力（无水泵）情况下从低液面自发流向更高的敞口出口，因此**没有虹吸出流 ($Q = 0$)**（若管内预先充满水，水会倒流回水箱）。

- **(c)** **螺旋桨叶尖空化估算（教授最爱开放题！）**：
  - **关键假设**：稳态、不可压缩、无粘流动；忽略三维效应与船速；在随叶尖运动的参考系中，远场水深 $h = 2.0\text{ m}$ 处的绝对静压为 $p_\infty = p_{\text{atm}} + \rho g h$，叶尖相对来流速度量级 $U_{\text{tip}} \approx \omega R$。当局部最低压降到饱和蒸汽压 $p_v$ 时开始空化：
    $$p_\infty = 101{,}300 + (9810)(2.0) = 120{,}920\text{ Pa} \approx 120.9\text{ kPa}$$
    由伯努利估算压降量级 $\frac{1}{2}\rho U_{\text{tip}}^2 \approx p_\infty - p_v$：
    $$U_{\text{tip, max}} \approx \sqrt{\frac{2(p_\infty - p_v)}{\rho}} = \sqrt{\frac{2(120{,}920 - 2{,}300)}{1000}} \approx 15.40\text{ m/s}$$
    $$\omega_{\max} = \frac{U_{\text{tip, max}}}{R} = \frac{15.40}{0.50} \approx \boxed{30.8\text{ rad/s}\ (\approx 294\text{ rpm})}$$

---

### Problem 4 参考答案

- **(a)** **竖直向上收敛喷嘴（表压推力 + 重力 + 符号防坑！）**：
  1. 质量流量与出口速度：
     $$\dot{m} = \rho A_1 V_1 = (1000)(0.03)(4.0) = \boxed{120\text{ kg/s}}, \qquad V_2 = \frac{A_1}{A_2}V_1 = \frac{0.03}{0.01}(4.0) = \boxed{12.0\text{ m/s}}$$
  2. 取向上为 $+z$ 方向。检查 CV 上所有竖直外力：
     - 入口表压推力 $p_1 A_1$ **垂直指向 CV 内部** $\Rightarrow$ **向上 ($+z$)**！
     - 出口自由射流 $p_2 = 0$；重力 $W$ **向下 ($-z$)**；法兰螺栓力 $R_z$ 设为向上 ($+z$)。
     列稳态 $z$ 方向线动量方程：
     $$R_z + p_1 A_1 - W = \dot{m}(V_2 - V_1)$$
     $$R_z + (70{,}000)(0.03) - 200 = 120(12.0 - 4.0) = 960\text{ N}$$
     $$R_z = 960 - 2100 + 200 = \boxed{-940\text{ N}\ (\text{940 N downward})}$$
     因为螺栓必须**向下拉住喷嘴**防止被水压顶飞，所以法兰螺栓处于**受拉状态 (in tension)**！

- **(b)** **带倾角 $\theta = 30^\circ$ 的旋转洒水器（角动量强化！）**：
  1. 每个喷口相对喷射速度：
     $$w = \frac{Q}{2A} = \frac{0.003}{2(1.5\times 10^{-4})} = \boxed{10.0\text{ m/s}}$$
  2. 离开喷口的**绝对切向速度**为 $u_{\theta,\text{abs}} = w\cos 30^\circ - \omega R$。无摩擦空转 ($T_{\text{shaft}} = 0$) 时令 $u_{\theta,\text{abs}} = 0$：
     $$\omega_{\max} = \frac{w\cos 30^\circ}{R} = \frac{10.0 \times 0.8660}{0.30} \approx \boxed{28.9\text{ rad/s}\ (\approx 276\text{ rpm})}$$
  3. 制动到 $\omega = 15\text{ rad/s}$ 时的制动力矩与功率（$\dot{m} = \rho Q = 3.0\text{ kg/s}$）：
     $$T_{\text{shaft}} = \dot{m} R (w\cos 30^\circ - \omega R) = (3.0)(0.30)(8.660 - 15 \times 0.30) = 0.90 \times 4.160 \approx \boxed{3.74\text{ N}\cdot\text{m}}$$
     $$P_{\text{brake}} = T_{\text{shaft}} \cdot \omega = 3.744 \times 15 \approx \boxed{56.2\text{ W}}$$

- **(c)** **水轮机管路能量方程（对比 Set 1 的水泵 $\eta_p$！）**：
  - 对上下两大敞口水库液面列工程水头版能量方程（$p_1 = p_2 = 0,\ V_1 \approx V_2 \approx 0,\ h_p = 0$）：
    $$z_1 = z_2 + h_t + h_L \implies h_t = z_1 - z_2 - h_L = 50 - 10 - 6 = \boxed{34.0\text{ m}}$$
  - **防坑核心**：水轮机是**输出**功率，真实输出比理想流体功率小，所以**乘以**效率 $\eta_t$（而水泵是输入功率，要除以 $\eta_p$！）：
    $$\dot{W}_{t,\text{out}} = \eta_t \gamma Q h_t = (0.85)(9810)(0.20)(34.0) \approx \boxed{56.70\text{ kW}}$$

---

### Problem 5 参考答案

- **(a)** **二维速度场检查 + 求速度势 $\phi$**：
  1. **不可压缩连续性**：
     $$\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = (6x) + (-6x) = 0 \implies \boxed{\text{Yes, incompressible!}}$$
  2. **无旋判定 ($\omega_z = 0$)**：
     $$\omega_z = \frac{\partial v}{\partial x} - \frac{\partial u}{\partial y} = (-6y) - (-6y) = 0 \implies \boxed{\text{Yes, irrotational!}}$$
  3. **求速度势 $\phi(x,y)$**：
     由 $\frac{\partial\phi}{\partial x} = u = 3x^2 - 3y^2$ 对 $x$ 积分：
     $$\phi(x,y) = x^3 - 3xy^2 + f(y)$$
     再对 $y$ 求偏导并令其等于 $v = -6xy$：
     $$\frac{\partial\phi}{\partial y} = -6xy + f'(y) = -6xy \implies f'(y) = 0 \implies f(y) = C$$
     因此：
     $$\boxed{\phi(x,y) = x^3 - 3xy^2 + C}$$

- **(b)** **圆管 Hagen-Poiseuille 柱坐标 N-S 精确解**：
  1. **两次积分 + 边界条件**：
     第一次对 $r$ 积分：
     $$r\frac{du}{dr} = \frac{1}{2\mu}\left(\frac{dp}{dz}\right)r^2 + C_1 \implies \frac{du}{dr} = \frac{1}{2\mu}\left(\frac{dp}{dz}\right)r + \frac{C_1}{r}$$
     第二次对 $r$ 积分：
     $$u(r) = \frac{1}{4\mu}\left(\frac{dp}{dz}\right)r^2 + C_1 \ln r + C_2$$
     - 由中心轴线 ($r = 0$) 速度有限（且对称 $\frac{du}{dr}|_{r=0}=0$）：因为 $\ln r \to -\infty$，必须有 **$C_1 = 0$**；
     - 由管壁无滑移条件 $u(R) = 0$：$C_2 = -\frac{R^2}{4\mu}\frac{dp}{dz}$。
     代入 $\frac{dp}{dz} = -\frac{\Delta p}{\ell}$ 得到经典抛物面剖面：
     $$\boxed{u(r) = \frac{\Delta p}{4\mu\ell}(R^2 - r^2) = u_{\max}\!\left(1 - \frac{r^2}{R^2}\right)}$$
  2. **最大速度、平均速度与 Poiseuille 流量**：
     - 中心线 ($r=0$) 最大速度：$\boxed{u_{\max} = \frac{R^2 \Delta p}{4\mu\ell}}$。
     - 截面流量积分：
       $$Q = \int_0^R u(r)\,2\pi r\,dr = 2\pi u_{\max}\int_0^R \left(r - \frac{r^3}{R^2}\right)dr = 2\pi u_{\max}\left(\frac{R^2}{2} - \frac{R^2}{4}\right) = \frac{\pi R^2}{2}u_{\max}$$
     - 因此平均速度 $\boxed{V = \frac{Q}{\pi R^2} = \frac{1}{2}u_{\max}}$，代入 $u_{\max}$ 即得：
       $$\boxed{Q = \frac{\pi R^4 \Delta p}{8\mu\ell}}$$
  3. **管壁切应力与层流判据**：
     $$|\tau_w| = \mu\left|\frac{du}{dr}\right|_{r=R} = \mu\left(\frac{R\Delta p}{2\mu\ell}\right) = \boxed{\frac{R\Delta p}{2\ell}}$$
     层流解成立条件：$\boxed{Re = \frac{\rho V D}{\mu} = \frac{VD}{\nu} < 2100}$。
