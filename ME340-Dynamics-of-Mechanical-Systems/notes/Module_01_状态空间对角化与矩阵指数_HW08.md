# ME 340 · Module 1 复习讲义：状态空间对角化、矩阵指数 ($e^{At}$) 与稳定性

> **对应资料**：
> - 课程大纲：`FA26_ME340_Syllabus_08252026.pdf`（Unit 07：Equivalent representations & stability）
> - 核心讲义：`State_Space_Form_post_lecture.pdf`（pp. 45–58：Decoupling & Example 7）
> - 核心作业与解答：`HW08.pdf`（Q1–Q4 全套）· `HW08_Solutions.pdf` · 衔接证明题 `HW09.pdf`（Q4）
>
> **复习定位**：Midterm 2 之后的**第 1 块核心新内容**，承上启下——把前半学期的标量一阶 ODE 与卷积推广到**多状态矩阵方程 $\dot{\mathbf{z}} = A\mathbf{z} + B\mathbf{u}$**，同时也是下一块 **Module 2 模态分析 (Modal Analysis)** 的直接数学底座。

---

## 1. 先讲大白话：这一章到底在解决什么问题？

在 Midterm 1 和 2 里，解一个**单个标量**一阶方程 $\dot{x}(t) = a x(t) + b u(t)$ 非常简单，答案直接套公式就行：
$$x(t) = e^{at}x(0) + \int_0^t e^{a(t-\tau)} b u(\tau)\,d\tau$$

但真实机械系统（弹簧-质量-阻尼、多自由度振动、倒立摆）写成一阶**状态空间形式 (state-space form)** 后，变成了一个**矩阵方程**：
$$\dot{\mathbf{z}}(t) = A\mathbf{z}(t) + B\mathbf{u}(t), \qquad \mathbf{y}(t) = C\mathbf{z}(t) + D\mathbf{u}(t)$$
此时麻烦来了：各个状态变量（比如位移 $z_1 = x$ 和速度 $z_2 = \dot{x}$）在矩阵 $A$ 里**互相耦合 (coupled)**、彼此拉扯。你既不能把 $z_1, z_2$ 拆开单解，也**绝对不能**把矩阵 $A$ 里每个数字直接放到 $e$ 的指数上！

**整章的核心套路其实就一招「绕道解耦」**：
1. 找一组顺着系统天生骨架的新坐标轴——矩阵 $A$ 的**特征向量 (eigenvectors)** $\mathbf{v}_1, \dots, \mathbf{v}_n$，把它们按列拼成**模态矩阵 (modal matrix)** $Q$；
2. 用 $\tilde{\mathbf{z}} = Q^{-1}\mathbf{z}$ 把原状态投影到新坐标系里，原本互相纠缠的方程瞬间变成 **$n$ 条各自独立的一阶标量车道** $\dot{\tilde{z}}_i = \lambda_i \tilde{z}_i + \tilde{b}_i u$；
3. 在独立车道里轻轻松松各自算完标量指数 $e^{\lambda_i t}$，最后再左乘 $Q$ 换回原物理坐标，就得到了**矩阵指数 (matrix exponential)** $e^{At} = Q e^{\Lambda t} Q^{-1}$！

![对角化与坐标解耦的物理直觉](assets/m1_01_decoupling_pipeline.svg)

### 记号对照表（课件 vs. 作业，防看混）

课程里前半学期讲义和 `HW08`/`HW09` 换了一套字母，实质 100% 是同一个东西：

| 物理/数学含义 | 课件 (`State_Space_Form`) | 作业 (`HW08` / `HW09`) |
| :--- | :--- | :--- |
| 原状态向量 (state vector) | $\mathbf{x}(t)$ | $\mathbf{z}(t)$（有时也写 $\mathbf{x}(t)$） |
| 模态矩阵 (modal matrix，特征向量按列排) | $V = [\mathbf{v}_1\;\; \mathbf{v}_2\;\; \cdots\;\; \mathbf{v}_n]$ | $Q = [\mathbf{v}_1\;\; \mathbf{v}_2\;\; \cdots\;\; \mathbf{v}_n]$ |
| 对角特征值矩阵 (diagonal matrix) | $\tilde{D} = \operatorname{diag}(\lambda_1,\dots,\lambda_n)$ | $\Lambda = \operatorname{diag}(\lambda_1,\dots,\lambda_n)$ |
| 解耦后的新状态 (transformed state) | $\tilde{\mathbf{x}} = V^{-1}\mathbf{x}$ | $\tilde{\mathbf{z}} = Q^{-1}\mathbf{z}$ |
| 相似对角化关系 (diagonalization) | $V^{-1}AV = \tilde{D}$ | $A = Q\Lambda Q^{-1} \iff Q^{-1}AQ = \Lambda$ |

---

## 2. 考场 $2\times 2$ 矩阵算术外挂（80% 丢分都在算术！）

这一章概念并不多，绝大多数丢分来自求特征值、求逆矩阵、通分时写错正负号。下面 5 条外挂每做一步都能 3 秒自检：

### 2.1 特征方程速算 + 韦达定理 3 秒验算
对任意 $2\times 2$ 矩阵 $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$，特征方程 $\det(A - \lambda I) = 0$ 直接套**迹-行列式公式**：
$$\lambda^2 - \operatorname{tr}(A)\lambda + \det(A) = 0, \qquad \text{其中 } \operatorname{tr}(A) = a + d,\quad \det(A) = ad - bc$$

> [!TIP]
> **3 秒韦达定理自检**：算出 $\lambda_1, \lambda_2$ 后，立刻心算检验两件事：
> 1. $\lambda_1 + \lambda_2 \stackrel{?}{=} a + d$（主对角之和）
> 2. $\lambda_1 \cdot \lambda_2 \stackrel{?}{=} ad - bc$（行列式）
> 两条全对，特征值 100% 无误！

