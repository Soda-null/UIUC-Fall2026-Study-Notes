# ME 340 · Module 3 复习讲义：机械系统建模 — FBD、牛顿-欧拉、滚动与齿轮系

> **对应资料**：
> - 课程大纲：`FA26_ME340_Syllabus_08252026.pdf`（Unit 09：Elements of physical systems, FBD & Newton's 2nd law）
> - 核心作业与官方解答：`HW10.pdf`（Q1, Q3–Q6；Q2 刚体模态已归入 Module 2）· `HW10_Solutions.pdf`
> - 官方 Final 题库映射：`final_practice.pdf`（**#1–#33** 平动/转动/杆摆/滚球/滑轮 + **#44–#49** 齿轮系，占比超半壁江山！）
>
> **复习定位**：前面 Module 1–2 都是「题目直接给你运动方程，让你解」；从 Module 3 开始进入**建模 (Modeling)**——给你一张机械简图，让你自己画**受力图 (Free-Body Diagram, FBD)**、写运动学约束、消去未知内力（摩擦力、绳拉力、齿轮接触力），推导出正确的微分方程 (EOM)！

---

## 1. 先讲大白话：牛顿-欧拉建模的核心就怕一件事——正负号写反！

力学建模用到的物理定律其实极其简单：
- 平动 (Translation)：$\sum F = m\ddot{x}$
- 转动 (Rotation)：$\sum M_G = I_G\ddot{\theta}$（绕质心 $G$）或 $\sum M_O = I_O\ddot{\theta}$（绕**固定铰支座** $O$）

**考场上 90% 的丢分根本不是不会牛顿定律，而是下面 4 个具体卡点**：
1. 弹簧/阻尼在两块质量中间拉扯，**分不清哪边写正、哪边写负**；
2. 竖直悬挂系统，**搞不清重力 $mg$ 到底该写还是该消掉**；
3. 滚动圆盘或齿轮啮合处存在**未知的静摩擦力 $f$ / 齿面接触力 $F_c$**，不知道怎么靠运动学约束消掉它；
4. 齿轮跨轴折算时，**把半径比 $(R_1/R_2)^2$ 分子分母写反**！

下面我们把这 4 个痛点逐个彻底解决！

---

## 2. FBD 画图定正负号 3 步铁律 + 重力抵消规则

![FBD 画图定正负号与重力抵消规则](assets/m3_01_fbd_sign_rules.svg)

### 2.1 万能 3 步定正负号（零失误口诀）
画多质量块 FBD 时，大脑千万不要来回犹豫“万一 $x_1$ 比 $x_2$ 大怎么办”——**强制冻结一个标准画面**：
1. **假定所有坐标和速度都为正，且右边（或下面）的坐标大于左边**：
   $$x_2 > x_1 > 0, \qquad \dot{x}_2 > \dot{x}_1 > 0$$
2. **顺着这个画面画力箭头**：
   - **接地元件**（一端钉在墙上的弹簧 $k$ / 阻尼 $b$）：永远**反抗正运动方向**（箭头朝负方向，写 $-kx$、$-b\dot{x}$）；
   - **中间耦合元件**（夹在 $m_1$ 和 $m_2$ 之间）：既然 $x_2 > x_1$，中间弹簧/阻尼一定处于**被拉长**状态！所以它**把左块 $m_1$ 往右拉（$+$）**，**把右块 $m_2$ 往左拉（$-$）**！
3. **列 $\sum F = m\ddot{x}$，把所有含 $x, \dot{x}$ 的项移到等号左边**：
   - 3 秒自检：移完项后，**自己的位移和速度系数必须为正，别人（耦合项）的系数为负**（如 `HW10 Q1`：$m_1\ddot{x}_1 + (b_1+b_2)\dot{x}_1 - b_2\dot{x}_2 = 0$ ✓）！

