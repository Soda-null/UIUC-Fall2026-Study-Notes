# ME 340 · Module 2 复习讲义：多自由度模态分析 (Modal Analysis) 与调谐质量阻尼器 (TMD)

> **对应资料**：
> - 课程大纲：`FA26_ME340_Syllabus_08252026.pdf`（Unit 08：Modal analysis）
> - 核心作业与解答：`HW09.pdf`（Q1–Q3）· `HW09_Solutions.pdf`
> - 刚体模态与扭转轴进阶衔接：`HW10.pdf`（Q2 全套）
> - 配套实验：`Lab5_handout.pdf`（Mode shapes & resonance）· `Lab6_handout.pdf`（Continuous beam 概念）
>
> **复习定位**：Midterm 2 之后的**第 2 块重头戏**，期末大题必考！在 Module 1 里我们算的是一阶状态矩阵的 $\det(A - \lambda I) = 0$；这一块直接对**二阶机械方程 $M\ddot{\mathbf{x}} + K\mathbf{x} = \mathbf{0}$** 算广义特征值 $\det(K - M\omega^2) = 0$，把 2-DOF 的固有频率、振型、初值叠加和 TMD 减振一次打通！

---

## 1. 先讲大白话：这一章到底在解决什么物理问题？

一个弹簧挂一个质量块（1-DOF），只有 **1 个**固有频率 $\omega_n = \sqrt{k/m}$，往哪儿拉都是同一种来回晃法。

但只要系统变成**两个质量块连在一起（2-DOF）**——比如两层教学楼、汽车车身与轮胎、或者飞轮与曲轴——两块肉彼此牵扯，你随便一推，它们的运动轨迹会乱七八糟、像拍频一样忽大忽小。

**模态分析 (Modal Analysis) 发现了一个惊人的物理规律**：
不管 2-DOF 系统平时晃得多乱，它骨子里都只藏着 **2 种极其单纯的“天生舞步”**，叫做**固有模态 (normal modes)**：
- **第 1 阶模态（低频 $\omega_1$）**：两个质量块通常**同向摆动 (in-phase)**，中间弹簧拉伸不大，费力少，所以频率低；
- **第 2 阶模态（高频 $\omega_2$）**：两个质量块通常**反向拉扯 (out-of-phase)**，中间弹簧被狠狠挤压拉伸，恢复力很大，所以频率高；
- **任意复杂的自由振动，都不过是这 2 种“天生舞步”按不同权重叠在一起跳**！

![模态振型物理直觉图](assets/m2_01_mode_shapes_intuition.svg)

---

## 2. 考场 4 大算术外挂（直接砍掉一半计算量！）

这一章满纸都是 $m, k, \omega^4$，硬算极易出错。用下面 4 招能把计算量压缩到极致：

### 2.1 「换元降次法」：告别 $m^2, k^2, \omega^4$！
算 $\det(K - M\omega^2) = 0$ 时，**永远先设无量纲纯数字变量**：
$$u = \frac{m\omega^2}{k} \qquad \Longleftrightarrow \qquad \omega = \sqrt{\frac{k}{m}u}$$
把所有 $k$ 提到矩阵外，只解一个**纯数字的一元二次方程**算出 $u_1, u_2$，最后一步再统一套上 $\sqrt{\frac{k}{m}u_i}$！

### 2.2 振型速写：只看第 1 行写最简整数，第 2 行心算验算！
把算出的 $u_i$（或 $\omega_i^2$）代回 $(K - M\omega_i^2)\mathbf{v} = \mathbf{0}$。因为行列式已经等于 $0$，**矩阵的两行必然成比例**（不成比例说明前面 $\omega_i$ 算错了！）：
- 盯住第 1 行 $[p\;\; q]$，直接用 Module 1 学过的**换位变号法**写出最简整数向量 $\mathbf{v} = \begin{bmatrix} -q \\ p \end{bmatrix}$ 或 $\begin{bmatrix} q \\ -p \end{bmatrix}$（约掉公因子、消掉分母）；
- 代入第 2 行心算确认 $= 0$ 即可！

> [!NOTE]
> 振型向量只表示**两块位移的相对比例和方向**，整体乘以任意非零常数（例如 $\begin{bmatrix}1\\-5\end{bmatrix}$ 和 $\begin{bmatrix}-1\\5\end{bmatrix}$）都是同一个振型，完全等价！

### 2.3 零初速度秒杀外挂（`HW09 Q3(c)` 必用！）
无阻尼 2-DOF 的完整自由振动通解有 4 个待定系数（2 个 $\cos$ + 2 个 $\sin$）：
$$\mathbf{x}(t) = \bigl(C_1\cos\omega_1 t + C_2\sin\omega_1 t\bigr)\mathbf{v}_1 + \bigl(C_3\cos\omega_2 t + C_4\sin\omega_2 t\bigr)\mathbf{v}_2$$
- **如果题干说** *"initial velocities are zero"*（$\dot{\mathbf{x}}(0) = \mathbf{0}$）：求导代 $t=0$ 必得 $C_2 = C_4 = 0$，**所有 $\sin$ 项直接消失**，只需解 2 元方程：
  $$\mathbf{x}(t) = C_1\cos(\omega_1 t)\mathbf{v}_1 + C_3\cos(\omega_2 t)\mathbf{v}_2, \qquad C_1\mathbf{v}_1 + C_3\mathbf{v}_2 = \mathbf{x}(0)$$