### 2.2 特征向量速写 + 二阶伴随型秒杀外挂
- **通用速写法**：写出 $(A - \lambda_i I)\mathbf{v}_i = \mathbf{0}$。因为 $\det(A - \lambda_i I) = 0$，**两行必然成比例**（不成比例说明前面 $\lambda_i$ 算错了！）。若第 1 行是 $[\alpha\;\; \beta]$，最简单非零解直接写 $\mathbf{v} = \begin{bmatrix} -\beta \\ \alpha \end{bmatrix}$ 或 $\begin{bmatrix} \beta \\ -\alpha \end{bmatrix}$，再约掉公因子。
- **机械系统二阶伴随型秒杀外挂**（考试出现频率 90%！）：
  只要原 ODE 是 $\ddot{x} + a_1\dot{x} + a_0 x = b u$，写成状态矩阵必为：
  $$A = \begin{bmatrix} 0 & 1 \\ -a_0 & -a_1 \end{bmatrix}$$
  则特征方程就是 $\lambda^2 + a_1\lambda + a_0 = 0$，且第一行方程 $0\cdot v_1 + 1\cdot v_2 = \lambda_i v_1 \implies v_2 = \lambda_i v_1$，所以**特征向量可以一秒写出**：
  $$\mathbf{v}_1 = \begin{bmatrix} 1 \\ \lambda_1 \end{bmatrix}, \qquad \mathbf{v}_2 = \begin{bmatrix} 1 \\ \lambda_2 \end{bmatrix} \implies Q = \begin{bmatrix} 1 & 1 \\ \lambda_1 & \lambda_2 \end{bmatrix}$$

> [!NOTE]
> 特征向量乘以任意非零常数依然是特征向量（比如 $\begin{bmatrix}1\\-1\end{bmatrix}$ 和 $\begin{bmatrix}-2\\2\end{bmatrix}$ 都对）。只要 **$Q$ 的列顺序和 $\Lambda$ 的对角顺序一一对应**，最终算出的 $e^{At}$ 和 $A^k$ 完全唯一！

**3 个实战小例子（看一眼就会）**：

- **例 A（通用速写法 · 普通非伴随型矩阵）**：设 $A = \begin{bmatrix} 1 & 2 \\ 3 & 2 \end{bmatrix}$
  1. 特征值：$\operatorname{tr}(A)=3,\; \det(A)=2-6=-4 \implies \lambda^2-3\lambda-4=(\lambda-4)(\lambda+1)=0 \implies \lambda_1=4,\; \lambda_2=-1$。
  2. 求 $\mathbf{v}_1$（$\lambda_1=4$）：
     $$A - 4I = \begin{bmatrix} -3 & 2 \\ 3 & -2 \end{bmatrix}$$
     两行差一个负号（成比例 ✓）。盯住第 1 行 $[\alpha\;\; \beta] = [-3\;\; 2]$，套 $\begin{bmatrix}\beta \\ -\alpha\end{bmatrix}$ 直接写：
     $$\mathbf{v}_1 = \begin{bmatrix} 2 \\ 3 \end{bmatrix} \qquad \text{(心算验算：}-3(2)+2(3)=0\text{，且 }A\mathbf{v}_1 = \begin{bmatrix}8\\12\end{bmatrix} = 4\mathbf{v}_1\;\checkmark\text{)}$$
  3. 求 $\mathbf{v}_2$（$\lambda_2=-1$）：
     $$A - (-1)I = \begin{bmatrix} 2 & 2 \\ 3 & 3 \end{bmatrix}$$
     盯住第 1 行 $[2\;\; 2]$，换位变号得 $\begin{bmatrix} 2 \\ -2 \end{bmatrix}$，约掉公因子 $2$ 得 $\mathbf{v}_2 = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$。
  *(小特例：如果第 1 行刚好全是 $[0\;\; 0]$，比如 $\begin{bmatrix}0 & 0 \\ 3 & -2\end{bmatrix}$，就改看第 2 行 $[3\;\; -2]$，照样换位变号得 $\begin{bmatrix}2 \\ 3\end{bmatrix}$！)*

- **例 B（二阶伴随型秒杀外挂 · 实特征值，即 `HW08 Q1/Q2`）**：原 ODE $\ddot{x} + 5\dot{x} + 4x = u$
  $$A = \begin{bmatrix} 0 & 1 \\ -4 & -5 \end{bmatrix} \implies \lambda^2 + 5\lambda + 4 = 0 \implies \lambda_1 = -1,\;\lambda_2 = -4$$
  看到第 1 行是 $[0\;\; 1]$，**根本不用算 $(A-\lambda I)$**，直接秒写：
  $$\mathbf{v}_1 = \begin{bmatrix} 1 \\ -1 \end{bmatrix},\quad \mathbf{v}_2 = \begin{bmatrix} 1 \\ -4 \end{bmatrix} \implies Q = \begin{bmatrix} 1 & 1 \\ -1 & -4 \end{bmatrix}$$

- **例 C（二阶伴随型秒杀外挂 · 复数/纯虚特征值同样适用！）**：原 ODE $\ddot{x} + 9x = 0$
  $$A = \begin{bmatrix} 0 & 1 \\ -9 & 0 \end{bmatrix} \implies \lambda^2 + 9 = 0 \implies \lambda_1 = 3j,\;\lambda_2 = -3j$$
  照样一秒写出：
  $$\mathbf{v}_1 = \begin{bmatrix} 1 \\ 3j \end{bmatrix},\quad \mathbf{v}_2 = \begin{bmatrix} 1 \\ -3j \end{bmatrix} \implies Q = \begin{bmatrix} 1 & 1 \\ 3j & -3j \end{bmatrix}$$
  *(验算：$A\mathbf{v}_1 = \begin{bmatrix} 0 & 1 \\ -9 & 0 \end{bmatrix}\begin{bmatrix} 1 \\ 3j \end{bmatrix} = \begin{bmatrix} 3j \\ -9 \end{bmatrix} = 3j\begin{bmatrix} 1 \\ 3j \end{bmatrix}$ ✓！)*
  *(注意：如果第 1 行**不是** $[0\;\; 1]$，比如例 A 或对角阵，就不能用伴随型外挂，直接用例 A 的通用速写法即可！)*

### 2.3 $2\times 2$ 求逆口诀与对角阵按行左乘
- **求逆口诀**（官方表已给，默记更快）：**主对角互换，副对角变号，全体除以行列式**：
  $$Q = \begin{bmatrix} q_{11} & q_{12} \\ q_{21} & q_{22} \end{bmatrix} \implies Q^{-1} = \frac{1}{q_{11}q_{22} - q_{12}q_{21}} \begin{bmatrix} q_{22} & -q_{12} \\ -q_{21} & q_{11} \end{bmatrix}$$
- **算 $Q e^{\Lambda t} Q^{-1}$ 的最省脑顺序**：**先算右半边 $e^{\Lambda t} Q^{-1}$**！因为对角矩阵左乘普通矩阵 = **第 1 行全乘 $e^{\lambda_1 t}$，第 2 行全乘 $e^{\lambda_2 t}$**，根本不用做行乘列！

---

## 3. 核心理论一：对角化 ($A = Q\Lambda Q^{-1}$) 与矩阵高次幂 ($A^k$)