### 2.2 竖直弹簧的重力 $mg$ 到底写不写？（`final_practice` 必考陷阱！）
盯紧英文题干里对坐标原点的定义：
- **情形 A：坐标从「静态平衡位置 (static equilibrium)」量起**（常见词 *"measured from static equilibrium"*）：
  - 平衡时弹簧早已预先伸长了 $\delta_{\text{st}}$，满足 $k\delta_{\text{st}} = mg$；
  - 运动后弹簧总力是 $k(\delta_{\text{st}} + x) = mg + kx$，与重力 $mg$ **精准抵消** $\implies$ **EOM 里彻底不出现 $mg$！**
- **情形 B：坐标从「弹簧自然原长 (relaxed / unstretched / free length)」量起**（例如 `HW10 Q3`）：
  - 没有静态预伸长来抵消重力 $\implies$ **必须老老实实保留 $mg$ 项在等号右边！**

### 2.3 必补考点（`final_practice` #15, #19）：给定端部位移输入 $z(t)$ 或 $\phi(t)$
有时候输入不是外力 $f(t)$，而是**弹簧另一端被人用手抓着按 $z(t)$ 移动**（比如汽车过减速带时轮胎底部的路面起伏 $z(t)$！）：
- 弹簧的真实伸长量是 $x - z(t)$，弹簧力是 $-k(x - z(t))$；
- 列完牛顿方程 $m\ddot{x} = -k(x - z) - b\dot{x}$，把已知输入 $z(t)$ 留在等号右边：
  $$m\ddot{x} + b\dot{x} + kx = kz(t)$$
- 同理，如果阻尼器另一端受位移输入 $z(t)$，右边就会多出 $+b\dot{z}(t)$（此时状态空间建模需特别小心，见 Midterm 1 范围）。

---

## 3. 刚体转动、杆摆与无滑移滚动（`final_practice` #20–#33）

### 3.1 必背转动惯量与平行轴定理 (Parallel-Axis Theorem)
绕距离质心 $G$ 为 $d$ 的固定转轴 $O$ 转动时：
$$I_O = I_G + m d^2$$

| 常见刚体 | 绕质心 $I_G$ | 绕端点/接触点 $I_O$ | 滚动物体等效质量 $m_{\text{eff}} = m + I_G/R^2$ |
| :--- | :--- | :--- | :--- |
| **细均匀杆 (Slender rod, $M, L$)** | $\frac{1}{12}ML^2$ | 端点：$\frac{1}{3}ML^2$ | — |
| **实心圆柱 / 圆盘 (Solid cylinder / disk)** | $\frac{1}{2}mR^2$ | 边缘接触点：$\frac{3}{2}mR^2$ | $\mathbf{\frac{3}{2}m}$ |
| **实心球体 (Solid sphere)** | $\frac{2}{5}mr^2$ | 边缘接触点：$\frac{7}{5}mr^2$ | $\mathbf{\frac{7}{5}m}$ |
| **薄圆环 (Thin hoop / ring)** | $mR^2$ | 边缘接触点：$2mR^2$ | $\mathbf{2m}$ |
| **质点 (Point bob, 距轴 $L$)** | $0$ | $mL^2$ | — |

- **杠杆臂小角弹簧/阻尼等效公式**（`final_practice` #22–#25, #33 超级高频！）：
  一根绕固定铰支座 $O$ 摆动的刚性杆，在距转轴 $a$ 处接了一根垂直于杆的弹簧 $k$（和阻尼 $b$）。小角度 $\theta$ 下：
  - 端点位移 $\approx a\theta$ $\implies$ 弹簧力 $F_k = k(a\theta)$ $\implies$ 对转轴 $O$ 的恢复力矩 $\tau_k = F_k \cdot a = \mathbf{k a^2 \theta}$！（阻尼力矩同理为 $\mathbf{b a^2 \dot{\theta}}$！）

### 3.2 无滑移滚动 (Rolling Without Slipping) 消去静摩擦力 $f$
一个圆盘/实心球在水平面或斜面上无滑移滚动，接触点一定存在**未知静摩擦力 $f$**（注意：千万不能写成 $\mu N$，它是靠约束反推出来的静摩擦！）。

