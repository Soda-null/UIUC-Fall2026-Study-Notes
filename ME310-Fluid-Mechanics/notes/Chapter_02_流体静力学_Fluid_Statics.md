# ME 310 · Chapter 2 复习讲义：流体静力学 (Fluid Statics)

> **对应资料**：`ME 310/01 课件/chapter_02.pdf`（共 39 页，对应 HW03–HW04 前半；注：`补充讲义/correction_02.pdf` 为 Ch 6 流函数例题勘误，不属于本章）。
>
> **阅读方式**：每一节都先用大白话讲清**「这一节到底在解决什么物理/工程问题」**，再自然引出公式、老师手写强调的直觉和必考结论，绝不硬背。

---

## 1. 什么算“流体静力学”？帕斯卡定律与静水压强方程

### 这一节在解决什么问题？
> **“水库大坝底下的水压到底有多大？水池里同一个深度，从上往下压、从左往右压、斜着压，压强一样吗？如果一杯水放在加速的汽车里，还能用流体静力学吗？”**

### 流体静力学的真正适用条件（p.2）
很多人以为“静力学”就是水一动不动——**错了一半！**
只要流体微团之间**没有相对运动 (NO RELATIVE MOTION)**——包括：
1. 彻底静止 ($\mathbf{u} = \mathbf{0}$) 或匀速直线运动 ($\mathbf{a} = \mathbf{0}$)；
2. 像一块刚体一样整体匀加速或匀速旋转 ($\mathbf{a} \ne \mathbf{0}$ 但相邻微团不互相搓动)！

只要没有相对运动，就没有剪应变率 $\implies$ **没有剪应力 (no shear stresses) / 没有粘性耗散** $\implies$ 流体内部**只有法向力（压强 $p$）**！
从 Navier-Stokes 方程直接划掉粘性项 $\nu\nabla^2\mathbf{u} = 0$，一秒得到全章总纲方程（p.2, p.7）：
$$\boxed{-\nabla p + \rho\mathbf{g} = \rho\mathbf{a}} \qquad \text{即} \qquad \boxed{-\nabla p - \gamma\mathbf{k} = \rho\mathbf{a}}$$