### 3.1 适用条件与推导
- **适用条件 (Condition)**：矩阵 $A_{n\times n}$ **可对角化 (diagonalizable)**，即存在 $n$ 个**线性无关的特征向量 (linearly independent eigenvectors)**（当 $n$ 个特征值互不相同时一定满足）。
- **核心等式**（防写反的唯一母式）：每个特征对满足 $A\mathbf{v}_i = \lambda_i \mathbf{v}_i$，把 $n$ 列并排写成矩阵就是：
  $$A Q = Q \Lambda$$
  - 两边**右乘 $Q^{-1}$**（把 $A$ 孤立出来，用来算 $A^k$ 和 $e^{At}$）：
    $$A = Q \Lambda Q^{-1}$$
  - 两边**左乘 $Q^{-1}$**（把 $\Lambda$ 孤立出来，用来做解耦变换）：
    $$Q^{-1} A Q = \Lambda$$

### 3.2 矩阵高次幂推论（`HW08 Q1(c)`）
把 $A = Q\Lambda Q^{-1}$ 连乘 $k$ 次，相邻的 $Q^{-1}Q = I$ 像多米诺骨牌一样全部抵消：
$$A^k = (Q\Lambda Q^{-1})(Q\Lambda Q^{-1})\cdots(Q\Lambda Q^{-1}) = Q \Lambda^k Q^{-1}, \qquad \Lambda^k = \begin{bmatrix} \lambda_1^k & & 0 \\ & \ddots & \\ 0 & & \lambda_n^k \end{bmatrix}$$
哪怕题目让你算 $A^{100}$，也只需要把对角线上的两个数取 100 次方，再乘一遍 $Q(\cdot)Q^{-1}$ 就瞬间出结果！

---

## 4. 核心理论二：矩阵指数 ($e^{At}$)、自由响应与强迫响应

### 4.1 定义与计算公式
把熟悉的标量泰勒级数 $e^{at} = 1 + at + \frac{(at)^2}{2!} + \cdots$ 推广到方阵 $A$：
$$e^{At} \triangleq I + At + \frac{1}{2!}A^2 t^2 + \frac{1}{3!}A^3 t^3 + \cdots = \sum_{k=0}^{\infty} \frac{1}{k!}A^k t^k$$
代入 $A^k = Q\Lambda^k Q^{-1}$ 并把常矩阵 $Q$ 和 $Q^{-1}$ 提到求和号外面，得到整章最核心公式：
$$\boxed{e^{At} = Q \, e^{\Lambda t} \, Q^{-1}, \qquad e^{\Lambda t} = \begin{bmatrix} e^{\lambda_1 t} & & 0 \\ & \ddots & \\ 0 & & e^{\lambda_n t} \end{bmatrix}}$$

> [!CAUTION]
> **两大铁律（考场救命用）**：
> 1. **致命禁区**：$(e^{At})_{ij} \neq e^{A_{ij}t}$！除非 $A$ 本身是对角阵，否则绝对不能对矩阵每个元素直接取指数。
> 2. **3 秒 $t=0$ 验算神技**：无论算完多复杂的 $e^{At}$，立刻代入 $t = 0$，结果**必须严格等于单位阵 $I = \begin{bmatrix}1&0\\0&1\end{bmatrix}$**！只要有一个元素不对，立刻回头查 $Q^{-1}$ 或乘法正负号。

**顺便记住的 3 条性质**：
- $\left.e^{At}\right|_{t=0} = I$；
- $\frac{d}{dt}\left(e^{At}\right) = A e^{At} = e^{At} A$（这就是为什么 $e^{At}\mathbf{z}_0$ 满足 $\dot{\mathbf{z}} = A\mathbf{z}$）；
- $\left(e^{At}\right)^{-1} = e^{-At}$，且 $e^{A(t_1+t_2)} = e^{At_1}e^{At_2}$。

### 4.2 自由响应 (Free Response) 与模态展开 (`HW08 Q3` & `HW09 Q4`)
对于无外力的齐次系统 $\dot{\mathbf{z}} = A\mathbf{z},\; \mathbf{z}(0) = \mathbf{z}_0$：
$$\mathbf{z}(t) = e^{At}\mathbf{z}_0 = Q e^{\Lambda t} (Q^{-1}\mathbf{z}_0)$$
记初值在特征向量基底下的坐标权重为 $\mathbf{c} = Q^{-1}\mathbf{z}_0 = \begin{bmatrix} c_1 \\ \vdots \\ c_n \end{bmatrix}$（等价于 $\mathbf{z}_0 = c_1\mathbf{v}_1 + \cdots + c_n\mathbf{v}_n$），按列乘开就得到**模态展开式 (modal expansion)**：
$$\boxed{\mathbf{z}(t) = c_1 e^{\lambda_1 t}\mathbf{v}_1 + c_2 e^{\lambda_2 t}\mathbf{v}_2 + \cdots + c_n e^{\lambda_n t}\mathbf{v}_n}$$

**物理直觉（怎么反向读题 `HW08 Q3`）**：
- 每一项 $e^{\lambda_i t}\mathbf{v}_i$ 叫做系统的一个**固有模态 (mode)**——它只由矩阵 $A$ 决定，**和初值 $\mathbf{z}_0$ 无关**；
- 指数上的系数就是**特征值 $\lambda_i$**（管衰减/振荡快慢），旁边的列向量就是**特征向量 $\mathbf{v}_i$**（管运动方向）；
- 换一个新初值 $\mathbf{z}_{\text{new}}(0)$ 时，$\lambda_i$ 和 $\mathbf{v}_i$ 全都照抄不变，只重新解 $\mathbf{c}_{\text{new}} = Q^{-1}\mathbf{z}_{\text{new}}(0)$ 改前面的系数 $c_1, c_2$！

### 4.3 强迫响应与状态空间卷积 (Forced Response, `HW08 Q2(c)`)
对于带外力输入 $\mathbf{u}(t)$ 的非齐次系统 $\dot{\mathbf{z}} = A\mathbf{z} + B\mathbf{u}(t)$：
$$\boxed{\mathbf{z}(t) = \underbrace{e^{At}\mathbf{z}(0)}_{\text{零输入/自由响应 (ZIR)}} + \underbrace{\int_0^t e^{A(t-\tau)} B\mathbf{u}(\tau)\,d\tau}_{\text{零状态/强迫响应 (ZSR)}}}$$