- **防遗漏！如果题干给了非零初速度 $\dot{\mathbf{x}}(0) \neq \mathbf{0}$**：不要慌！$\cos$ 和 $\sin$ 完全分开算：
  - $C_1, C_3$ 依然由初位移解：$C_1\mathbf{v}_1 + C_3\mathbf{v}_2 = \mathbf{x}(0)$；
  - $C_2, C_4$ 单独由初速度解：$(\omega_1 C_2)\mathbf{v}_1 + (\omega_2 C_4)\mathbf{v}_2 = \dot{\mathbf{x}}(0)$（注意每个 $\sin$ 求导都会掉出一个 **$\omega_i$**！）

### 2.4 分贝 (dB) 与线性倍数换算（`HW09 Q2` 必考！）
Bode 幅值图的纵坐标是 **dB**，而求正弦稳态振幅 $A_{\text{out}} = A_{\text{in}}\cdot |G(j\omega)|$ 必须转回**线性放大倍数 $|G(j\omega)|$**，千万不能把 dB 直接拿去乘输入振幅！
$$\text{dB} = 20\log_{10}|G(j\omega)| \qquad \Longleftrightarrow \qquad |G(j\omega)| = 10^{\text{dB}/20}$$

| 常见 dB 值 | $-20\text{ dB}$ | $0\text{ dB}$ | $+6\text{ dB}$ | $+7.51\text{ dB}$ | $+13.98\text{ dB}$ | $+20\text{ dB}$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **线性倍数 $\|G\|$** | $0.1$ | $1$ | $\approx 2.00$ | $\approx 2.37$ | $\approx 5.00$ | $10$ |

---

## 3. 核心理论一：广义特征值与模态叠加 (Generalized Eigenvalue & Superposition)

### 3.1 从 $M\ddot{\mathbf{x}} + K\mathbf{x} = \mathbf{0}$ 推出特征方程
无阻尼、无外力的 2-DOF 系统写成矩阵方程：
$$M\ddot{\mathbf{x}}(t) + K\mathbf{x}(t) = \mathbf{0}$$
假设两个质量块以同一频率 $\omega$ 做同步简谐运动 $\mathbf{x}(t) = \mathbf{v}\cos(\omega t + \phi)$，求两次导数得 $\ddot{\mathbf{x}} = -\omega^2\mathbf{v}\cos(\omega t + \phi)$，代回并消掉非零的 $\cos(\omega t + \phi)$：
$$\bigl(K - M\omega^2\bigr)\mathbf{v} = \mathbf{0}$$
想要系统真正在动（$\mathbf{v} \neq \mathbf{0}$），系数矩阵必须奇异：
$$\boxed{\det\bigl(K - M\omega^2\bigr) = 0}$$
1. 解出两个 $\omega^2 \ge 0$，开平方（取非负值）得**模态/固有频率 (modal / natural frequencies)** $\omega_1 \le \omega_2$；
2. 分别代回 $(K - M\omega_i^2)\mathbf{v}_i = \mathbf{0}$ 得对应**模态振型 (mode shapes)** $\mathbf{v}_1, \mathbf{v}_2$。

### 3.2 特殊必考情形：刚体模态 (Rigid-Body Mode, $\omega = 0$)
如果两个物体之间有弹簧相连，但**没有任何弹簧接到固定墙面上**（无约束自由系统，例如 `HW10 Q2` 飞轮-曲轴、太空中的两节火箭）：
- 刚度矩阵必形如 $K = \begin{bmatrix} k & -k \\ -k & k \end{bmatrix}$，明显满足 $\det(K) = 0$；
- 解 $\det(K - M\omega^2) = 0$ 必然解出一个 **$\omega_1 = 0$**，对应振型永远是 **$\mathbf{v}_1 = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$**！
- **物理意义**：两个物体以完全相同的位移/转角一起整体平移或匀速转动，中间弹簧根本没形变，恢复力为 $0$，所以振荡频率是 $0$！
- 而第 2 阶模态 $\omega_2 > 0$ 满足**总动量（或角动量）守恒**：$m_1 v_{21} + m_2 v_{22} = 0$（两物体反向晃动，质心不动！）。

---

## 4. 核心理论二：2-DOF 传递函数矩阵与调谐质量阻尼器 (TMD)

### 4.1 2-DOF 强迫系统万能求传递函数法（不需要背长公式！）
只要系统是带阻尼、带外力的二自由度矩阵方程：
$$M\ddot{\mathbf{x}} + B\dot{\mathbf{x}} + K\mathbf{x} = \mathbf{f}(t)$$
在零初值下直接两边做 Laplace 变换（$\ddot{\mathbf{x}}\to s^2\mathbf{X}(s),\; \dot{\mathbf{x}}\to s\mathbf{X}(s)$），合成一个 $2\times 2$ 代数方程：
$$\underbrace{\bigl(Ms^2 + Bs + K\bigr)}_{P(s)}\mathbf{X}(s) = \mathbf{F}(s) \implies \boxed{\mathbf{X}(s) = P(s)^{-1}\mathbf{F}(s)}$$
套官方表给的 **$2\times 2$ 矩阵求逆公式**（主对角互换、副对角变号、除以行列式），30 秒就能把任何坐标（或相对位移 $d = [-1\;\;1]\mathbf{X}$）的传递函数一步算出来！