**标准 2 步消元法（左图）**：
1. 写质心平动 + 绕质心转动 + 无滑移约束 $x = R\theta$（$\ddot{x} = R\ddot{\theta}$）：
   $$\begin{cases} m\ddot{x} = \sum F_{\text{外}} - f \\ I_G\ddot{\theta} = f\cdot R \implies f = \dfrac{I_G}{R}\ddot{\theta} = \dfrac{I_G}{R^2}\ddot{x} \end{cases}$$
2. 把 $f$ 代回第 1 式，**未知静摩擦力 $f$ 瞬间消失**：
   $$\boxed{\left(m + \frac{I_G}{R^2}\right)\ddot{x} = \sum F_{\text{外}}}$$
   - **例（`final_practice` #28：实心球在 $30^\circ$ 斜面上接弹簧 $k$ 滚动，从静平衡量起）**：$I_G = \frac{2}{5}mr^2 \implies \left(m + \frac{2}{5}m\right)\ddot{x} + kx = 0 \implies \frac{7}{5}m\ddot{x} + kx = 0$！
   - **特例提醒**：如果外力/弹簧不是作用在圆心，而是**缠绕在轮缘最高点**（比如距离接触点 $2R$，像 `HW11 Q1`），则力矩方程变成 $I_G\ddot{\theta} = fR + F_{\text{top}}R$，此时直接对**瞬时接触点 (IC)** 取矩 $\sum M_{\text{IC}} = I_{\text{IC}}\ddot{\theta}$（$I_{\text{IC}} = I_G + mR^2$）最省事，因为摩擦力 $f$ 过瞬心、力臂直接为 $0$！

![无滑移滚动与齿轮跨轴折算](assets/m3_02_rolling_and_gears.svg)

---

## 4. 齿轮系建模与跨轴折算 (Gear Trains & Reflected Parameters)

### 4.1 齿轮外啮合的两条铁律
假设两个外啮合齿轮（半径 $R_1, R_2$，惯量 $J_1, J_2$），**都取相同旋转方向（比如都顺时针）为正**：
1. **运动学约束（接触点线位移相等、旋转方向相反）**：
   $$R_1\theta_1 = -R_2\theta_2 \implies \theta_2 = -\frac{R_1}{R_2}\theta_1$$
   *(注：如果题目画的箭头本身就一顺一逆，即在接触点同向，则取正号 $R_1\theta_1 = +R_2\theta_2$！判断标准永远是：**看接触点处两个齿轮的箭头是否朝同一个切线方向**！)*
2. **接触力消元（牛顿第三定律：作用力与反作用力大小相等 $F_c$、方向相反）**：

![齿轮拆分受力图与接触力消元原理](assets/m3_04_gear_contact_fbd.svg)

   - Gear 1：$J_1\ddot{\theta}_1 = \tau_1 - F_c R_1 \implies \dfrac{J_1}{R_1}\ddot{\theta}_1 - \dfrac{\tau_1}{R_1} = -F_c$
   - Gear 2：$J_2\ddot{\theta}_2 = -b_2\dot{\theta}_2 - k_2\theta_2 - F_c R_2 \implies \dfrac{J_2}{R_2}\ddot{\theta}_2 + \dfrac{b_2}{R_2}\dot{\theta}_2 + \dfrac{k_2}{R_2}\theta_2 = -F_c$
   - **令两式相等（或相减）消去 $-F_c$**，再把 $\theta_2 = -\frac{R_1}{R_2}\theta_1$ 代入并移项同乘 $R_1$，立刻得到**跨轴折算到轴 1 的万能公式**：
     $$\boxed{\left[J_1 + J_2\left(\frac{R_1}{R_2}\right)^2\right]\ddot{\theta}_1 + \left[b_1 + b_2\left(\frac{R_1}{R_2}\right)^2\right]\dot{\theta}_1 + \left[k_1 + k_2\left(\frac{R_1}{R_2}\right)^2\right]\theta_1 = \tau_1 \mp \tau_2\left(\frac{R_1}{R_2}\right)}$$