> [!TIP]
> **手算卷积积分防错 3 步（`HW08 Q2(c)` 专用）**：
> 1. **先只算你要的那一行**：如果题干只要位移 $x(t) = z_1(t)$，先把 $e^{A(t-\tau)}B\mathbf{u}(\tau)$ 乘出第 1 行标量，第 2 行速度根本不用算！
> 2. **把 $t$ 提到积分号外面**：积分变量是 $\tau$，$t$ 对积分而言是常数！把 $e^{\lambda(t-\tau)}$ 拆成 $e^{\lambda t}\cdot e^{-\lambda \tau}$，立刻变成标量积分 $\int_0^t e^{a\tau}\sin(\omega\tau)\,d\tau$（其中 $a = -\lambda$）。
> 3. **乘回 $e^{\lambda t}$ 看物理意义**：第一项指数必抵消成 $1$（变成**稳态正弦响应**），第二项乘上 $e^{\lambda t}$（变成**衰减瞬态响应**）；最后代 $t = 0$ 检验是否等于 $x(0) = 0$！

---

## 5. 核心理论三：状态变量变换与解耦 (Change of State Variables)

### 5.1 先看具体数字直觉：它其实就是高中“换元法”！
先别管抽象符号，看一个最简单的具体例子（就是课件 Example 7）：
$$\begin{cases} \dot{z}_1 = z_2 \\ \dot{z}_2 = -2z_1 - 3z_2 + u \end{cases}, \qquad y = z_1$$
- **痛点**：算 $\dot{z}_1$ 需要 $z_2$，算 $\dot{z}_2$ 又需要 $z_1$ 和 $z_2$——两个变量像绑在一起的连体婴（**耦合 coupled**），没法各解各的。
- **神奇换元**：我们人为捏造两个新变量（其实就是 $Q^{-1}\mathbf{z}$ 算出来的线性组合）：
  $$\tilde{z}_1 = 2z_1 + z_2, \qquad \tilde{z}_2 = -z_1 - z_2$$
- **直接求导看看会发生什么**：
  - $\dot{\tilde{z}}_1 = 2\dot{z}_1 + \dot{z}_2 = 2z_2 + (-2z_1 - 3z_2 + u) = -(2z_1 + z_2) + u = -\tilde{z}_1 + u$（**里面彻底没有 $\tilde{z}_2$ 了！**）
  - $\dot{\tilde{z}}_2 = -\dot{z}_1 - \dot{z}_2 = -z_2 - (-2z_1 - 3z_2 + u) = 2(z_1 + z_2) - u = -2\tilde{z}_2 - u$（**里面彻底没有 $\tilde{z}_1$ 了！**）
  - 原输出 $y = z_1$ 刚好等于两式相加：$y = \tilde{z}_1 + \tilde{z}_2$！

**这就是「状态变量变换与解耦」的全部含义**：找到那组神奇的换元系数（也就是 $Q^{-1}$），把互相拉扯的耦合方程组，拆成几条互不干扰的一阶独立方程！

### 5.2 用矩阵把上面的“代入消元”写出来（只需记住把 $\mathbf{z}$ 换成 $Q\tilde{\mathbf{z}}$）
把换元关系反着写，就是用新变量表达旧变量：
$$\tilde{\mathbf{z}}(t) = Q^{-1}\mathbf{z}(t) \iff \mathbf{z}(t) = Q\tilde{\mathbf{z}}(t)$$
接下来就是最朴素的**代入消元**——把原方程 $\dot{\mathbf{z}} = A\mathbf{z} + B\mathbf{u},\; y = C\mathbf{z} + D\mathbf{u}$ 里所有出现 $\mathbf{z}$ 的地方，统统换成 $Q\tilde{\mathbf{z}}$（因为 $Q$ 是常矩阵，所以 $\dot{\mathbf{z}} = Q\dot{\tilde{\mathbf{z}}}$）：
1. 代入状态方程：$Q\dot{\tilde{\mathbf{z}}} = A(Q\tilde{\mathbf{z}}) + B\mathbf{u}$。
2. 为了把左边讨厌的 $Q$ 消掉，**两边同时左乘 $Q^{-1}$**（类似标量方程 $2\dot{u}=\dots$ 两边同除 $2$）：
   $$\dot{\tilde{\mathbf{z}}} = \underbrace{(Q^{-1}AQ)}_{\tilde{A} = \Lambda}\tilde{\mathbf{z}} + \underbrace{(Q^{-1}B)}_{\tilde{B}}\mathbf{u}$$
   *(因为 $Q$ 是特征向量矩阵，$Q^{-1}AQ$ 自动变成纯对角阵 $\Lambda$，交叉耦合项全归零！)*
3. 代入输出方程和初值：
   $$y = C(Q\tilde{\mathbf{z}}) + D\mathbf{u} = \underbrace{(CQ)}_{\tilde{C}}\tilde{\mathbf{z}} + D\mathbf{u}, \qquad \tilde{\mathbf{z}}(0) = Q^{-1}\mathbf{z}(0)$$

> [!WARNING]
> **高频笔误提醒**：
> - $\tilde{A} = Q^{-1}AQ = \Lambda$（用来检验算对没有：必须是纯对角矩阵！）
> - $\tilde{B} = Q^{-1}B$（左乘 $Q^{-1}$）
> - $\tilde{C} = CQ$（**右乘 $Q$**，不是 $Q^{-1}$！记法：$y = C\mathbf{z} = C(Q\tilde{\mathbf{z}}) = (CQ)\tilde{\mathbf{z}}$）
> - $D$ 保持不变！

---

## 6. 两大容易遗漏的高频桥梁（防 Final 突袭！）

### 6.1 桥梁 #1：从状态空间反推传递函数 (State Space $\to$ Transfer Function)
在零初值下，对 $\dot{\mathbf{z}} = A\mathbf{z} + B\mathbf{u},\; y = C\mathbf{z} + D\mathbf{u}$ 两边做 Laplace 变换：
$$s\mathbf{Z}(s) = A\mathbf{Z}(s) + B\mathbf{U}(s) \implies (sI - A)\mathbf{Z}(s) = B\mathbf{U}(s) \implies \mathbf{Z}(s) = (sI - A)^{-1}B\mathbf{U}(s)$$
代入 $Y(s) = C\mathbf{Z}(s) + D\mathbf{U}(s)$，得到万能转换公式：
$$\boxed{G(s) = \frac{Y(s)}{U(s)} = C(sI - A)^{-1}B + D}$$