### 4.2 TMD（调谐质量阻尼器）为什么能大幅减振？
在主结构 $(m_1, b_1, k_1)$ 上挂一个只有主质量 $5\%$ 左右的小副系统 $(m_2, b_2, k_2)$（就像台北 101 大楼顶部的 660 吨大钢球！），运动方程为：
$$\begin{bmatrix} m_1 & 0 \\ 0 & m_2 \end{bmatrix}\begin{bmatrix} \ddot{x} \\ \ddot{y} \end{bmatrix} + \begin{bmatrix} b_1+b_2 & -b_2 \\ -b_2 & b_2 \end{bmatrix}\begin{bmatrix} \dot{x} \\ \dot{y} \end{bmatrix} + \begin{bmatrix} k_1+k_2 & -k_2 \\ -k_2 & k_2 \end{bmatrix}\begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} f \\ 0 \end{bmatrix}$$
套上面的 $P(s)^{-1}\mathbf{F}(s)$，主质量位移 $X(s)$ 对外力 $F(s)$ 的传递函数是：
$$G_2(s) = \frac{X(s)}{F(s)} = \frac{m_2 s^2 + b_2 s + k_2}{\bigl(m_1 s^2 + (b_1+b_2)s + k_1+k_2\bigr)(m_2 s^2 + b_2 s + k_2) - (b_2 s + k_2)^2}$$

> [!IMPORTANT]
> **TMD 物理直觉（高频简答题必背！）**：
> 盯住 $G_2(s)$ 的**分子** $m_2 s^2 + b_2 s + k_2$！当外力频率刚好等于小副系统的固有频率 $\omega_{\text{TMD}} = \sqrt{k_2/m_2}$ 时（如果是无阻尼副系统 $b_2=0$，分子直接 $= 0$！），**副质量 $m_2$ 会剧烈反相晃动产生一个与外力等大反向的弹簧力，把主质量 $m_1$ 的振动彻底“吸走”**——在 Bode 图上表现为把主结构原本那根冲天尖峰劈成**中间一个反共振深谷 (anti-resonance notch) + 左右两个矮得多的双峰**！

![TMD Bode 幅频对比与反共振减振原理](assets/m2_02_tmd_bode_antiresonance.svg)

---

## 5. 完整逐行手算精讲（`HW09` Q1–Q3 + `HW10` Q2 刚体模态全套）

### 5.1 `HW09 Q1`：两层楼建筑（非对称 $K$ 矩阵照样算！）
**题目**：$m_1\ddot{x}_1 + k_{11}x_1 - k_{12}x_2 = 0,\;\; m_2\ddot{x}_2 - k_{21}x_1 + k_{22}x_2 = 0$，其中 $m_1 = m,\; m_2 = \frac{2}{3}m,\; k_{11}=\frac{11k}{5},\; k_{12}=\frac{16k}{5},\; k_{21}=\frac{k}{5},\; k_{22}=\frac{6k}{5}$。求固有频率与振型。

- **(a) 求固有频率（套换元法 $u = \frac{m\omega^2}{k}$！）**：
  $$M = \begin{bmatrix} m & 0 \\ 0 & \frac{2}{3}m \end{bmatrix},\quad K = \begin{bmatrix} \frac{11k}{5} & -\frac{16k}{5} \\[4pt] -\frac{k}{5} & \frac{6k}{5} \end{bmatrix} \implies K - M\omega^2 = k\begin{bmatrix} \frac{11}{5} - u & -\frac{16}{5} \\[4pt] -\frac{1}{5} & \frac{6}{5} - \frac{2}{3}u \end{bmatrix}$$
  令行列式为 $0$：
  $$\left(\frac{11}{5} - u\right)\left(\frac{6}{5} - \frac{2}{3}u\right) - \frac{16}{25} = 0$$
  展开化简（各项同乘 $75$ 去分母最快！）：
  $$\frac{2}{3}u^2 - \frac{8}{3}u + 2 = 0 \implies u^2 - 4u + 3 = (u-1)(u-3) = 0 \implies u_1 = 1,\;\; u_2 = 3$$
  换回 $\omega = \sqrt{\frac{k}{m}u}$：
  $$\omega_1 = \sqrt{\frac{k}{m}}, \qquad \omega_2 = \sqrt{\frac{3k}{m}}$$

- **(b) 求两个振型向量**：
  - **$u_1 = 1$（$\omega_1 = \sqrt{k/m}$）**：第 1 行是 $\left[\frac{11}{5}-1,\;\; -\frac{16}{5}\right] = \left[\frac{6}{5},\;\; -\frac{16}{5}\right]$，即 $6A_1 - 16A_2 = 0 \implies 3A_1 = 8A_2$，取最简整数：
    $$\mathbf{v}_1 = \begin{bmatrix} 8 \\ 3 \end{bmatrix} \qquad \text{(第 2 行验算：}-\frac{1}{5}(8) + (\frac{6}{5}-\frac{2}{3})(3) = -\frac{8}{5} + \frac{8}{5} = 0\;\checkmark\text{)}$$
  - **$u_2 = 3$（$\omega_2 = \sqrt{3k/m}$）**：第 1 行是 $\left[\frac{11}{5}-3,\;\; -\frac{16}{5}\right] = \left[-\frac{4}{5},\;\; -\frac{16}{5}\right]$，即 $-4A_1 - 16A_2 = 0 \implies A_1 = -4A_2$，取最简整数：
    $$\mathbf{v}_2 = \begin{bmatrix} -4 \\ 1 \end{bmatrix} \qquad \text{(第 2 行验算：}-\frac{1}{5}(-4) + (\frac{6}{5}-2)(1) = \frac{4}{5} - \frac{4}{5} = 0\;\checkmark\text{)}$$