> [!TIP]
> **防止把 $(R_1/R_2)^2$ 分子分母写反的 2 秒能量法自检！**
> 脑子里默念动能：$T_2 = \frac{1}{2}J_2\dot{\theta}_2^2$。因为 $\dot{\theta}_2 = -\left(\frac{R_1}{R_2}\right)\dot{\theta}_1$，代进去就是 $\frac{1}{2}\left[J_2\left(\frac{R_1}{R_2}\right)^2\right]\dot{\theta}_1^2$！
> - **口诀**：「把谁消掉，谁的半径就在**分母**！」（这里消掉 $\theta_2$ 保留 $\theta_1$，所以 $R_2$ 在分母！）

---

## 5. `HW10` 全套官方解法精讲（Q1, Q3, Q4, Q5, Q6）

*(注：`HW10 Q2` 飞轮-曲轴刚体模态与扭转角传递函数已完整精讲于 [Module 2 第 5.4 节](./Module_02_模态分析与调谐质量阻尼器_HW09.md)！)*

### 5.1 `HW10 Q1`：双质量阻尼弹簧系统 FBD 与矩阵方程
- 假定 $x_2 > x_1 > 0,\; \dot{x}_2 > \dot{x}_1 > 0$（见上方图 1）：
  - $m_1$：$m_1\ddot{x}_1 = -b_1\dot{x}_1 + b_2(\dot{x}_2 - \dot{x}_1) \implies m_1\ddot{x}_1 + (b_1+b_2)\dot{x}_1 - b_2\dot{x}_2 = 0$
  - $m_2$：$m_2\ddot{x}_2 = -b_2(\dot{x}_2 - \dot{x}_1) - kx_2 + f \implies m_2\ddot{x}_2 - b_2\dot{x}_1 + b_2\dot{x}_2 + kx_2 = f$
- 写成二阶矩阵形式：
  $$\begin{bmatrix} m_1 & 0 \\ 0 & m_2 \end{bmatrix}\begin{bmatrix} \ddot{x}_1 \\ \ddot{x}_2 \end{bmatrix} + \begin{bmatrix} b_1+b_2 & -b_2 \\ -b_2 & b_2 \end{bmatrix}\begin{bmatrix} \dot{x}_1 \\ \dot{x}_2 \end{bmatrix} + \begin{bmatrix} 0 & 0 \\ 0 & k \end{bmatrix}\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 0 \\ f \end{bmatrix}$$

### 5.2 `HW10 Q3`：双接触圆盘（无滑移）+ 竖直弹簧质量块
**系统**：两个半径均为 $R$、转动惯量 $J_1, J_2$ 的圆盘互相无滑移接触（$R\theta_1 = -R\theta_2 \implies \theta_2 = -\theta_1$）；盘 1 绳接弹簧 $k_1$，盘 2 绳通过弹簧 $k_2$ 吊着质量 $m$，质量 $m$ 下方还接接地弹簧 $k_3$（$x$ 从弹簧原长向下量起）。
- **列 5 条基本方程**（绳拉力 $T_1, T_2$，两盘切向接触力 $F$）：
  1. $T_1 = -k_1 R\theta_1$
  2. 盘 1：$J_1\ddot{\theta}_1 = (T_1 + F)R \implies \frac{J_1}{R}\ddot{\theta}_1 = T_1 + F$
  3. 盘 2：$J_2\ddot{\theta}_2 = (F - T_2)R$，代入 $\ddot{\theta}_2 = -\ddot{\theta}_1$ 得 $\frac{J_2}{R}\ddot{\theta}_1 = T_2 - F$
  4. 弹簧 $k_2$ 伸长量为 $x - R\theta_1$（因为盘 2 绳子下移量是 $-R\theta_2 = +R\theta_1$）：$T_2 = k_2(x - R\theta_1)$
  5. 质量 $m$（坐标从原长量起，**保留重力 $mg$！**）：
     $$m\ddot{x} = mg - k_2(x - R\theta_1) - k_3 x \implies m\ddot{x} + (k_2 + k_3)x - k_2 R\theta_1 = mg$$