- **关键概念结论（常考判断/简答）**：
  因为 $(sI - A)^{-1} = \frac{\operatorname{adj}(sI - A)}{\det(sI - A)}$，传递函数的分母恰好就是矩阵 $A$ 的特征多项式 $\det(sI - A)$！
  - 因此：**传递函数的极点 (poles) 一定是矩阵 $A$ 的特征值 (eigenvalues)**（如果没有发生零极点对消 pole-zero cancellation，二者完全相同；若发生对消，极点是特征值的真子集）。
  - **重要推论**：做状态变换 $\tilde{\mathbf{z}} = Q^{-1}\mathbf{z}$ **不会改变传递函数 $G(s)$**，也不会改变特征值！（物理系统的输入-输出关系不随你选的坐标而变。）

### 6.2 桥梁 #2：状态空间稳定性完整判据 (State-Space Stability)
把自由响应 $\mathbf{z}(t) = \sum c_i e^{\lambda_i t}\mathbf{v}_i$（以及不可对角化时冒出来的 $t e^{\lambda_i t}$）画在复平面上，稳定性一眼看穿：

![状态空间稳定性复平面判据](assets/m1_02_stability_s_plane.svg)

| 稳定性分类 | 矩阵 $A$ 的特征值条件 (Eigenvalues of $A$) | 自由响应行为 ($\mathbf{u}=0$) | 典型物理例子 |
| :--- | :--- | :--- | :--- |
| **渐近稳定 (Asymptotically Stable)** | **所有**特征值严格在左半平面：$\operatorname{Re}(\lambda_i) < 0\;(\forall i)$ | 任意初值下 $\mathbf{z}(t) \to \mathbf{0}$ | 带正阻尼的弹簧-质量系统（如 `HW08 Q2`，$\lambda=-1,-4$） |
| **临界稳定 (Marginally Stable)** | 无右半平面特征值（$\operatorname{Re}(\lambda_i) \le 0$），且虚轴上 ($\operatorname{Re}(\lambda_i)=0$) **只有互异单根**（或几何重数 = 代数重数） | 保持有界、不发散也不归零 | 无阻尼简谐振子 $\ddot{x}+9x=0$（$\lambda=\pm 3j$） |
| **不稳定 (Unstable)** | ① 存在**至少一个** $\operatorname{Re}(\lambda_i) > 0$；**或者**<br>② 虚轴上 ($\operatorname{Re}(\lambda_i)=0$) 存在**不可对角化的重根**（如 $\lambda = 0, 0$ 缺特征向量） | 至少对某些初值 $\|\mathbf{z}(t)\| \to \infty$ | 倒立摆向上（$\lambda=+\sqrt{g/\ell}>0$）；无摩擦自由滑块/双积分器 $\ddot{x}=0$（$\lambda=0,0 \implies x=c_1+c_2 t \to \infty$） |

> [!IMPORTANT]
> **虚轴重根陷阱（高频判断考点）**：
> 看到特征值 $\lambda_1 = 0, \lambda_2 = 0$ 时，**千万别顺手写成临界稳定**！
> - 如果 $A = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}$（可对角化，有两个独立特征向量），解是常数 $\mathbf{z}(t)=\mathbf{z}_0$，**临界稳定**；
> - 如果 $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$（不可对角化，只有一个特征向量 $[1,0]^T$），对应 $\ddot{x}=0$，只要给一点初速度 $v_0\ne 0$，滑块就会匀速飞向无穷远 $x(t)=x_0+v_0 t \to \infty$，因此是 **不稳定 (Unstable)**！

---

## 7. 完整逐行手算精讲（`HW08` Q1–Q4 + `HW09` Q4 + 课件 Example 7）

### 7.1 `HW08 Q1`：对角化、矩阵指数 $e^{At}$ 与高次幂 $A^{100}$
**题目**：$\dot{x}_1 = x_2,\; \dot{x}_2 = -4x_1 - 5x_2$，令 $\mathbf{x} = [x_1, x_2]^T$。求 (a) $A$；(b) $Q, \Lambda$ 使 $A = Q\Lambda Q^{-1}$ 并算 $e^{At}$；(c) 用 $\alpha = 4^{100}$ 表示 $A^{100}$。

**标准满分步骤**：
- **(a) 状态矩阵**：
  $$A = \begin{bmatrix} 0 & 1 \\ -4 & -5 \end{bmatrix}$$
- **(b) 对角化与 $e^{At}$**：
  1. 特征值：$\operatorname{tr}(A)=-5,\;\det(A)=4 \implies \lambda^2+5\lambda+4=(\lambda+1)(\lambda+4)=0 \implies \lambda_1=-1,\;\lambda_2=-4$，故 $\Lambda = \begin{bmatrix} -1 & 0 \\ 0 & -4 \end{bmatrix}$。
  2. 特征向量（直接套伴随型外挂 $[1,\;\lambda_i]^T$ 并心算验证）：
     $$\mathbf{v}_1 = \begin{bmatrix} 1 \\ -1 \end{bmatrix},\quad \mathbf{v}_2 = \begin{bmatrix} 1 \\ -4 \end{bmatrix} \implies Q = \begin{bmatrix} 1 & 1 \\ -1 & -4 \end{bmatrix}$$
  3. 求逆：$\det(Q) = (1)(-4)-(1)(-1) = -3$，主对角互换、副对角变号：
     $$Q^{-1} = \frac{1}{-3}\begin{bmatrix} -4 & -1 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} \frac{4}{3} & \frac{1}{3} \\[4pt] -\frac{1}{3} & -\frac{1}{3} \end{bmatrix}$$
  4. 先算 $e^{\Lambda t}Q^{-1}$（按行乘），再左乘 $Q$：
     $$e^{At} = \begin{bmatrix} 1 & 1 \\ -1 & -4 \end{bmatrix}\begin{bmatrix} \frac{4}{3}e^{-t} & \frac{1}{3}e^{-t} \\[4pt] -\frac{1}{3}e^{-4t} & -\frac{1}{3}e^{-4t} \end{bmatrix} = \begin{bmatrix} \frac{4}{3}e^{-t}-\frac{1}{3}e^{-4t} & \frac{1}{3}e^{-t}-\frac{1}{3}e^{-4t} \\[6pt] -\frac{4}{3}e^{-t}+\frac{4}{3}e^{-4t} & -\frac{1}{3}e^{-t}+\frac{4}{3}e^{-4t} \end{bmatrix}$$
     *(3 秒 $t=0$ 自检：$\begin{bmatrix} \frac{4}{3}-\frac{1}{3} & \frac{1}{3}-\frac{1}{3} \\ -\frac{4}{3}+\frac{4}{3} & -\frac{1}{3}+\frac{4}{3} \end{bmatrix} = \begin{bmatrix}1&0\\0&1\end{bmatrix} = I$ ✓)*