---

### 5.2 `HW09 Q2`：调谐质量阻尼器 (TMD) 完整推导与减振计算
- **(a) 单自由度原系统**（$m_1=2,\; b_1=0.2,\; k_1=2$）：
  1. 传递函数：$G_1(s) = \frac{X_1(s)}{F(s)} = \frac{1}{2s^2 + 0.2s + 2} = \frac{0.5}{s^2 + 0.1s + 1}$。
  2. 读出标准参数：$\omega_n = \sqrt{k_1/m_1} = \sqrt{2/2} = 1\text{ rad/s}$；$2\zeta\omega_n = 0.1 \implies \zeta = 0.05$。
  3. **谐振频率（警惕 Mid 2 隐藏坑：是 $\sqrt{1 - 2\zeta^2}$ 不是 $\sqrt{1-\zeta^2}$！）**：
     $$\omega_r = \omega_n\sqrt{1 - 2\zeta^2} = 1\cdot\sqrt{1 - 2(0.05)^2} = \sqrt{0.995} \approx 0.9975\text{ rad/s}$$
  4. **最大放大倍数（注意分子有直流增益 $1/k_1 = 0.5$！）**：
     $$|G_1(j\omega_r)| = \frac{1/k_1}{2\zeta\sqrt{1-\zeta^2}} = \frac{0.5}{2(0.05)\sqrt{1 - 0.05^2}} \approx 5.006 \approx 13.99\text{ dB}$$
  5. 当输入为 $f(t) = \sin(\omega t)$（输入幅值 $1$）时，在 $\omega = \omega_r \approx 1\text{ rad/s}$ 处输出最大振幅：
     $$A_1 = 1\cdot |G_1(j\omega_r)| \approx 5.0\text{ cm}$$

- **(b) 加装 TMD 后**（$m_2=0.1,\; b_2=0.03,\; k_2=0.08$）：
  1. 零初值 Laplace 变换写出 2 条方程：
     $$\begin{cases} \bigl(m_1 s^2 + (b_1+b_2)s + k_1+k_2\bigr)X(s) - (b_2 s + k_2)Y(s) = F(s) \\ -(b_2 s + k_2)X(s) + (m_2 s^2 + b_2 s + k_2)Y(s) = 0 \end{cases}$$
  2. 由第 2 式解出 $Y(s) = \frac{b_2 s + k_2}{m_2 s^2 + b_2 s + k_2}X(s)$ 代回第 1 式整理即得：
     $$G_2(s) = \frac{X(s)}{F(s)} = \frac{m_2 s^2 + b_2 s + k_2}{\bigl(m_1 s^2 + (b_1+b_2)s + k_1+k_2\bigr)(m_2 s^2 + b_2 s + k_2) - (b_2 s + k_2)^2}$$
     *(注：代入数值时第 1 个括号是 $2s^2 + 0.23s + 2.08$，官方解答文本第 5 页把 $m_1=2$ 笔误少写了个 2，但下方 Python 代码用的是正确值。)*
  3. **Bode 读图与减振百分比**：
     - 精确 Bode 图显示 $G_2(s)$ 最高峰值从 $13.99\text{ dB}$ 骤降至 **$7.51\text{ dB}$**（官方手估约 $7.0\text{ dB}$）；
     - 先把 dB 转线性倍数：$A_2 = 10^{7.51/20} \approx 2.37\text{ cm}$；
     - 振幅比 $A_2/A_1 \approx 2.37/5.01 \approx 0.474$，**最大振幅削减了 $\frac{5.01 - 2.37}{5.01}\times 100\% \approx 52.6\%$**！

---

### 5.3 `HW09 Q3`：双质量弹簧链 + 三种初值模态叠加（期末最经典大题！）
**题目**：$\begin{bmatrix}5m & 0 \\ 0 & m\end{bmatrix}\begin{bmatrix}\ddot{x}\\\ddot{y}\end{bmatrix} + \begin{bmatrix}7k & -2k \\ -2k & 3k\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix} = \begin{bmatrix}0\\0\end{bmatrix}$，已知一个模态频率为 $\omega_1 = \sqrt{k/m}$。

- **(a) 求另一模态频率 $\omega_2$**（设 $u = \frac{m\omega^2}{k}$）：
  $$\det\begin{bmatrix} 7 - 5u & -2 \\ -2 & 3 - u \end{bmatrix} = (7-5u)(3-u) - 4 = 5u^2 - 22u + 17 = (u - 1)(5u - 17) = 0$$
  *(小技巧：题目白送了 $u_1 = 1$，用韦达定理两根之积 $u_1 u_2 = \frac{17}{5}$ 直接 1 秒秒杀 $u_2 = \frac{17}{5}$！)*
  $$\implies \omega_2 = \sqrt{\frac{17k}{5m}}$$

- **(b) 求两个振型向量**：
  - **$u_1 = 1$**：$K - M\omega_1^2 = k\begin{bmatrix}2 & -2 \\ -2 & 2\end{bmatrix} \implies 2v_1 - 2v_2 = 0 \implies \mathbf{v}_1 = \begin{bmatrix}1 \\ 1\end{bmatrix}$（同向等幅，中间弹簧不伸缩！）
  - **$u_2 = \frac{17}{5}$**：第 1 行 $[7 - 17,\;\; -2] = [-10,\;\; -2] \implies -10v_1 - 2v_2 = 0 \implies v_2 = -5v_1 \implies \mathbf{v}_2 = \begin{bmatrix}1 \\ -5\end{bmatrix}$（反向，小质量摆幅大 5 倍！）