### 两大基石结论
1. **帕斯卡定律 (Pascal's Law, p.3–4)**：通过取一个微小三棱柱做动量平衡并令尺寸 $\delta y, \delta z \to 0$，得到 $p_x = p_y = p_z = p_s$。
   - **大白话**：只要没有剪应力，**流体中某一点的压强与方向完全无关 (independent of direction)**——无论你朝上、朝下还是斜着放测压探头，读数一模一样！
2. **静止流体 ($\mathbf{a} = \mathbf{0}$) 的静水压强方程 (Hydrostatic Equation, p.7–8)**：
   - $\frac{\partial p}{\partial x} = 0,\ \frac{\partial p}{\partial y} = 0$ $\implies$ **同一水平面内压强处处相等**（前提：同种、连通的静止流体）。
   - **水静力学悖论（老师标了 VERY IMPORTANT!）**：**压强与容器形状完全无关！** 不管容器是直筒、喇叭还是拐八道弯，只要连通且深度相同，压强就完全一样。
   - $\frac{\partial p}{\partial z} = -\gamma = -\rho g$ $\implies$ **压强随深度线性增大**：
     $$\boxed{p_1 = p_2 + \gamma h = p_2 + \rho g h} \qquad (\text{点 1 在点 2 下方垂直深度 } h \text{ 处})$$

### 3 个高频术语 & 液压千斤顶（p.9–10）
- **绝对压强 (Absolute pressure)**：以**绝对真空**为零点（海平面大气压 $p_{\text{atm}} = 101\text{ kPa} \approx 10^5\text{ Pa}$）。
- **表压 (Gage pressure)**：以**当地大气压**为零点（$p_{\text{gage}} = p_{\text{abs}} - p_{\text{atm}}$，可以是负值即真空度）。
- **压强水头 (Pressure head)**：$h = \frac{\Delta p}{\rho g}$，把压强折算成“多高的一根液柱”。
- **液压千斤顶 (Hydraulic jack)**：帕斯卡定律的“流体杠杆”——同一高度压强相等 $\implies \frac{F_1}{A_1} = \frac{F_2}{A_2}$，因为大活塞面积 $A_2 \gg A_1$，用手轻轻一压 $F_1$ 就能顶起整辆汽车 $F_2$！

---

## 2. 测压计 (Manometry)：跳点法与倾斜管放大术

### 这一节在解决什么问题？
> **“没有电子压力传感器的时候，怎么用几根弯曲的玻璃管和里面的液体，精确量出两个密闭管道之间的压差？”**

### 为什么测压管 (Piezometer Tube) 被老师吐槽“基本没用”？（p.11）
直接从管道上接一根开口竖直玻璃管，靠液面高度 $h$ 读出表压 $\Delta p = \gamma h$。老师总结了它的 **3 大硬伤**：
1. 只能测**表压**（且不能测负压，不然空气倒吸）；
2. 只能测**液体**（气体直接跑光了！）；
3. **量程极受限**（压强大一点玻璃管得造好几层楼高！）。

### 工程主力：U 型测压计 (U-Tube Manometer) & 倾斜测压计 (Inclined Manometer)（p.12–13）

![U型测压计跳点法与倾斜测压计灵敏度放大](assets/ch2_01_manometer_walk.svg)

- **万能“跳点法”口诀（永远不会列错符号！）**：
  1. 从一端出发（比如 $p_A$），顺着管子往另一端 $p_B$ 走；
  2. **往下走就加 $+\gamma h$**，**往上走就减 $-\gamma h$**（$h$ 永远只取**垂直高度差**！）；
  3. 遇到 U 型弯底部同一水平线且是**同种连通静止流体**，直接横向跳过去（$p_2 = p_3$），省去弯底计算；
  4. 走到终点就写 $= p_B$！
- **倾斜测压计 (Inclined Manometer)**：如果要测**极小的压差**，竖直液柱高度 $\Delta z$ 太短肉眼看不清。把管子放斜成很小的倾角 $\alpha \ll 1$，由于 $\Delta z = L\sin\alpha$，沿着斜管的读数长度 $L = \frac{\Delta z}{\sin\alpha} \gg \Delta z$ ——**把微小高度差放大成很长的刻度，大幅提高灵敏度 (sensitivity)！**
- **老师附赠的 3 条工程实战注意（p.12）**：
  1. 管径要足够粗，避免 Ch 1 的**毛细效应 (capillary effects)** 干扰读数；
  2. 高精度测量必须注意**温度**（温度改变液体密度 $\rho$）；
  3. 相邻流体必须互不相溶，形成**清晰的弯液面 (well-defined meniscus)**。

---

## 3. 淹没平面与曲面上的静水总压力 (Hydrostatic Forces on Surfaces) — 本章计算重头戏！

### 这一节在解决什么问题？
> **“大坝的闸门要承受多大的水推力？铰链该装在什么高度才不会把门顶翻？如果水池底角是个弧形曲面，积分算不出来怎么办？”**

![淹没平面压力中心与曲面虚拟切割法](assets/ch2_02_hydrostatic_forces.svg)

### 情形 A：淹没平面 (Submerged Plane Surfaces, p.14–18)
把一块面积为 $A$、倾角为 $\alpha$ 的平面闸门沉在水里，记住两个核心问题：**力多大？作用在哪？**
1. **总合力大小 ($F_R$)** — 极其简单，只看**几何形心 (Centroid, $C$)** 的竖直深度 $h_c$：
   $$\boxed{F_R = \gamma h_c A = \gamma (y_c \sin\alpha) A}$$
2. **作用点位置 — 压力中心 (Center of Pressure, CP)**：
   - **老师在 p.15 写了占满半页的巨大 `NO!`**：合力 $F_R$ 作用在形心 $C$ 吗？**绝对不是！**
   - **物理直觉**：水越深压强越大，闸门下半截挨的推力比上半截猛得多 $\implies$ **压力中心 CP 永远在形心 $C$ 的下方！**
   - 用力矩平衡 + 平行轴定理 ($I_x = I_{xc} + A y_c^2$) 推出精确坐标（沿斜面从自由液面交点 $O$ 量起）：
     $$\boxed{y_R = y_c + \frac{I_{xc}}{y_c A}}, \qquad \boxed{x_R = x_c + \frac{I_{xyc}}{y_c A}}$$
   - **两个必记推论**：
     - 因为 $I_{xc} > 0, y_c > 0, A > 0$，所以**永远有 $y_R > y_c$**（但闸门沉得越深，$y_c$ 越大，偏移量 $\frac{I_{xc}}{y_c A} \to 0$，CP 会越来越逼近形心 $C$！）；
     - **对称性偷懒法**：只要平面图形关于过形心 $C$ 且平行于 $x$ 或 $y$ 的任一轴对称，就有 **$I_{xyc} = 0 \implies x_R = x_c$**！

### 情形 B：矩形平面的“视觉偷懒大法”——压力棱柱 (Pressure Prism, p.21–23)
遇到**矩形平面**，根本不用去查 $I_{xc} = \frac{1}{12}bh^3$！把压强分布画成一个立体几何块：
- **从液面一直通到底的竖直矩形**：压强分布是个**三角形棱柱** $\implies$
  - 合力大小 = 棱柱体积 = $\frac{1}{2}(\gamma h)(bh)$；
  - 压力中心 CP = 三角形重心 = **距离底边 $\frac{h}{3}$ 处**（即距液面 $\frac{2}{3}h$ 处），水平居中 $\frac{b}{2}$。
- **完全浸在水下（没碰到液面）的竖直矩形**：压强分布是**梯形** $\implies$ 拆成 **矩形方块（长方体，$F_2$ 作用在 $\frac{h}{2}$）+ 三角形棱柱（$F_1$ 作用在底起 $\frac{h}{3}$）**，总合力 $F_R = F_1 + F_2$，总 CP 就是两者的力加权平均：
  $$h_R = \frac{F_1(h/3) + F_2(h/2)}{F_R}$$

### 情形 C：淹没曲面 (Curved Surfaces) — “虚拟平面切割法” (Fictitious Surfaces, p.24–29)
曲面每个点的压强方向都在变，直接积分非常痛苦！老师教了一招通杀全场的绝技：
> **不要硬算曲面！沿着水平线和竖直线在液体里“虚切一刀”，圈出一块紧贴曲面的水体当研究对象，画受力图列 $\sum F_x = 0, \sum F_y = 0, \sum M = 0$！**

- **水平分力 $F_H$**：等于把曲面**投影到竖直面**上的静水压力（直接用平面公式或压力棱柱秒算！）。
- **竖直分力 $F_V$**：等于曲面正上方/内部切出那块液体的**重量 $W$ + 顶部/底部虚拟水平面的压力**。
- **总合力**：$F_R = \sqrt{F_H^2 + F_V^2}$；作用线位置由力矩平衡 $\sum M = 0$ 求出。
- **课件两大经典例题直觉**：
  1. **带四分之一圆弧缺口的防滑大石块（p.26–27）**：把圆弧缺口里兜住的那块水**一起包进控制体**！水重 $W_w$ 往下压，反而帮石块**增大了地面正压力 $F_N = W_b + W_w$**，从而增大了最大静摩擦力！不滑动的条件是 $\mu(W_b + W_w) \ge F_1$。
  2. **水下圆柱形凸窗 (Cylindrical viewport, p.27–29)**：水平力 $F_H/L = \rho g h (2R)$；算完竖直平衡发现 $F_V/L = -\frac{\pi}{2}\rho g R^2$（壁面压水向下 $\implies$ 水推凸窗**向上**，大小正好等于凸窗排开半圆柱水的重量——这就自然引出了**浮力**！）。

---

## 4. 浮力 (Buoyancy)、浮沉与稳定性 (Stability)

### 这一节在解决什么问题？
> **“为什么几万吨的钢铁巨轮能浮在海上？冰山露在水面上的到底占多少？潜水艇和轮船怎么设计才不会翻船？”**

### 阿基米德原理 (Archimedes' Principle, p.30)
把一个方块浸在水里：左右侧压强对称抵消 ($F_x = 0$)；底面比顶面深，所以底面向上顶的力比顶面向下压的力大：
$$F_B = F_2 - F_1 = \gamma h_2 A - \gamma h_1 A = \gamma A(h_2 - h_1) = \boxed{\gamma \forall_{\text{displaced}}}$$
- **浮力大小** = 排开流体的重量，方向竖直向上，**对任意形状物体都成立！**
- **浮心 (Center of Buoyancy, CB)**：**浮力的作用点是“排开流体体积的形心 (centroid of the displaced volume)”**——注意！对于**漂浮**物体，CB 不是整个物体的形心，而是**浸在水下那部分体积**的形心！
- **课件例题（p.32–33）**：
  - **冰山一角 (Tip of the iceberg)**：$F_B = W \implies \frac{\forall_{\text{sub}}}{\forall_{\text{tot}}} = \frac{SG_{\text{ice}}}{SG_{\text{sea}}} = \frac{0.917}{1.025} = \mathbf{89.5\%}$ 藏在水下！
  - **海底系留球形浮标**：竖直平衡 $F_B - W - T = 0 \implies$ 缆绳拉力 $T = \gamma\frac{4}{3}\pi R_b^3 - m_b g$。

![浮力稳定性与刚体加速旋转等压面](assets/ch2_03_buoyancy_and_rigid_body.svg)

### 稳定性判断铁律：重心 (CG) vs 浮心 (CB)（p.31–32）
1. **完全淹没物体 (Completely submerged，如潜水艇、热气球)**：
   - **CG 在 CB 下方 $\implies$ 永远稳定 (ALWAYS STABLE)**！轻轻一歪，向上的 $F_B$ 和向下的 $W$ 形成**回复力偶 (restoring couple)** 把它拉回竖直（像碗底的小球）。
   - **CG 在 CB 上方 $\implies$ 不稳定 (UNSTABLE)**！一歪就形成**倾覆力偶 (destabilizing couple)** 直接翻个底朝天（像山顶的小球）。
2. **部分淹没 / 漂浮物体 (Partially submerged / floating，如轮船)**：
   - **不一定要求 CG 在 CB 下方！** 因为船一歪，水下排水形状改变，**浮心 CB 会向倾斜那侧移动**；只要 CB 移得够远，照样能产生把船扶正的回复力偶！（这就是为什么宽船体比细高竹竿稳得多。）

---

## 5. 刚体运动流体 (Rigid-Body Motion with $\mathbf{a} \ne \mathbf{0}$)

### 这一节在解决什么问题？
> **“端着一杯咖啡猛地往前加速，咖啡液面会往哪边斜？把一桶水放在转盘上匀速旋转，水面为什么中间凹下去、边缘翘起来？明明水在转、而且外圈比内圈转得快，为什么没有粘性剪应力？”**

### 为什么加速/旋转还能用 $-\nabla p - \gamma\mathbf{k} = \rho\mathbf{a}$？（p.34–35）
- **直线匀加速**：整杯水一起走，流体微团间**无相对运动** $\implies$ 无剪应变率 $\implies$ 无剪应力！
- **匀速刚体旋转 ($\omega = \text{const}$)**：老师专门问了一道绝佳概念题——*外圈速度 $v = r\omega$ 比内圈大，为什么没有剪应力？*
  - **两句话满分答案（p.35）**：
    1. 虽然速度 $v$ 随半径 $r$ 增大，但圆周路径长度 ($2\pi r$) 也按同样比例增大，所以相邻流体微团始终并肩同行，**没有相对变形/滑移**；
    2. 向心加速度 $\mathbf{a}_r = -r\omega^2\mathbf{e}_r$ 始终**垂直于流体运动路径**（就像重力一样），不会引起剪切！

### 情形 1：匀加速直线运动 (Linear Acceleration, p.34–35)
分解总方程得 $\frac{\partial p}{\partial y} = -\rho a_y$，$\frac{\partial p}{\partial z} = -\rho(g + a_z)$。
在任意**等压面 (surface of constant pressure, $dp = 0$)**（包括自由液面！）上：
$$dp = -\rho a_y dy - \rho(g + a_z) dz = 0 \implies \boxed{\frac{dz}{dy} = -\frac{a_y}{g + a_z}}$$
- **直觉**：车子向右加速 ($a_y > 0$)，斜率为负 $\implies$ 水往左后方涌高！
- **老师脑洞题（p.35）**：*怎么才能让等压面变成**竖直**的（$\frac{dz}{dy} \to \infty$）？*
  - **答**：令分母 $g + a_z = 0 \implies a_z = -g$（**竖直自由落体**），同时保持水平加速 $a_y \ne 0$！此时等效重力消失，只剩水平惯性力，等压面就竖直了！

### 情形 2：匀速刚体旋转 (Rigid-Body Rotation, p.35–39)
柱坐标下 $\frac{\partial p}{\partial \theta} = 0$（轴对称），$\frac{\partial p}{\partial r} = \rho r \omega^2$，$\frac{\partial p}{\partial z} = -\gamma$：
1. **等压面 / 自由液面形状 ($dp = 0$)** — **旋转抛物面 (Paraboloid)**：
   $$\frac{dz}{dr} = \frac{r\omega^2}{g} \implies \boxed{z = \frac{r^2\omega^2}{2g} + \text{const}}$$
2. **全场压强分布**（直接对 $dp = \rho r\omega^2 dr - \gamma dz$ 积分）：
   $$\boxed{p = \frac{\rho \omega^2 r^2}{2} - \gamma z + \text{const}}$$
   - **两条直觉结论（p.37）**：沿径向 $r$ 呈**抛物线**增大（甩到外圈压强高）；在任意固定半径 $r$ 上，沿竖直 $z$ 依然是**标准静水压**分布！
3. **经典体积守恒例题（p.38–39，必考！）**：半径 $R$ 的圆柱桶里原来静止水深 $H$，以角速度 $\omega$ 旋转后，中心最低处水深 $h_0$ 降了多少？
   - 令自由液面 $h(r) = \frac{r^2\omega^2}{2g} + h_0$，利用总体积守恒 $\pi R^2 H = \int_0^R 2\pi r h(r)\,dr = \frac{\pi R^4\omega^2}{4g} + \pi R^2 h_0$，化简得：
     $$\boxed{H - h_0 = \frac{R^2\omega^2}{4g}}$$
   - **超级好记的对称规律**：桶壁处最高液面与中心最低液面的总高差是 $\frac{R^2\omega^2}{2g}$，而原静止液面 $H$ 恰好切在**正中间**——**中心下降 $\frac{R^2\omega^2}{4g}$，边缘上升 $\frac{R^2\omega^2}{4g}$**！

---

## 6. 英文题干高频关键词速查

- *"Pascal's law / pressure at a point is independent of direction"* $\to$ 无剪应力时某点压强各向同性
- *"gage pressure vs. absolute pressure / pressure head"* $\to$ 表压以当地大气压为零点，绝对压强以真空为零点，水头 $h = \Delta p/(\rho g)$
- *"U-tube manometer / inclined manometer (sensitivity)"* $\to$ 跳点法下加 $+\gamma h$、上减 $-\gamma h$；倾斜管靠小倾角 $\alpha$ 放大读数长度 $L$ 提高灵敏度
- *"submerged plane surface / centroid ($C$) vs. center of pressure ($CP$)"* $\to$ $F_R = \gamma h_c A$，$y_R = y_c + \frac{I_{xc}}{y_c A} > y_c$（压力中心永远在形心下方）
- *"pressure prism / fictitious surfaces"* $\to$ 矩形面用三角形/长方体棱柱体积秒算；曲面用虚拟切割水体列 $\sum F = 0, \sum M = 0$
- *"buoyant force / center of buoyancy (CB) vs. center of gravity (CG)"* $\to$ $F_B = \gamma\forall_{\text{displaced}}$；完全淹没物体稳定条件为 CG 在 CB 下方；漂浮物体倾斜时 CB 会移动
- *"rigid-body acceleration / rigid-body rotation / isobars"* $\to$ 无相对运动故无剪应力；直线加速等压面斜率 $\frac{dz}{dy} = -\frac{a_y}{g+a_z}$；旋转液面抛物面 $z = \frac{r^2\omega^2}{2g} + h_0$，中心下降 $\frac{R^2\omega^2}{4g}$

---

## 7. 本章概念自测（模拟期末非计算题，共 8 题）

1. **核心概念**：装满水的两个容器底面积相同，一个是直圆柱，一个是上窄下宽的圆锥桶，装水高度完全相同。哪个容器底面的静水压强更大？
<details>
<summary>点击查看解析</summary>

**一样大！** 静止流体的压强只取决于深度和密度 ($p = p_{\text{atm}} + \rho g h$)，**与容器的形状完全无关**（水静力学悖论）。
</details>

2. **仪器原理**：为什么工程上测量**极小压差**时，常把普通 U 型测压计的一侧放斜做成**倾斜测压计 (inclined manometer)**？同时为什么测压计的管径不能太细？
<details>
<summary>点击查看解析</summary>

- **倾斜的原因**：同一微小压差对应的竖直高度差 $\Delta z$ 很小，放斜成小倾角 $\alpha$ 后，沿斜管的液柱移动距离 $L = \frac{\Delta z}{\sin\alpha} \gg \Delta z$，相当于把刻度拉长、大幅提高读数**灵敏度**。
- **管径不能太细的原因**：避免**毛细效应 (capillary rise/depression)** 引入额外的液面高度误差。
</details>

3. **高频易错题**：一块倾斜淹没在水下的平面闸门，静水总压力 $F_R$ 的作用点（压力中心 CP）是在几何形心 $C$ 的上方还是下方？如果把这块闸门整体继续往深水里放，CP 和 $C$ 之间的距离会变大还是变小？
<details>
<summary>点击查看解析</summary>

- **永远在形心 $C$ 下方**（$y_R = y_c + \frac{I_{xc}}{y_c A} > y_c$），因为越深压强越大，下半部分受力更大。
- **往深水里放时，两者距离变小**！因为偏移量 $\frac{I_{xc}}{y_c A}$ 的分母 $y_c$ 变大（物理上，在极深水下，闸门上下两端的相对压差占比越来越小，压强分布越来越接近均匀，所以 CP 逐渐逼近形心 $C$）。
</details>

4. **曲面思维**：求水下弧形闸门所受的静水总压力时，为什么要采用“虚拟平面切割法 (fictitious surfaces)”？水平分力 $F_H$ 和竖直分力 $F_V$ 的物理意义分别是什么？
<details>
<summary>点击查看解析</summary>

因为曲面上每一点的法向压强方向都不同，直接积分极其繁琐。切出一块紧贴曲面的液体列平衡后：
- **$F_H$** 等于曲面在**竖直平面上的投影面**所受的静水水平推力；
- **$F_V$** 等于曲面正上方（或下方虚拟延伸至液面）所对应水柱的**重量**（加顶面压力）。
</details>

5. **浮力稳定性**：一艘完全潜入水下的潜水艇，要保证俯仰/横滚稳定，它的重心 (CG) 和浮心 (CB) 应该谁在上、谁在下？如果是一艘漂浮在海面的宽体货轮，CG 高于 CB 就一定会翻船吗？
<details>
<summary>点击查看解析</summary>

- **完全潜入的潜水艇**：必须 **CB 在上、CG 在下**，这样倾斜时 $F_B$ 与 $W$ 形成回复力偶（否则必翻）。
- **漂浮的宽体货轮**：**不一定翻船！** 因为漂浮物体倾斜时，水下排开液体的形状会改变，导致**浮心 CB 向倾斜一侧横向移动**；只要宽船体让 CB 移得足够远，依然能产生把船扶正的回复力偶。
</details>

6. **刚体加速脑洞题**：一个敞口水箱正在运动，我们希望箱内水的**等压面全部变成竖直平面**（即 $\frac{dz}{dy} \to \infty$），应该给水箱施加怎样的加速度 $\mathbf{a} = (a_y, a_z)$？
<details>
<summary>点击查看解析</summary>

由等压面斜率 $\frac{dz}{dy} = -\frac{a_y}{g + a_z}$，要使斜率趋于无穷大，必须让 $a_z = -g$（**竖直向下自由落体**，抵消重力）且保持非零水平加速度 $a_y \ne 0$。
</details>

7. **旋转流体核心辨析**：把一桶水放在转盘上匀速旋转，稳定后速度分布为 $v(r) = \omega r$（越靠桶壁流速越快）。既然存在速度梯度 $\frac{dv}{dr} = \omega \ne 0$，为什么桶内流体依然**没有粘性剪应力**、可以用静力学方程求解？
<details>
<summary>点击查看解析</summary>

因为整桶水像一个固体一样以相同的角速度 $\omega$ 一起旋转：外圈流体虽然线速度更大，但它要走的圆周路径长度 ($2\pi r$) 也按同比例增大，因此**相邻流体微团之间没有相对变形/滑移**（剪应变率为 0）；同时向心加速度垂直于运动路径，不会产生剪切，所以粘性剪应力严格为 0。
</details>

8. **旋转液面直觉**：一个圆柱形水桶原本静止水深为 $H$，绕中心轴以角速度 $\omega$ 匀速旋转（水未溢出）。旋转稳定后，桶中心液面下降的高度与桶壁边缘液面上升的高度相比，哪个更大？
<details>
<summary>点击查看解析</summary>

**完全相等！** 抛物面总高差为 $\frac{R^2\omega^2}{2g}$，由圆柱体积守恒推出中心下降 $H - h_0 = \frac{R^2\omega^2}{4g}$，正好是总高差的一半，因此中心下降量与桶壁边缘上升量严格相等。
</details>