- **(c) 算 $A^{100}$**：$(-1)^{100}=1,\; (-4)^{100}=4^{100}=\alpha$：
  $$A^{100} = Q\Lambda^{100}Q^{-1} = \begin{bmatrix} 1 & 1 \\ -1 & -4 \end{bmatrix}\begin{bmatrix} 1 & 0 \\ 0 & \alpha \end{bmatrix}\begin{bmatrix} \frac{4}{3} & \frac{1}{3} \\[4pt] -\frac{1}{3} & -\frac{1}{3} \end{bmatrix} = \begin{bmatrix} \frac{4-\alpha}{3} & \frac{1-\alpha}{3} \\[6pt] \frac{-4+4\alpha}{3} & \frac{-1+4\alpha}{3} \end{bmatrix}$$

---

### 7.2 `HW08 Q2`：弹簧-质量-阻尼系统（建模 + 自由响应 + 正弦强迫卷积）
**题目**：$m\ddot{x}+c\dot{x}+kx=F_{\text{external}}(t)$，其中 $m=200\text{ kg},\;c=1000\text{ N}\cdot\text{s/m},\;k=800\text{ N/m}$，$\mathbf{z}=[x,\;\dot{x}]^T$。
- **(a) 状态空间形式（Mid 1 失分红线：别漏除以 $m$！）**：
  $$\ddot{x} = -\frac{800}{200}x - \frac{1000}{200}\dot{x} + \frac{1}{200}F_{\text{external}}(t) \implies A = \begin{bmatrix} 0 & 1 \\ -4 & -5 \end{bmatrix},\quad B = \begin{bmatrix} 0 \\ \frac{1}{200} \end{bmatrix}$$
- **(b) 自由响应**（$x(0)=1$，静止释放 $\dot{x}(0)=0 \implies \mathbf{z}(0)=[1,\;0]^T$）：
  乘以 $[1,\;0]^T$ 即取 $e^{At}$ 第 1 列，再取第 1 行得位移 $x(t)$：
  $$x(t) = \frac{4}{3}e^{-t} - \frac{1}{3}e^{-4t}$$
  *(自检：$x(0)=1$，$\dot{x}(0)=-\frac{4}{3}+\frac{4}{3}=0$ ✓)*
- **(c) 强迫响应**（$\mathbf{z}(0)=\mathbf{0},\; F_{\text{external}}(t)=200\sin t$）：
  1. 先乘输入向量：$B F_{\text{external}}(\tau) = \begin{bmatrix}0 \\ \frac{1}{200}\end{bmatrix}(200\sin\tau) = \begin{bmatrix}0 \\ \sin\tau\end{bmatrix}$。
  2. 只算第 1 行（$e^{A(t-\tau)}$ 第 1 行第 2 列乘 $\sin\tau$），并立刻把 $e^{-t}, e^{-4t}$ 提到积分号外：
     $$x(t) = \int_0^t \left(\frac{1}{3}e^{-(t-\tau)} - \frac{1}{3}e^{-4(t-\tau)}\right)\sin\tau\,d\tau = \frac{e^{-t}}{3}\int_0^t e^{\tau}\sin\tau\,d\tau - \frac{e^{-4t}}{3}\int_0^t e^{4\tau}\sin\tau\,d\tau$$
  3. 套题目所给恒等式 $\int_0^t e^{a\tau}\sin(\omega\tau)\,d\tau = \frac{e^{at}}{a^2+\omega^2}(a\sin\omega t-\omega\cos\omega t)+\frac{\omega}{a^2+\omega^2}$（$\omega=1$）：
     - $a=1$：$\frac{e^t}{2}(\sin t - \cos t) + \frac{1}{2}$
     - $a=4$：$\frac{e^{4t}}{17}(4\sin t - \cos t) + \frac{1}{17}$
  4. 乘回外面的 $\frac{e^{-t}}{3}$ 和 $-\frac{e^{-4t}}{3}$ 并按通分母 $102$ 合并：
     $$x(t) = \frac{1}{6}e^{-t} - \frac{1}{51}e^{-4t} + \left(\frac{1}{6}-\frac{4}{51}\right)\sin t - \left(\frac{1}{6}-\frac{1}{51}\right)\cos t = \underbrace{\frac{1}{6}e^{-t} - \frac{1}{51}e^{-4t}}_{\text{瞬态响应}} + \underbrace{\frac{3}{34}\sin t - \frac{5}{34}\cos t}_{\text{稳态正弦响应}}$$
     *(3 秒初值自检：$x(0) = \frac{1}{6}-\frac{1}{51}-\frac{5}{34} = \frac{17-2-15}{102} = 0$ ✓)*

![HW08 Q2 自由响应与强迫响应物理拆解](assets/m1_03_hw08_q2_decomposition.svg)

---

### 7.3 `HW08 Q3`：反向读模态（由给定解反推初值、特征值与 $A$）
**题目**：已知 $\dot{\mathbf{z}}=A\mathbf{z}$ 的一个解为 $\mathbf{z}(t) = 2e^{-t}\begin{bmatrix}1\\0\end{bmatrix} + 3e^{-2t}\begin{bmatrix}0\\1\end{bmatrix}$。
- **(i) 求初值 $\mathbf{z}(0)$**：令 $t=0 \implies \mathbf{z}(0) = 2\begin{bmatrix}1\\0\end{bmatrix} + 3\begin{bmatrix}0\\1\end{bmatrix} = \begin{bmatrix}2\\3\end{bmatrix}$。
- **(ii) 新初值 $\mathbf{z}(0)=\begin{bmatrix}2\\4\end{bmatrix}$**：模态不变，只改系数 $c_1, c_2$，代入 $t=0$ 得 $c_1=2,\; c_2=4 \implies \mathbf{z}(t) = 2e^{-t}\begin{bmatrix}1\\0\end{bmatrix} + 4e^{-2t}\begin{bmatrix}0\\1\end{bmatrix}$。
- **(iii) 读出特征值与特征向量**：对照 $\sum c_i e^{\lambda_i t}\mathbf{v}_i$，秒读：
  $$\lambda_1 = -1,\; \mathbf{v}_1 = \begin{bmatrix}1\\0\end{bmatrix}; \qquad \lambda_2 = -2,\; \mathbf{v}_2 = \begin{bmatrix}0\\1\end{bmatrix}$$
- **(iv) 反推 $A$**：$Q = [\mathbf{v}_1\;\; \mathbf{v}_2] = I \implies A = Q\Lambda Q^{-1} = \Lambda = \begin{bmatrix}-1 & 0 \\ 0 & -2\end{bmatrix}$。

---