- **(c) 取 $k=2,\; m=1$，零初速度下求 3 组初值的 $\mathbf{x}(t)$**：
  此时 $\omega_1 = \sqrt{2}$，$\omega_2 = \sqrt{\frac{34}{5}}$。因为初速度全为 $0$，套**零初速度外挂**（$C_2 = C_4 = 0$）：
  $$\begin{bmatrix} x(t) \\ y(t) \end{bmatrix} = C_1\cos(\sqrt{2}t)\begin{bmatrix} 1 \\ 1 \end{bmatrix} + C_3\cos\!\left(\sqrt{\frac{34}{5}}t\right)\begin{bmatrix} 1 \\ -5 \end{bmatrix}$$
  代入 $t = 0$ 得极简方程组 $\begin{cases} C_1 + C_3 = x(0) \\ C_1 - 5C_3 = y(0) \end{cases}$：
  1. **$\mathbf{x}(0) = \begin{bmatrix}-1 \\ 5\end{bmatrix}$**（刚好是 $-1\cdot\mathbf{v}_2$！）：解得 $C_1 = 0,\; C_3 = -1$ $\implies$ **纯第 2 阶模态**：
     $$\begin{bmatrix} x(t) \\ y(t) \end{bmatrix} = \begin{bmatrix} -\cos\!\left(\sqrt{\frac{34}{5}}t\right) \\[6pt] 5\cos\!\left(\sqrt{\frac{34}{5}}t\right) \end{bmatrix}$$
  2. **$\mathbf{x}(0) = \begin{bmatrix}1 \\ 1\end{bmatrix}$**（刚好是 $+1\cdot\mathbf{v}_1$！）：解得 $C_1 = 1,\; C_3 = 0$ $\implies$ **纯第 1 阶模态**：
     $$\begin{bmatrix} x(t) \\ y(t) \end{bmatrix} = \begin{bmatrix} \cos(\sqrt{2}t) \\ \cos(\sqrt{2}t) \end{bmatrix}$$
  3. **$\mathbf{x}(0) = \begin{bmatrix}0 \\ 6\end{bmatrix}$**（一般初值）：解 $C_1+C_3=0,\; C_1-5C_3=6 \implies C_1=1,\; C_3=-1$ $\implies$ **双模态叠加**：
     $$\begin{bmatrix} x(t) \\ y(t) \end{bmatrix} = \begin{bmatrix} \cos(\sqrt{2}t) - \cos\!\left(\sqrt{\frac{34}{5}}t\right) \\[6pt] \cos(\sqrt{2}t) + 5\cos\!\left(\sqrt{\frac{34}{5}}t\right) \end{bmatrix}$$

![HW09 Q3(c) 三组初值波形对比](assets/m2_03_modal_superposition_hw09q3.svg)

---

### 5.4 `HW10 Q2`（进阶压轴整合）：飞轮-曲轴刚体模态 + 扭转角传递函数
**题目**：飞轮 $J_1 = 4$、曲轴 $J_2 = 1$ 由扭转弹簧 $k = 2$ 连接（无接地弹簧），力矩 $\tau$ 作用于曲轴 $J_2$。定义轴的相对扭转角 $d(t) = \theta_2(t) - \theta_1(t)$。

- **(a) 矩阵方程 $J\ddot{\Theta} + K\Theta = \mu\tau$**：
  $$\begin{bmatrix} 4 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} \ddot{\theta}_1 \\ \ddot{\theta}_2 \end{bmatrix} + \begin{bmatrix} 2 & -2 \\ -2 & 2 \end{bmatrix}\begin{bmatrix} \theta_1 \\ \theta_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 1 \end{bmatrix}\tau$$
- **(b)–(c) 模态频率与振型**：
  $$\det(K - J\omega^2) = (2 - 4\omega^2)(2 - \omega^2) - 4 = 4\omega^4 - 10\omega^2 = 2\omega^2(2\omega^2 - 5) = 0$$
  - $\omega_1 = 0$（**刚体模态！**），$\mathbf{v}_1 = \begin{bmatrix}1 \\ 1\end{bmatrix}$（整体同速转，轴不拧）；
  - $\omega_2 = \sqrt{\frac{5}{2}}$，$\mathbf{v}_2 = \begin{bmatrix}1 \\ -4\end{bmatrix}$（两盘反向拧轴，满足角动量守恒 $4(1)+1(-4)=0$ ✓）。
- **(d) 相对扭转角传递函数 $\hat{d}(s)/\hat{\tau}(s)$**：
  $$Js^2 + K = \begin{bmatrix} 4s^2+2 & -2 \\ -2 & s^2+2 \end{bmatrix}, \qquad \det(Js^2+K) = 4s^4 + 10s^2 = s^2(4s^2 + 10)$$
  $$(Js^2+K)^{-1}\mu = \frac{1}{s^2(4s^2+10)}\begin{bmatrix} s^2+2 & 2 \\ 2 & 4s^2+2 \end{bmatrix}\begin{bmatrix} 0 \\ 1 \end{bmatrix} = \frac{1}{s^2(4s^2+10)}\begin{bmatrix} 2 \\ 4s^2+2 \end{bmatrix}$$
  左乘选择器 $d = [-1\;\; 1]\Theta$：
  $$\frac{\hat{d}(s)}{\hat{\tau}(s)} = \frac{-2 + (4s^2+2)}{s^2(4s^2+10)} = \frac{4s^2}{s^2(4s^2+10)} = \frac{1}{s^2 + \frac{5}{2}}$$
  *(漂亮！分子分母的 $s^2$ 完美抵消——因为相对扭转角 $d=\theta_2-\theta_1$ 完全感觉不到整体刚体旋转！)*