- **消去未知内力 $F, T_1, T_2$**：把 (2) + (3) 立刻消掉 $+F$ 和 $-F$，再代 (1)、(4)：
  $$\frac{J_1 + J_2}{R}\ddot{\theta}_1 = T_1 + T_2 = -k_1 R\theta_1 + k_2(x - R\theta_1)$$
  $$\implies (J_1 + J_2)\ddot{\theta}_1 + (k_1 + k_2)R^2\theta_1 - k_2 R x = 0$$
  *(注：官方解答保留了除以 $R$ 的形式 $\frac{J_1+J_2}{R}\ddot{\theta}_1 + (k_1+k_2)R\theta_1 - k_2 x = 0$，两边同乘 $R$ 完全等价，且同乘 $R$ 后刚度矩阵自动对称！)*

### 5.3 `HW10 Q4`：史密森学会三齿轮 Logo 为什么卡死？
- 三个互相外啮合的齿轮组成闭环（半径 $R_1, R_2, R_3$），同转向定义下满足 3 条无滑移约束：
  $$R_1\theta_1 = -R_2\theta_2, \qquad R_2\theta_2 = -R_3\theta_3, \qquad R_3\theta_3 = -R_1\theta_1$$
- 依次代换：$R_1\theta_1 = -R_2\theta_2 = R_3\theta_3 = -R_1\theta_1 \implies 2R_1\theta_1 = 0 \implies \theta_1 = \theta_2 = \theta_3 = 0$！
- **结论**：任何**奇数个齿轮组成的闭环**都会机械死锁（acts as a rigid structure），根本转不动！

### 5.4 `HW10 Q5`：落体测圆盘转动惯量 $I$（消去恒定摩擦转矩 $M$）

![HW10 Q5 与 Q6 结构图](assets/m3_03_hw10_q5_q6_pipeline.svg)

1. 列出 4 条方程（设绳拉力 $T$，轴承恒定摩擦转矩 $M$，圆盘角加速度 $\beta$，重物加速度 $a$）：
   - 圆盘转动：$TR - M = I\beta$
   - 重物下落：$mg - T = ma \implies T = m(g - a)$
   - 无滑移约束：$a = \beta R \implies \beta = a/R$
   - 匀加速运动学（从静止落高 $h$ 用时 $t$）：$h = \frac{1}{2}at^2 \implies a = \frac{2h}{t^2}$
2. 把 $T, \beta, a$ 全代入圆盘方程，**把未知常数 $M$ 孤立到等号左边**：
   $$M = TR - I\beta = mR\left(g - \frac{2h}{t^2}\right) - \frac{2hI}{Rt^2}$$
3. 因为 $M$ 在两次实验 $(m_1, t_1)$ 与 $(m_2, t_2)$ 中保持恒定，令 $M_1 = M_2$ 消去 $M$：
   $$m_1 Rg - \frac{2hm_1 R}{t_1^2} - \frac{2hI}{Rt_1^2} = m_2 Rg - \frac{2hm_2 R}{t_2^2} - \frac{2hI}{Rt_2^2}$$
4. 移项把含 $I$ 的放一边、其余放另一边，两边同除以 $2h/R$ 即得证：
   $$I = \frac{(m_1 - m_2)g - 2h\!\left(\frac{m_1}{t_1^2} - \frac{m_2}{t_2^2}\right)}{2h\!\left(\frac{1}{t_1^2} - \frac{1}{t_2^2}\right)} R^2 \quad \blacksquare$$