### 7.4 `HW08 Q4` & 课件 Example 7：坐标变换解耦
- **`HW08 Q4` 推导**：由 $\tilde{\mathbf{z}} = Q^{-1}\mathbf{z} \implies \mathbf{z} = Q\tilde{\mathbf{z}}$，代入 $\dot{\mathbf{z}} = A\mathbf{z} + B F_{\text{external}}$：
  $$Q\dot{\tilde{\mathbf{z}}} = AQ\tilde{\mathbf{z}} + B F_{\text{external}} \implies \dot{\tilde{\mathbf{z}}} = (Q^{-1}AQ)\tilde{\mathbf{z}} + (Q^{-1}B)F_{\text{external}}$$
  将 $A=Q\Lambda Q^{-1}$ 代入得 $\tilde{A} = Q^{-1}(Q\Lambda Q^{-1})Q = \Lambda$，$\tilde{B} = Q^{-1}B$。
  代回 Q2 数值：$\tilde{A} = \begin{bmatrix}-1&0\\0&-4\end{bmatrix}$，$\tilde{B} = \begin{bmatrix}\frac{4}{3}&\frac{1}{3}\\-\frac{1}{3}&-\frac{1}{3}\end{bmatrix}\begin{bmatrix}0\\\frac{1}{200}\end{bmatrix} = \begin{bmatrix}\frac{1}{600}\\-\frac{1}{600}\end{bmatrix}$。
- **课件 Example 7 补充（带输出矩阵 $C$）**：已知 $A=\begin{bmatrix}0&1\\-2&-3\end{bmatrix}, B=\begin{bmatrix}0\\1\end{bmatrix}, C=[1\;\;0]$，$\lambda_1=-1, \lambda_2=-2$，$V=\begin{bmatrix}1&1\\-1&-2\end{bmatrix}, V^{-1}=\begin{bmatrix}2&1\\-1&-1\end{bmatrix}$，则：
  $$\tilde{D} = \begin{bmatrix}-1&0\\0&-2\end{bmatrix},\quad \tilde{B} = V^{-1}B = \begin{bmatrix}1\\-1\end{bmatrix},\quad \tilde{C} = CV = \begin{bmatrix}1 & 1\end{bmatrix}$$

---

### 7.5 `HW09 Q4`：3 行满分证明 $e^{At}\mathbf{z}_0 = \sum_{i=1}^n c_i e^{\lambda_i t}\mathbf{v}_i$
1. 代入 $e^{At} = Q e^{\Lambda t} Q^{-1}$ 并令 $\mathbf{c} = Q^{-1}\mathbf{z}_0 = [c_1, \dots, c_n]^T$：
   $$\mathbf{z}(t) = e^{At}\mathbf{z}_0 = Q e^{\Lambda t}(Q^{-1}\mathbf{z}_0) = Q e^{\Lambda t}\mathbf{c}$$
2. 展开对角矩阵乘向量：
   $$e^{\Lambda t}\mathbf{c} = \begin{bmatrix} c_1 e^{\lambda_1 t} \\ \vdots \\ c_n e^{\lambda_n t} \end{bmatrix}$$
3. 按列线性组合左乘 $Q = [\mathbf{v}_1\;\; \cdots\;\; \mathbf{v}_n]$：
   $$\mathbf{z}(t) = \begin{bmatrix}\mathbf{v}_1 & \cdots & \mathbf{v}_n\end{bmatrix}\begin{bmatrix} c_1 e^{\lambda_1 t} \\ \vdots \\ c_n e^{\lambda_n t} \end{bmatrix} = c_1 e^{\lambda_1 t}\mathbf{v}_1 + c_2 e^{\lambda_2 t}\mathbf{v}_2 + \cdots + c_n e^{\lambda_n t}\mathbf{v}_n \quad \blacksquare$$

---

## 8. 📌 本模块 Cheat Sheet 速抄清单

> 官方 `Reference_Midterm2.pdf` **已经给了** $2\times 2$ 逆矩阵公式，**但没有给**以下全部状态空间核心公式——这 5 条直接进你的 Cheat Sheet Page 3：

1. **特征值 & 二阶外挂**：$\lambda^2 - \operatorname{tr}(A)\lambda + \det(A) = 0$；若 $A=\begin{bmatrix}0&1\\-a_0&-a_1\end{bmatrix}$，秒写 $Q = \begin{bmatrix}1&1\\\lambda_1&\lambda_2\end{bmatrix}$。
2. **对角化、幂次与 $e^{At}$**：$AQ=Q\Lambda \implies A = Q\Lambda Q^{-1},\; A^k = Q\Lambda^k Q^{-1},\; e^{At} = Q e^{\Lambda t} Q^{-1}$（**验算**：$\left.e^{At}\right|_{t=0} = I$；**禁区**：$(e^{At})_{ij} \neq e^{A_{ij}t}$）。
3. **自由响应 & 强迫卷积**：
   $$\mathbf{z}(t) = e^{At}\mathbf{z}_0 + \int_0^t e^{A(t-\tau)}B\mathbf{u}(\tau)\,d\tau = \sum c_i e^{\lambda_i t}\mathbf{v}_i\;\; (\mathbf{c}=Q^{-1}\mathbf{z}_0)$$
   *(顺手抄一条卷积常用积分：$\int_0^t e^{a\tau}\sin(\omega\tau)\,d\tau = \frac{e^{at}}{a^2+\omega^2}(a\sin\omega t-\omega\cos\omega t)+\frac{\omega}{a^2+\omega^2}$)*
4. **解耦变换**：$\tilde{\mathbf{z}}=Q^{-1}\mathbf{z} \implies \tilde{A}=Q^{-1}AQ=\Lambda,\;\; \tilde{B}=Q^{-1}B,\;\; \tilde{C}=CQ,\;\; \tilde{\mathbf{z}}(0)=Q^{-1}\mathbf{z}(0)$。
5. **传递函数桥梁 & 稳定性**：$G(s)=C(sI-A)^{-1}B+D$；全 $\operatorname{Re}(\lambda)<0$ 渐近稳定，虚轴单根临界稳定，**任一 $\operatorname{Re}(\lambda)>0$ 或虚轴不可对角化重根（如 $\lambda=0,0$）不稳定**。

---

## 9. 英文题干高频关键词速查