- **(e) 脉冲力矩 $\tau(t) = \delta(t)$ 时的最大扭转角**：
  $$\hat{d}(s) = \frac{1}{s^2 + \frac{5}{2}} \xrightarrow{\mathcal{L}^{-1}} d(t) = \sqrt{\frac{2}{5}}\sin\!\left(\sqrt{\frac{5}{2}}\,t\right) \implies d_{\max} = \sqrt{\frac{2}{5}} \approx 0.632\text{ rad}$$
- **(g) 正弦力矩 $\tau(t) = 10\cos(0.5t)$ 时的稳态响应**：
  代入 $s = j0.5$：$G(j0.5) = \frac{1}{(j0.5)^2 + 2.5} = \frac{1}{-0.25 + 2.5} = \frac{4}{9}$（正实数 $\implies$ 相角 $0^\circ$）：
  $$d_{ss}(t) = 10 \cdot \frac{4}{9}\cos(0.5t) = \frac{40}{9}\cos(0.5t) \approx 4.44\cos(0.5t)$$

---

## 6. 查漏补缺：`HW09` 没直接考、但 `Lab 5` / 课堂覆盖的 4 个隐藏考点

为了确保 Unit 08 零遗漏，对照 `Lab5_handout.pdf` 与课程标准内容，补齐下面 4 条高频概念与验算技巧：

1. **振型 $M$-正交性 ($M$-Orthogonality) —— 对称系统的 2 秒振型验算神技！**
   - 当质量矩阵 $M$ 和刚度矩阵 $K$ 都**对称**且 $\omega_1 \neq \omega_2$ 时，两阶振型一定满足：
     $$\mathbf{v}_1^\top M \mathbf{v}_2 = 0, \qquad \mathbf{v}_1^\top K \mathbf{v}_2 = 0$$
   - **考场秒验算**：`HW09 Q3` 中 $M=\operatorname{diag}(5m,m)$，$\mathbf{v}_1=[1,1]^\top, \mathbf{v}_2=[1,-5]^\top \implies \mathbf{v}_1^\top M \mathbf{v}_2 = 5m(1)(1) + m(1)(-5) = 0$ ✓！（`HW10 Q2`：$4(1)(1)+1(1)(-4)=0$ ✓！注意 `HW09 Q1` 题干给的 $K$ 非对称，不适用。）
   - 若令模态矩阵 $\Phi = [\mathbf{v}_1\;\; \mathbf{v}_2]$ 并换元 $\mathbf{x} = \Phi\mathbf{q}$，原二阶矩阵方程直接**解耦**为两条独立标量二阶方程 $\tilde{m}_i\ddot{q}_i + \tilde{k}_i q_i = 0$（其中 $\tilde{M}=\Phi^\top M\Phi,\; \tilde{K}=\Phi^\top K\Phi$ 均为对角阵）。

2. **2-DOF 脉冲输入 $\Longleftrightarrow$ 初速度跳变 (`Lab 5` eq. 16)**
   - 对 $M\ddot{\mathbf{x}} + C\dot{\mathbf{x}} + K\mathbf{x} = \mathbf{f}(t)$ 在 $t=0$ 施加瞬时脉冲力 $\mathbf{I}_0\delta(t)$，等价于**零外力、零初位移，但速度瞬间跳变**：
     $$M\,\dot{\mathbf{x}}(0^+) = \mathbf{I}_0 \implies \dot{\mathbf{x}}(0^+) = M^{-1}\mathbf{I}_0$$
   - 无阻尼时直接激发出纯 $\sin$ 组合自由响应：$\mathbf{x}(t) = C_2\sin(\omega_1 t)\mathbf{v}_1 + C_4\sin(\omega_2 t)\mathbf{v}_2$。

3. **双模态叠加响应何时是严格周期函数？(`Lab 5` p. 74 概念判断！)**
   - 若两阶模态同时被激发（系数都非零），叠加解 $\mathbf{x}(t) = \mathbf{v}_1 A_1\cos(\omega_1 t-\theta_1) + \mathbf{v}_2 A_2\cos(\omega_2 t-\theta_2)$ **是周期函数 (periodic)，当且仅当频率比 $\omega_1 / \omega_2$ 是有理数 (rational number)**！
   - 例如 `HW09 Q3` 中 $\omega_1/\omega_2 = \sqrt{5/17}$ 是无理数，因此 Case 3（双模态叠加）的轨迹永远不会精确重复（属于准周期运动）。

4. **2-DOF 小阻尼正弦强迫共振图像 (`Lab 5` eqs. 22–25 & Fig. 6)**
   - 施加简谐外力 $\mathbf{f}(t) = \mathbf{B}e^{j\omega t}$ 时，稳态复振幅满足：
     $$\bigl(K - M\omega^2 + j\omega C\bigr)\mathbf{A} = \mathbf{B}$$
   - **远离共振**（阻尼很小时）：$\mathbf{A} \approx (K - M\omega^2)^{-1}\mathbf{B}$；
   - **靠近某阶固有频率 $\omega \approx \omega_i$ 时**：幅频响应在 $\omega_1$ 和 $\omega_2$ 处各出现一个**共振峰**，且共振瞬间两个质量块的**振幅比和相位关系（同相/反相）几乎完全复刻对应的第 $i$ 阶振型 $\mathbf{v}_i$**！