### 5.5 `HW10 Q6`（Practice）：四齿轮 + 柔性轴 $k$ + 双阻尼 $b_1, b_2$
- **先数自由度**：4 个齿轮有 2 处刚性啮合约束（$R_1\theta_1 = -R_2\theta_2$，$R_3\theta_3 = -R_4\theta_4$），中间一根柔性轴 $k$ 隔开左右两对 $\implies$ **独立自由度只有 2 个（选 $\theta_1$ 和 $\theta_3$）**！
- **套用第 4 节跨轴折算公式（或按官方解答逐盘列方程消去接触力 $F_1, F_2$）**：
  - 注意柔性轴的扭转角是 $\theta_3 - \theta_2 = \theta_3 - \left(-\frac{R_1}{R_2}\theta_1\right) = \theta_3 + \frac{R_1}{R_2}\theta_1$（**负负得正！**）。
  - **左边对（折算到 $\theta_1$）**：
    $$\left[J_1 + J_2\left(\frac{R_1}{R_2}\right)^2\right]\ddot{\theta}_1 + k\frac{R_1}{R_2}\left(\frac{R_1}{R_2}\theta_1 + \theta_3\right) = \tau$$
    *(两边同除以 $R_1^2$ 就是官方解答第 9 页形式 $\left(\frac{J_1}{R_1^2}+\frac{J_2}{R_2^2}\right)\ddot{\theta}_1 + \frac{k}{R_2}\left(\frac{\theta_1}{R_2} + \frac{\theta_3}{R_1}\right) = \frac{\tau}{R_1^2}$！)*
  - **右边对（折算到 $\theta_3$）**：
    $$\left[J_3 + J_4\left(\frac{R_3}{R_4}\right)^2\right]\ddot{\theta}_3 + \left[b_1 + b_2\left(\frac{R_3}{R_4}\right)^2\right]\dot{\theta}_3 + k\left(\theta_3 + \frac{R_1}{R_2}\theta_1\right) = 0$$

---

## 6. 📌 本模块 Cheat Sheet 速抄清单

1. **FBD 定号口诀**：强制设 $x_2 > x_1 > 0,\; \dot{x}_2 > \dot{x}_1 > 0$；接地元件全朝负；中间弹簧/阻尼拉左块向正、拉右块向负；移项到左边后自己正、耦合负。
2. **重力 $mg$ 规则**：从 `static equilibrium` 量起 $\to$ **不写 $mg$**；从 `relaxed/free length` 量起 $\to$ **保留 $mg$**。
3. **转动惯量与平行轴**：$I_O = I_G + md^2$；细杆中点 $\frac{1}{12}ML^2$ / 端点 $\frac{1}{3}ML^2$；实心圆盘 $\frac{1}{2}mR^2$；实心球 $\frac{2}{5}mr^2$；杆上距轴 $a$ 弹簧等效扭转刚度 $ka^2$。
4. **无滑移滚动**：$\left(m + \frac{I_G}{R^2}\right)\ddot{x} = \sum F_{\text{外}}$（实心圆盘 $\frac{3}{2}m$，实心球 $\frac{7}{5}m$）；外力不在圆心时对瞬心取矩 $I_{\text{IC}} = I_G + mR^2$。
5. **齿轮折算到轴 1**（$R_1\theta_1 = -R_2\theta_2$）：消掉谁，谁的半径在分母！
   $$J_{\text{eq}} = J_1 + J_2\!\left(\frac{R_1}{R_2}\right)^2,\quad b_{\text{eq}} = b_1 + b_2\!\left(\frac{R_1}{R_2}\right)^2,\quad k_{\text{eq}} = k_1 + k_2\!\left(\frac{R_1}{R_2}\right)^2,\quad \tau_{\text{ref}} = \mp\tau_2\!\left(\frac{R_1}{R_2}\right)$$

---

## 7. 英文题干高频关键词速查

- *"measured from static equilibrium"* $\to$ 重力 $mg$ 与静伸长抵消，EOM 不写 $mg$
- *"relaxed / unstretched / free length"* $\to$ 必须保留重力 $mg$
- *"rolls without slipping"* $\to$ $x = R\theta$，必画静摩擦力 $f$ 并消元（或对瞬心取矩）
- *"ideal external mesh / pitch circles roll without slip"* $\to$ $r_1\theta_1 = -r_2\theta_2$，用接触力 $F_c$ 消元或直接折算
- *"prescribed displacement $z(t)$ at the end of spring $k$"* $\to$ 弹簧力 $k(x-z)$，移项得右侧强迫项 $+kz(t)$
- *"uniform slender rod pivoted at..."* $\to$ 查 $I_G = \frac{1}{12}ML^2$ + 平行轴定理 $I_O = I_G + Md^2$

---

## 8. 本章概念与实战自测（共 6 题，精准对标 `final_practice.pdf`）