- *"Rewrite the system in first-order / state-space form $\dot{z} = Az + Bu$"* $\to$ 最高阶导数放左边，**两边所有项（含输入 $B$！）全除以质量 $m$**
- *"Determine an invertible matrix $Q$ and a diagonal matrix $\Lambda$ such that $A = Q\Lambda Q^{-1}$"* $\to$ 特征值分解
- *"Compute the matrix exponential $e^{At}$"* $\to$ 算 $Qe^{\Lambda t}Q^{-1}$，算完代 $t=0$ 验算是否为 $I$
- *"The mass is released from rest from $x(0) = x_0$"* $\to$ $F=0$ 且 $\dot{x}(0)=0$，自由响应 $\mathbf{z}(t)=e^{At}\mathbf{z}_0$
- *"Define a change of state variables $\tilde{z} = Q^{-1}z$ to decouple the system"* $\to$ 算 $\tilde{A}=\Lambda, \tilde{B}=Q^{-1}B, \tilde{C}=CQ$
- *"Determine the stability of the system from its eigenvalues"* $\to$ 检查所有 $\operatorname{Re}(\lambda_i)$ 以及虚轴重根是否可对角化

---

## 10. 本章概念与实战自测（模拟 Final 易错点，共 6 题）

先不看上面，自己口算/想一遍，再点开核对：

1. **概念排雷**：已知 $A = \begin{bmatrix} 0 & 1 \\ -4 & -5 \end{bmatrix}$，有同学直接写成 $e^{At} = \begin{bmatrix} 1 & e^t \\ e^{-4t} & e^{-5t} \end{bmatrix}$。怎么用 2 秒一眼指出它错得离谱？
<details>
<summary>点击查看解析</summary>

代入 $t = 0$：该矩阵变成 $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \neq \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} = I$！而且 $A$ 不是对角矩阵，**绝对不能**对元素直接取指数，必须算 $Q e^{\Lambda t} Q^{-1}$。
</details>

2. **顺序防坑**：如果我在 `HW08 Q1` 里把特征值顺序反着排，写成 $\Lambda = \begin{bmatrix} -4 & 0 \\ 0 & -1 \end{bmatrix}$，那 $Q$ 必须怎么写？算出来的 $e^{At}$ 会改变吗？
<details>
<summary>点击查看解析</summary>

$Q$ 的两列也必须跟着互换，写成 $Q = \begin{bmatrix} 1 & 1 \\ -4 & -1 \end{bmatrix}$（第 1 列对应 $\lambda=-4$，第 2 列对应 $\lambda=-1$）。只要列顺序对齐，最终算出的 $e^{At}$ 和 $A^{100}$ **完全一模一样**，不会改变！
</details>

3. **稳定性陷阱**：比较下面两个系统的矩阵 $A$，判断它们分别是 asymptotically stable、marginally stable 还是 unstable：
   - (a) $A_1 = \begin{bmatrix} 0 & 1 \\ -9 & 0 \end{bmatrix}$
   - (b) $A_2 = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$
<details>
<summary>点击查看解析</summary>

- **(a) Marginally stable（临界稳定）**：$\lambda^2 + 9 = 0 \implies \lambda = \pm 3j$，虚轴上的**互异单根**，无右半平面根，自由响应为等幅振荡 $\cos(3t), \sin(3t)$，有界不发散。
- **(b) Unstable（不稳定）**：$\lambda^2 = 0 \implies \lambda = 0, 0$ 是虚轴上的**不可对角化重根**（仅有一个特征向量 $[1,0]^T$），对应 $\ddot{x}=0 \implies x(t) = x_0 + v_0 t$，只要 $v_0 \ne 0$ 就会线性发散到无穷大！
</details>

4. **桥梁计算**：对上面第 3(a) 题的系统 $A = \begin{bmatrix} 0 & 1 \\ -9 & 0 \end{bmatrix},\; B = \begin{bmatrix} 0 \\ 1 \end{bmatrix},\; C = \begin{bmatrix} 1 & 0 \end{bmatrix},\; D = 0$，用 $G(s) = C(sI - A)^{-1}B$ 算出传递函数 $G(s)$。
<details>
<summary>点击查看解析</summary>

$$sI - A = \begin{bmatrix} s & -1 \\ 9 & s \end{bmatrix}, \quad \det(sI - A) = s^2 + 9, \quad (sI - A)^{-1} = \frac{1}{s^2+9}\begin{bmatrix} s & 1 \\ -9 & s \end{bmatrix}$$
$$G(s) = \begin{bmatrix} 1 & 0 \end{bmatrix}\frac{1}{s^2+9}\begin{bmatrix} s & 1 \\ -9 & s \end{bmatrix}\begin{bmatrix} 0 \\ 1 \end{bmatrix} = \frac{1}{s^2 + 9}$$
*(刚好和原 ODE $\ddot{x}+9x=u$ 一致！)*
</details>

5. **解耦变换自查**：做坐标变换 $\tilde{\mathbf{z}} = Q^{-1}\mathbf{z}$ 后，新系统的输出矩阵 $\tilde{C}$ 应该写成 $Q^{-1}C$ 还是 $CQ$？变换后的新系统传递函数 $\tilde{G}(s)$ 和原系统 $G(s)$ 一样吗？
<details>
<summary>点击查看解析</summary>

- $\tilde{C} = CQ$（因为 $y = C\mathbf{z} = C(Q\tilde{\mathbf{z}}) = (CQ)\tilde{\mathbf{z}}$；而且 $C$ 是 $1\times n$ 行向量，维度上也只能右乘 $Q$）。
- **完全一样**！$\tilde{G}(s) = (CQ)(sI - Q^{-1}AQ)^{-1}(Q^{-1}B) + D = C Q Q^{-1}(sI-A)^{-1} Q Q^{-1}B + D = C(sI-A)^{-1}B + D = G(s)$。
</details>

6. **反向读模态变式**：如果某系统的自由响应是 $\mathbf{z}(t) = 5e^{-3t}\begin{bmatrix} 1 \\ 2 \end{bmatrix} - e^{-t}\begin{bmatrix} 1 \\ -1 \end{bmatrix}$，那么矩阵 $A$ 的特征值和对应特征向量是什么？当 $t$ 很大时，状态向量 $\mathbf{z}(t)$ 会沿着哪条直线方向趋近原点？
<details>
<summary>点击查看解析</summary>

- 特征值与特征向量：$\lambda_1 = -3,\;\mathbf{v}_1 = \begin{bmatrix}1\\2\end{bmatrix}$；$\lambda_2 = -1,\;\mathbf{v}_2 = \begin{bmatrix}1\\-1\end{bmatrix}$。
- $t$ 很大时，快模态 $e^{-3t}$ 早已衰减殆尽，只剩慢模态 $e^{-t}$ 主导，因此轨迹会沿着**慢特征向量 $\mathbf{v}_2 = \begin{bmatrix}1\\-1\end{bmatrix}$ 的方向**（即直线 $z_2 = -z_1$）趋近原点！
</details>