---

## 7. 顺手防突袭：`Lab 6` 连续梁模态概念（3 句话保底）

在 `Lab 6`（Continuous Systems）里把离散 2-DOF 推广到了**连续弹性梁 (Euler-Bernoulli beam)** $\rho\frac{\partial^2 y}{\partial t^2} + EI\frac{\partial^4 y}{\partial x^4} = f(x,t)$：
1. 离散 $n$-DOF 有 $n$ 个固有频率和 $n$ 个振型；**连续梁有无穷多个自由度 $\implies$ 无穷多个固有频率 $\omega_1 < \omega_2 < \omega_3 < \cdots$ 和连续振型函数 $\gamma_n(x)$**（节点数随阶数递增）。
2. 两类典型边界条件 (Boundary Conditions)：
   - **两端固支 (Clamped-Clamped)**：两端位移和斜率都为 0（$y=0,\;\frac{\partial y}{\partial x}=0$ at $x=0,\ell$）；
   - **悬臂梁 (Cantilevered，左固右自由)**：左端 $y=0,\;\frac{\partial y}{\partial x}=0$；右端弯矩和剪力为 0（$\frac{\partial^2 y}{\partial x^2}=0,\;\frac{\partial^3 y}{\partial x^3}=0$ at $x=\ell$）。
3. 在 Bode 图上表现为**一连串间隔拉开的共振峰**，每个峰对应一阶梁模态！

---

## 8. 📌 本模块 Cheat Sheet 速抄清单

> 官方 `Reference_Midterm2.pdf` 给了 $\omega_r = \omega_n\sqrt{1-2\zeta^2}$ 和 $2\times 2$ 求逆，**但完全没给以下模态分析与 TMD 核心公式**——直接进 Cheat Sheet Page 4：

1. **模态频率与振型**：$M\ddot{\mathbf{x}}+K\mathbf{x}=\mathbf{0} \implies \det(K - M\omega^2)=0$（**先换元 $u=\frac{m\omega^2}{k}$**），代回 $(K-M\omega_i^2)\mathbf{v}_i=\mathbf{0}$ 盯第 1 行换位变号写整数振型。
2. **自由振动通解（含非零初速度！）**：
   $$\mathbf{x}(t) = \bigl(C_1\cos\omega_1 t + C_2\sin\omega_1 t\bigr)\mathbf{v}_1 + \bigl(C_3\cos\omega_2 t + C_4\sin\omega_2 t\bigr)\mathbf{v}_2$$
   - $C_1\mathbf{v}_1 + C_3\mathbf{v}_2 = \mathbf{x}(0)$；$(\omega_1 C_2)\mathbf{v}_1 + (\omega_2 C_4)\mathbf{v}_2 = \dot{\mathbf{x}}(0)$（**零初速时直接 $C_2=C_4=0$**！）。
3. **刚体模态**：无接地弹簧 $\implies \det(K)=0 \implies \omega_1=0,\; \mathbf{v}_1=[1,\;1]^T$；第 2 阶满足 $m_1 v_{21} + m_2 v_{22} = 0$。
4. **2-DOF 传递函数矩阵**：$(Ms^2 + Bs + K)\mathbf{X}(s) = \mathbf{F}(s) \implies \mathbf{X}(s) = P(s)^{-1}\mathbf{F}(s)$；TMD 分子为 $m_2 s^2 + b_2 s + k_2$（反共振吸能）。
5. **Bode 换算 & 减振率**：$|G| = 10^{\text{dB}/20}$，二阶峰值 $|G(j\omega_r)| = \frac{1/k}{2\zeta\sqrt{1-\zeta^2}}$，减振率 $\frac{A_1 - A_2}{A_1}\times 100\%$。

---

## 9. 英文题干高频关键词速查

- *"Determine the natural / modal frequencies and mode shape vectors"* $\to$ 解 $\det(K - M\omega^2)=0$ 与 $(K - M\omega_i^2)\mathbf{v}_i=\mathbf{0}$
- *"Sketch the configuration / motion for each mode"* $\to$ 画同向 (in-phase) vs 反向 (out-of-phase) 箭头并标出相对比例
- *"Assume initial velocities are zero"* $\to$ 立即令 $\sin$ 项系数 $C_2 = C_4 = 0$
- *"Tuned-mass damper (TMD) / vibration absorber"* $\to$ 2-DOF 矩阵 Laplace 消元，注意分子零点与 Bode 峰降幅
- *"Rigid-body mode"* $\to$ $\omega = 0,\; \mathbf{v} = [1,\;1]^T$（无接地弹簧系统）
- *"Deflection $d(t) = \theta_2(t) - \theta_1(t)$"* $\to$ 输出选择器 $[-1\;\; 1]\Theta$

---

## 10. 本章概念与实战自测（共 6 题，模拟 Final 易错点）

1. **物理直觉**：在 `HW09 Q3`（两块质量 $5m$ 和 $m$，三根弹簧 $5k, 2k, k$）中，为什么第 1 阶模态 $\mathbf{v}_1 = [1,\; 1]^T$ 的频率 $\omega_1 = \sqrt{k/m}$ **完全不受中间那根 $2k$ 弹簧影响**？
<details>
<summary>点击查看解析</summary>