1. **杠杆臂刚度（`final_practice` #22 变式）**：一根长 $L$、质量 $M$ 的均匀细杆绕中点 $O$ 转动，右端（距 $O$ 为 $L/2$）竖直连着一根刚度为 $k$ 的弹簧，水平为静平衡位置 $\theta=0$。写出小角度下的运动方程。
<details>
<summary>点击查看解析</summary>

绕中点转动惯量 $I_O = \frac{1}{12}ML^2$；右端小角度竖直位移 $\approx \frac{L}{2}\theta$，弹簧恢复力矩 $\tau_k = k\left(\frac{L}{2}\theta\right)\cdot\frac{L}{2} = \frac{kL^2}{4}\theta$；因为从静平衡量起无重力项，故：
$$\frac{1}{12}ML^2\ddot{\theta} + \frac{kL^2}{4}\theta = 0$$
</details>

2. **斜面滚球（`final_practice` #28）**：质量 $m$、半径 $r$ 的实心球在 $30^\circ$ 斜面上无滑移滚动，球心接一根沿斜面指向上的弹簧 $k$。从静平衡位置量起位移 $x$，写出 EOM。
<details>
<summary>点击查看解析</summary>

实心球 $I_G = \frac{2}{5}mr^2$，无滑滚动等效质量 $m_{\text{eff}} = m + \frac{I_G}{r^2} = \frac{7}{5}m$；坐标从静平衡量起，重力沿斜面分量 $mg\sin 30^\circ$ 与静伸长抵消，因此：
$$\frac{7}{5}m\ddot{x} + kx = 0$$
</details>

3. **齿轮折算防写反（`final_practice` #44）**：齿轮 1（$I_1, r_1$）受外力矩 $\tau_1(t)$，外啮合驱动齿轮 2（$I_2, r_2$），两齿轮同转向定义。消去 $\theta_2$，写出关于 $\theta_1$ 的单自由度 EOM。
<details>
<summary>点击查看解析</summary>

消掉 $\theta_2$ $\implies r_2$ 在分母！直接套折算公式：
$$\left[I_1 + I_2\left(\frac{r_1}{r_2}\right)^2\right]\ddot{\theta}_1 = \tau_1(t)$$
</details>

4. **齿轮系自由度判断（`final_practice` #48 vs #49）**：4 个齿轮中，齿轮 1–2 用轴相连，齿轮 2–3 外啮合，齿轮 3–4 用柔性轴 $K_2$ 相连。如果 1–2 之间的轴从**柔性轴 $K_1$** 换成**刚性轴**，系统的独立自由度从几个变成几个？
<details>
<summary>点击查看解析</summary>

- 1–2 为柔性轴时：1 独立、2–3 刚性啮合算 1 个、4 独立 $\implies$ **3 个自由度**；
- 1–2 换成刚性轴后：1–2–3 全部刚性锁死成 1 个自由度，4 通过柔性轴 $K_2$ 独立 $\implies$ 降为 **2 个自由度**！
</details>

5. **重力判断**：为什么 `HW10 Q3` 的最终方程 $m\ddot{x} + (k_2+k_3)x - k_2 R\theta_1 = mg$ 右边留着 $mg$，而 `final_practice` #31 的滑轮弹簧题右边没有 $mg$？
<details>
<summary>点击查看解析</summary>

看坐标原点定义！`HW10 Q3` 的 $x$ 从弹簧未拉伸的自然原长量起，重力没有被静态预伸长抵消，必须保留 $mg$；而从静平衡位置量起时，重力与弹簧静变形力正好抵消，EOM 变为齐次线性方程。
</details>

6. **位移输入建模（`final_practice` #15）**：质量 $m$ 挂在固定墙的弹簧 $k_1$ 与下方弹簧 $k_2$ 之间，如果下方弹簧 $k_2$ 的底端被强制按已知位移 $z(t)$ 上下移动，写出 $m$ 的运动方程（忽略重力）。
<details>
<summary>点击查看解析</summary>

$m\ddot{x} = -k_1 x - k_2(x - z(t)) \implies m\ddot{x} + (k_1 + k_2)x = k_2 z(t)$。
</details>