因为第 1 阶模态里两个质量块位移**始终完全相等**（$x(t) \equiv y(t)$），中间那根 $2k$ 弹簧既没被拉长也没被压缩（形变量 $x - y \equiv 0$），相当于完全没受力！两边弹簧各自拉着 $5m$ 和 $m$，各自固有频率刚好都是 $\sqrt{5k/5m} = \sqrt{k/m}$ 和 $\sqrt{k/m}$！
</details>

2. **初速度防漏坑**：在 `HW09 Q3(c)` 中（$\omega_1 = \sqrt{2}, \mathbf{v}_1=[1,1]^T$；$\omega_2=\sqrt{34/5}, \mathbf{v}_2=[1,-5]^T$），如果题目把条件改成**零初位移** $\mathbf{x}(0) = \begin{bmatrix}0\\0\end{bmatrix}$，但给了**初速度** $\dot{\mathbf{x}}(0) = \begin{bmatrix}\sqrt{2} \\ \sqrt{2}\end{bmatrix}$，那么 $\mathbf{x}(t)$ 是什么？
<details>
<summary>点击查看解析</summary>

零初位移 $\implies C_1 = C_3 = 0$（所有 $\cos$ 项消失！）。对初速度方程 $(\omega_1 C_2)\mathbf{v}_1 + (\omega_2 C_4)\mathbf{v}_2 = \dot{\mathbf{x}}(0)$：
$$\sqrt{2}C_2\begin{bmatrix}1\\1\end{bmatrix} + \sqrt{\frac{34}{5}}C_4\begin{bmatrix}1\\-5\end{bmatrix} = \begin{bmatrix}\sqrt{2}\\\sqrt{2}\end{bmatrix} \implies C_2 = 1,\;\; C_4 = 0$$
因此 $\mathbf{x}(t) = \sin(\sqrt{2}t)\begin{bmatrix}1\\1\end{bmatrix}$！（千万别忘了 $\sin$ 求导掉出来的 $\omega_1$！）
</details>

3. **TMD 核心原理**：某高层建筑主固有频率为 $\omega_1 = 2\text{ rad/s}$。如果你要给它加装一个质量为 $m_2 = 100\text{ kg}$ 的 TMD 来压制主共振峰，副弹簧刚度 $k_2$ 大约应该设计成多少？
<details>
<summary>点击查看解析</summary>

要把 TMD 的反共振频率 $\omega_{\text{TMD}} = \sqrt{k_2/m_2}$ 调谐到主建筑的共振频率 $\omega_1 = 2\text{ rad/s}$ 附近：
$$\sqrt{\frac{k_2}{100}} \approx 2 \implies k_2 \approx 400\text{ N/m}$$
</details>

4. **dB 换算陷阱**：你在 Bode 图上读出加 TMD 后的峰值是 $+6\text{ dB}$。如果输入正弦力 $f(t) = 3\sin(\omega t)$，主质量的最大稳态振幅 $A_2$ 是 $18$ 还是 $6$？
<details>
<summary>点击查看解析</summary>

是 **$6$**（不是 $18$！）。$+6\text{ dB}$ 对应的线性放大倍数是 $|G| = 10^{6/20} = 10^{0.3} \approx 2.0$，所以最大稳态输出振幅 $A_2 = A_{\text{in}}\cdot |G| = 3 \times 2.0 = 6$。
</details>

5. **刚体模态识别**：看到下面这个 2-DOF 刚度矩阵 $K = \begin{bmatrix} 3k & -3k \\ -3k & 3k \end{bmatrix}$，不用展开特征方程，你能 1 秒说出它的第 1 阶固有频率 $\omega_1$ 和振型 $\mathbf{v}_1$ 吗？
<details>
<summary>点击查看解析</summary>

能！$K$ 的每一行和都等于 $0$（$\det(K) = 0$，说明没有接地弹簧），因此必然存在**刚体模态**：$\omega_1 = 0$，$\mathbf{v}_1 = \begin{bmatrix}1 \\ 1\end{bmatrix}$！
</details>

6. **特征值与模态频率的关系（跨模块大串联！）**：同一个无阻尼 2-DOF 系统 $M\ddot{\mathbf{x}} + K\mathbf{x} = \mathbf{0}$，用 Module 2 算出的模态频率是 $\omega_1, \omega_2$；如果把它改写成 Module 1 的 $4\times 4$ 一阶状态空间 $\dot{\mathbf{z}} = A\mathbf{z}$，那矩阵 $A$ 的 4 个特征值 $\lambda_{1,2,3,4}$ 和 $\omega_1, \omega_2$ 是什么关系？
<details>
<summary>点击查看解析</summary>

它们是纯虚共轭对：**$\lambda = \pm j\omega_1,\;\; \pm j\omega_2$**！
（因为假设 $e^{\lambda t}$ 代入 $M\ddot{\mathbf{x}}+K\mathbf{x}=0$ 得 $(M\lambda^2+K)\mathbf{v}=0$，对照 $(K-M\omega^2)\mathbf{v}=0$ 即有 $\lambda^2 = -\omega^2 \implies \lambda = \pm j\omega$！所以无阻尼自由系统的特征值全在虚轴上——临界稳定；若含刚体模态 $\omega_1=0$，则出现重根 $\lambda = 0, 0$ 不可对角化，整体匀速漂移！）
</details>
