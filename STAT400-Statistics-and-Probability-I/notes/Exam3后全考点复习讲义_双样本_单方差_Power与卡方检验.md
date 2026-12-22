# STAT 400 · Exam 3（Mid 3）后全考点复习讲义：双样本推断、单方差检验、Power 与卡方检验

> **对应资料**：
> - 课件（`STAT 400/01 课件/03 估计、置信区间与假设检验/`）：`0802 Hypothesis Testing for Two Means Sp22.pdf`（含 `eg1 eg2 Sp23`）、`0803 Hypothesis Testing for Two Proportions Sp22.pdf`、`0803 Hypothesis Testing for One Variance Sp22.pdf`（含 `eg1 Sp23`）、`0805 Power of Hypothesis Tests Sp22.pdf`、`0901 Chi Square Goodness of Fit Sp22.pdf`、`0902 More Chi Square Tests Sp22.pdf`
> - 习题与公式表：`Discussion 13`（双均值 & 双比例专项）、`stat400-examfinal-Fa26-formulas.pdf`
>
> **复习定位**：Exam 3 已经覆盖了 MoM / MLE、单均值/单比例/单方差的置信区间 (CI)，以及单均值/单比例的假设检验。**Mid 3 之后一直到期末的新内容**一共 5 大板块——双均值 ($\mu_1 - \mu_2$)、双比例 ($p_1 - p_2$)、单方差 ($\sigma^2/\sigma$ 检验)、检验功效 (Power, $K(\mu)$) 以及卡方检验三兄弟 ($\chi^2$ Tests)。这些全部是 Final 的核心重头戏。

---

## 0. 开篇先记住 David Unger 的「5 步满分模板」

STAT 400 大题批改极其看重步骤完整度（*"Unsupported answers will not receive full credit"*）。只要做假设检验 (Hypothesis Testing)，不管哪种题型，一律按这 5 步写：

1. **定义参数 + 写出原假设与备择假设 ($H_0$ vs $H_1$ / $H_A$)**：用英文写清符号代表谁（如 $\mu_1 - \mu_2$），并标明单双尾。
2. **写出检验统计量 (Test Statistic) 与其在 $H_0$ 下的分布**：选对 $z$ / $t(\text{df})$ / $\chi^2(\text{df})$。
3. **算值 + 给证据（三选一，看题目要求）**：
   - **p-value 法**：算出 $p$-value 对比 $\alpha$；
   - **拒绝域 / 临界值法 (Critical Region / Rejection Region)**：比较检验统计量 $z^*$、$t^*$、$\chi^{2*}$ 与临界值；
   - **置信区间法 (Confidence Interval)**：仅限双尾检验（或单侧界对应单尾），看原假设零值 $0$（或 $\mu_0$）是否在 CI 外。
4. **做出统计决定 (Decision)**：要么 *Reject $H_0$*，要么 *Fail to reject $H_0$*（⚠️ **永远不要写 "Accept $H_0$"**！）。
5. **用题目背景语言写一句话结论 (Conclusion in context)**：必须出现 *"There is (or is not) significant evidence to suggest that..."* + 题目具体问题。

---

## 1. 双总体均值推断 ($\mu_1 - \mu_2$)

### 1.1 大白话物理直觉：为什么对比两组平均值要分 4 种情况？

想象你想比较两家咖啡店（或者两种教学法）的平均水平。在动手算之前，必须先回答 3 个灵魂问题——它们直接决定了你用哪个公式和哪个自由度 (degrees of freedom, $\text{df}$)：

1. **两份数据是不是「一对一对绑死」的？**
   - 如果是**同一批人**吃药前 vs 吃药后、或者同一辆车左轮 vs 右轮，这两列数字**不独立**！直接相减 $D_i = X_i - Y_i$，瞬间把「双样本」压扁成**单样本**问题，这就是 **配对检验 (Matched Pairs)**。
2. **如果两份数据互相独立，总体标准差 $\sigma_1, \sigma_2$ 知道吗？**
   - 知道 $\sigma_1, \sigma_2$ → 直接用**标准正态 $z$**（前提是正态总体或 $n_1, n_2$ 够大）。
   - 不知道 $\sigma_1, \sigma_2$（现实 95% 的情况），用样本标准差 $s_1, s_2$ 替代 → 必须换成 **Student's $t$ 分布**。
3. **不知道 $\sigma$ 时，两组的波动幅度（方差）看起来差不多吗？**
   - 如果两组的样本标准差差不多大（课堂黄金法则：**$0.5 \le \frac{s_1}{s_2} \le 2$**），说明两个总体的方差可能相等，可以把两组的波动信息「混到一个池子里」算一个更准的**合并标准差 (pooled SD, $s_p$)**，换来更大的自由度 $\text{df} = n_1 + n_2 - 2$。
   - 如果差得太远（比值 $<0.5$ 或 $>2$），就不能硬合并，各自保留各自的 $s_1^2/n_1 + s_2^2/n_2$（即 **Unpooled / Welch's $t$**）。

![双总体均值推断选型决策树](assets/post_mid3_01_two_means_decision.svg)

---

### 1.2 四种情形的公式与官方公式表对照

打开 `stat400-examfinal-Fa26-formulas.pdf` 第 2 页 `Sampling Distributions`，**老师只给了两行原材料**：
1. $\bar{X} - \bar{Y} \sim \text{Normal}\!\left(\mu_X - \mu_Y,\; \frac{\sigma_X^2}{n_X} + \frac{\sigma_Y^2}{n_Y}\right)$
2. $s_{\text{pooled}}^2 = \frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}$

考试时你要自己把这两行拼成对应的 $z$ / $t$ 统计量和置信区间：

| 情形 | 适用条件 | 检验统计量 (Test Stat) | $(1-\alpha)$ 双侧置信区间 (CI) | 自由度 ($\text{df}$) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Matched Pairs** | 数据一一配对，$D_i = X_i - Y_i$ | $T = \dfrac{\bar{D} - \delta_0}{s_D / \sqrt{n}}$ | $\bar{D} \pm t_{\alpha/2}\dfrac{s_D}{\sqrt{n}}$ | $\text{df} = n - 1$（$n$ 为对数） |
| **2. Two-Sample $z$** | 独立，正态或大样本，$\sigma_1,\sigma_2$ **已知** | $Z = \dfrac{(\bar{X} - \bar{Y}) - \Delta_0}{\sqrt{\frac{\sigma_1^2}{n_1} + \frac{\sigma_2^2}{n_2}}}$ | $(\bar{x} - \bar{y}) \pm z_{\alpha/2}\sqrt{\dfrac{\sigma_1^2}{n_1} + \dfrac{\sigma_2^2}{n_2}}$ | 无（用 $N(0,1)$） |
| **3. Pooled $t$** | 独立，$\sigma$ **未知**，且 $0.5 \le \frac{s_1}{s_2} \le 2$ | $T = \dfrac{(\bar{X} - \bar{Y}) - \Delta_0}{\sqrt{s_p^2\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}}$ | $(\bar{x} - \bar{y}) \pm t_{\alpha/2}\sqrt{s_p^2\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}$ | $\text{df} = n_1 + n_2 - 2$ |
| **4. Unpooled / Welch $t$** | 独立，$\sigma$ **未知**，不假设等方差 | $T = \dfrac{(\bar{X} - \bar{Y}) - \Delta_0}{\sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}}$ | $(\bar{x} - \bar{y}) \pm t_{\alpha/2}\sqrt{\dfrac{s_1^2}{n_1} + \dfrac{s_2^2}{n_2}}$ | 保守：$\min(n_1,n_2)-1$<br>Welch：$\left\lfloor \dfrac{(v_1+v_2)^2}{\frac{v_1^2}{n_1-1}+\frac{v_2^2}{n_2-1}} \right\rfloor$，其中 $v_i=\frac{s_i^2}{n_i}$ |

> [!TIP]
> **R 语言速查（$t$ 分布）**：
> - 求临界值 $t_{\alpha/2}(\text{df})$：`qt(1 - alpha/2, df)`
> - 求右尾 $p$-value $P(T \ge t^*)$：`1 - pt(t_star, df)`（或 `pt(t_star, df, lower.tail = FALSE)`）
> - 求双尾 $p$-value：`2 * (1 - pt(abs(t_star), df))`

---

### 1.3 课件原例逐行手算：Houston vs Melbourne 空气颗粒物（`0802 eg1 & eg2`）

**题目**：WHO 监测休斯顿 ($X$) 和墨尔本 ($Y$) 市中心悬浮颗粒物浓度（$\mu\text{g/m}^3$）。独立抽样得：
- 休斯顿：$n_x = 16,\; \bar{x} = 81.7,\; s_x = 28.3$
- 墨尔本：$n_y = 13,\; \bar{y} = 72.9,\; s_y = 25.6$

**(a) Example 1：在 $\alpha = 0.05$ 下检验休斯顿空气质量是否更差（即颗粒物平均浓度更高）**

1. **定义参数与假设**：
   令 $\mu_x, \mu_y$ 分别代表休斯顿与墨尔本市中心总体平均浓度，$\mu_{\text{diff}} = \mu_x - \mu_y$。
   $$H_0: \mu_x - \mu_y = 0 \quad \text{vs.} \quad H_1: \mu_x - \mu_y > 0 \quad (\text{右尾 right-tailed})$$
2. **3 个前置检查 (Preliminary Questions)**：
   - *Is data paired?* **No**（两个不同城市的独立样本）。
   - *Use $z$ or $t$?* **Use $t$**（总体方差 $\sigma_x^2, \sigma_y^2$ 未知）。
   - *Use pooled variance?* 检查比值 $\frac{s_x}{s_y} = \frac{28.3}{25.6} = 1.105 \in [0.5, 2]$ → **Yes，可以合并！**
   - 自由度：$\text{df} = n_x + n_y - 2 = 16 + 13 - 2 = 27$。
3. **计算合并标准差与 $t^*$、$p$-value**：
   $$s_p = \sqrt{\frac{(16-1)(28.3)^2 + (13-1)(25.6)^2}{16 + 13 - 2}} = 27.133$$
   $$t^* = \frac{(\bar{x} - \bar{y}) - 0}{\sqrt{s_p^2\left(\frac{1}{16} + \frac{1}{13}\right)}} = \frac{81.7 - 72.9}{10.131} = \frac{8.8}{10.131} = 0.869$$
   $$p\text{-value} = P(T_{27} \ge 0.869) = 1 - \text{pt}(0.869, 27) = 0.1964$$
4. **决定**：因为 $p\text{-value} = 0.1964 > \alpha = 0.05$，**Fail to reject $H_0$**。
5. **结论**：*There is **not** significant evidence to suggest that Houston's air quality is worse than Melbourne's.*

**(b) Example 2：构造 $\mu_x - \mu_y$ 的 95% 双侧置信区间**
查 $t_{0.025}(27) = \text{qt}(0.975, 27) = 2.052$：
$$(\bar{x} - \bar{y}) \pm t_{0.025}(27)\cdot s_p\sqrt{\frac{1}{16}+\frac{1}{13}} = 8.8 \pm 2.052 \times 10.131 = 8.8 \pm 20.79 = (-11.99,\; 29.59)\;\mu\text{g/m}^3$$
> **衔接 `Discussion 13 Ex 1`（白犀牛 vs 河马）**：如果这题对比三种 $\text{df}$，记住大小永远满足 **$\min(n_1,n_2)-1 \le \text{Welch df} \le n_1+n_2-2$**（如白犀牛 $n_1=9, s_1=450$ 与河马 $n_2=16, s_2=400$：$8 \le 15 \le 23$）。在允许等方差 ($0.5 \le s_1/s_2 \le 2$) 时，优先选 **Pooled $t$**，因为它的自由度最大、区间最窄、检出差异的 **Power 最高**！

---

## 2. 双总体比例推断 ($p_1 - p_2$)

### 2.1 大白话物理直觉：这一节在解决什么问题？为什么 CI 不合并而检验要合并？

先一句话分清它和第 1 节的区别：
- **第 1 节（双均值 $\mu_1 - \mu_2$）**比的是**「连续数字的平均值」**（如平均分、平均重量、平均浓度）；
- **这一节（双比例 $p_1 - p_2$）**比的是**「成功率 / 百分比 / 占比」**（每个样本只有“成功/失败、是/否”两种结果，如：A 药止痛率 $65\%$ vs B 药止痛率 $74\%$；男生选工科占比 vs 女生占比）。它干的活只有两件：① 用 CI 估两组成功率差几个百分点；② 用检验判断这个差距是真有效还是抽样碰巧。
- 因为是/否事件的方差被比例 $p(1-p)$ 唯一锁死了（不需要像均值那样另外猜 $\sigma$），所以**双比例永远只用正态 $z$ 分布，不用 $t$ 分布**！

接下来是本节最容易写反的一个细节，背后的逻辑用大白话一说就透：
- **做置信区间 (CI) 时**：我们手里没有任何预设假设，根本不知道总体 1 的比例 $p_1$ 和总体 2 的比例 $p_2$ 相不相等，所以**只能各算各的**（总体 1 用 $\hat{p}_1$ 估自己的方差，总体 2 用 $\hat{p}_2$ 估自己的方差）。
- **做假设检验 ($H_0: p_1 = p_2$) 时**：我们必须「先假设 $H_0$ 成立」！既然假设两边的真实比例原本就一模一样（$p_1 = p_2 = p$），那你抽来的两份样本其实都是从**同一个大水池**里舀出来的，把两边的成功次数和总数**倒在一起算一个总平均比例 $\hat{p} = \frac{y_1 + y_2}{n_1 + n_2}$**，才是在 $H_0$ 下最准的估计！

![双总体比例 CI 与假设检验对比](assets/post_mid3_02_two_prop_ci_vs_test.svg)

---

### 2.2 公式与对比

设两组样本比例分别为 $\hat{p}_1 = \frac{y_1}{n_1}$、$\hat{p}_2 = \frac{y_2}{n_2}$，当 $n_1, n_2$ 够大时：

- **双侧 $(1-\alpha)$ 置信区间（不合并，Unpooled）**：
  $$(\hat{p}_1 - \hat{p}_2) \pm z_{\alpha/2}\sqrt{\frac{\hat{p}_1(1-\hat{p}_1)}{n_1} + \frac{\hat{p}_2(1-\hat{p}_2)}{n_2}}$$
- **假设检验 $H_0: p_1 - p_2 = 0$（必须合并，Pooled）**：
  $$\hat{p} = \frac{y_1 + y_2}{n_1 + n_2}, \qquad Z = \frac{\hat{p}_1 - \hat{p}_2}{\sqrt{\frac{\hat{p}(1-\hat{p})}{n_1} + \frac{\hat{p}(1-\hat{p})}{n_2}}} \sim N(0, 1)$$

> [!WARNING]
> **官方公式表隐藏坑**：`stat400-examfinal-Fa26-formulas.pdf` 第 2 页只印了 $\hat{p}_1 - \hat{p}_2 \sim \text{Normal}\!\left(p_1-p_2, \frac{p_1(1-p_1)}{n_1}+\frac{p_2(1-p_2)}{n_2}\right)$，**没有印出合并比例 $\hat{p} = \frac{y_1+y_2}{n_1+n_2}$**！做 $H_0: p_1 = p_2$ 的检验时要自己记得合并，且**比例问题永远用 $z$，永远不用 $t$**。

---

### 2.3 课件原例逐行手算：非洲 vs 美洲低体重婴儿比例（`0803 twoprop Example 1`）

**题目**：令 $p_1, p_2$ 分别为非洲与美洲发展中国家低体重婴儿（$<2500\text{ g}$）的总体比例。随机抽样得非洲 $n_1 = 900$ 人中有 $y_1 = 135$ 例，美洲 $n_2 = 700$ 人中有 $y_2 = 77$ 例。在 $\alpha = 0.05$ 下检验 $H_0: p_1 = p_2$ vs $H_1: p_1 > p_2$。

1. **假设与临界域 (Critical Region)**：
   $$H_0: p_1 - p_2 = 0 \quad \text{vs.} \quad H_1: p_1 - p_2 > 0$$
   右尾 $\alpha = 0.05$ 临界值：$z_{0.05} = \text{qnorm}(0.95) = 1.645$，拒绝域为 **$Z^* \ge 1.645$**。
2. **计算 $\hat{p}_1, \hat{p}_2$ 与合并 $\hat{p}$**：
   $$\hat{p}_1 = \frac{135}{900} = 0.15, \quad \hat{p}_2 = \frac{77}{700} = 0.11, \quad \hat{p} = \frac{135 + 77}{900 + 700} = \frac{212}{1600} = 0.1325$$
3. **计算 $Z^*$ 与 $p$-value**：
   $$z^* = \frac{0.15 - 0.11}{\sqrt{0.1325(1 - 0.1325)\left(\frac{1}{900} + \frac{1}{700}\right)}} = \frac{0.04}{0.01709} = 2.341$$
   $$p\text{-value} = P(Z \ge 2.341) = 1 - \text{pnorm}(2.341) = 0.0096$$
4. **决定与结论**：
   因为 $z^* = 2.341 > 1.645$（且 $p = 0.0096 < 0.05$），**Reject $H_0$**。有显著统计证据表明非洲发展中国家的低体重婴儿比例高于美洲。

---

## 3. 单总体方差 / 标准差检验 ($\sigma^2$ 或 $\sigma$)

### 3.1 大白话物理直觉：为什么方差不听 $z$ 和 $t$ 的话，偏要用歪歪扭扭的 $\chi^2$？

均值比较的是「中心位置」，左右对称（可能偏高也可能偏低），所以用对称的 $z$ 和 $t$；而**方差 (variance) $\sigma^2$ 或标准差 (SD) $\sigma$ 衡量的是「稳定性/波动大小」**，它永远非负（$\ge 0$），没有负数，分布天生**向右拖着一条长尾巴**——这就是**卡方分布 (Chi-Square distribution, $\chi^2$)**。

因为 $\chi^2$ **左右不对称**：
- **左尾临界值和右尾临界值绝对不是正负对称的**，你必须分别查左右两个正数；
- 适用前提要求比较高：**总体必须近似正态分布 (approximately Normal)**（因为检验方差不像检验均值那样有 CLT 兜底，$s^2$ 对非正态很敏感）。

![单方差检验非对称卡方分布三联图](assets/post_mid3_03_one_var_chi2_tails.svg)

---

### 3.2 公式、拒绝域与 R 语法「上下尾反着来」防坑

官方公式表第 2 页给出了核心抽样分布（当 $X_i$ i.i.d. 正态时）：
$$\chi^2 = \frac{(n - 1)s^2}{\sigma_0^2} \sim \chi^2(n - 1)$$

- **温习双侧 CI（公式表直接印了）**：
  $$\left(\frac{(n-1)s^2}{\chi^2_{\alpha/2}(n-1)},\; \frac{(n-1)s^2}{\chi^2_{1-\alpha/2}(n-1)}\right)$$
  *(口诀：分母越大整个分数越小，所以**大的右尾临界值 $\chi^2_{\alpha/2}$ 放左边分母**；若题目问 $\sigma$ 的区间，算完直接两端开根号！)*

- **三类检验的拒绝域与 R 代码（记死：课本下标 = 右侧面积，R 参数 = 左侧面积！）**：

| 检验类型 | 备择假设 $H_1$ | 拒绝域（手算/查表记号） | R 求临界值（`df = n - 1`） | R 求 $p$-value |
| :--- | :--- | :--- | :--- | :--- |
| **左尾** | $\sigma^2 < \sigma_0^2$ (或 $\sigma < \sigma_0$) | $\chi^{2*} \le \chi^2_{1-\alpha}(n-1)$ | `qchisq(alpha, df)` | `pchisq(chi2_star, df)` |
| **右尾** | $\sigma^2 > \sigma_0^2$ (或 $\sigma > \sigma_0$) | $\chi^{2*} \ge \chi^2_{\alpha}(n-1)$ | `qchisq(1 - alpha, df)` | `1 - pchisq(chi2_star, df)` |
| **双尾** | $\sigma^2 \ne \sigma_0^2$ (或 $\sigma \ne \sigma_0$) | $\chi^{2*} \le \chi^2_{1-\alpha/2}$ 或 $\ge \chi^2_{\alpha/2}$ | `qchisq(c(alpha/2, 1-alpha/2), df)` | `2 * min(pchisq(chi2_star, df), 1 - pchisq(chi2_star, df))` |

> [!CAUTION]
> **Exam 3a / Final 最高频坑**：题目经常只给**标准差 $\sigma_0$**（比如 $\sigma = 7$）和**样本标准差 $s$**（比如 $s = 4.48$），代入公式 $\chi^2 = \frac{(n-1)s^2}{\sigma_0^2}$ 时**千万别忘了给 $s$ 和 $\sigma_0$ 平方**！

---

### 3.3 课件原例逐行手算：试卷分数标准差是否变小了（`0803 onevar eg1`）

**题目**：随机抽取 $n = 12$ 份试卷，算得样本标准差 $s = 4.48$。目前普遍认为标准差为 $\sigma = 7$。在 $\alpha = 0.05$ 下，是否有足够证据说明总体标准差低于 $7$？

1. **假设**：$H_0: \sigma = 7$ vs $H_1: \sigma < 7$（左尾 left-tailed）。
2. **统计量与分布**：$\chi^2 = \frac{(n-1)s^2}{\sigma_0^2} \sim \chi^2(11)$。
3. **计算统计量与两种证据**：
   $$\chi^{2*} = \frac{(12 - 1)\cdot (4.48)^2}{7^2} = \frac{11 \times 20.0704}{49} = 4.5056$$
   - **临界值法**：左尾 $\alpha = 0.05$，$\text{df}=11$ 对应的左尾临界值 $\chi^2_{0.95}(11) = \text{qchisq}(0.05, 11) = 4.575$。因为 $4.5056 < 4.575$，落入左尾拒绝域！
   - **p-value 法**：$p\text{-value} = P(\chi^2_{11} \le 4.5056) = \text{pchisq}(4.5056, 11) = 0.0472 < 0.05$。
4. **决定与结论**：**Reject $H_0$**。有显著统计证据表明当前考试成绩的总体标准差小于 $7$。

---

## 4. 假设检验的功效 (Power of Hypothesis Tests)

### 4.1 大白话物理直觉：为什么法官判案会有两种冤假错案？

Unger 教授在 `0805` 课件开篇把假设检验比作**陪审团审判 (Trial by Jury)**——被告一开场默认无罪 ($H_0$ 为真)：

| 真实情况 \ 陪审团判决 | 不拒绝 $H_0$（判无罪） | 拒绝 $H_0$（判有罪） |
| :--- | :---: | :---: |
| **$H_0$ 其实为真（好人无辜）** | 正确释放 | **Type I Error（冤枉好人）**，概率 $= \alpha$ |
| **$H_0$ 其实为假（真有犯罪）** | **Type II Error（放走坏人）**，概率 $= \beta$ | **正确抓获坏人**，概率 $= 1 - \beta =$ **Power** |

所以 **Power（功效 / 检出力）** 的大白话意思就是：
> **「如果 $H_0$ 真的是错的（比如新药真的有效、真实均值变成了 $\mu_1$），你的检验方法能成功揪出它并拒绝 $H_0$ 的概率有多大？」**

![Power与Type I/II错误双曲线及Power曲线](assets/post_mid3_04_power_errors_curves.svg)

> [!WARNING]
> **课件第 4 页专门吐槽的记号坑**：
> - 字母 $\beta$ 单独写通常指 **Type II error 的概率**（$\beta = P(\text{Fail to reject } H_0 \mid H_0 \text{ is false})$）；
> - 但某些地方会把 Power 函数写成 $\beta(\theta)$；
> - **本课课本和官方公式表**把 Power 函数记为 **$K(\mu)$ 或 $\kappa(\mu)$**！记住公式表第 2 页底部给的两行：
>   - 右尾 $H_1: \mu > \mu_0$：$\kappa(\mu) = P(\bar{X} > \bar{x}_{\text{critical value}} \mid \mu = \mu_1)$
>   - 左尾 $H_1: \mu < \mu_0$：$\kappa(\mu) = P(\bar{X} < \bar{x}_{\text{critical value}} \mid \mu = \mu_1)$
> - 特别推论：当真正均值正好就是原假设值 $\mu = \mu_0$ 时，$K(\mu_0) = P(\text{Reject } H_0 \mid \mu = \mu_0) = \alpha$！

---

### 4.2 万能 2 步计算法 + 课件双原例逐行手算

无论题目给没给显著性水平 $\alpha$，求 Power 永远只有这两步：
- **Step 1（站在红曲线 $H_0$ 上定门槛）**：找到拒绝 $H_0$ 的样本均值边界 $\bar{x}_{\text{crit}}$（如果题目直接给了类似 "reject if $\bar{x} \ge 62$" 的规则，Step 1 直接跳过！）。
- **Step 2（跳到蓝曲线 $H_1: \mu = \mu_1$ 上算面积）**：把总体均值换成新的 $\mu_1$（标准差仍是 $\sigma/\sqrt{n}$），计算 $\bar{X}$ 落入 Step 1 那个拒绝域的概率！

#### 原例 1：Zoom vs Twitch 教学对比（`Example 8.5-2`）
- **背景**：成绩 $X_i \sim N(\mu, 100)$（即 $\sigma = 10$），抽样 $n = 25$，故 $\bar{X} \sim N(\mu, \frac{100}{25}) = N(\mu, 4)$，标准误 $\text{SE} = 2$。检验 $H_0: \mu = 60$ vs $H_1: \mu > 60$，规则为 **$\bar{x} \ge 62$ 时拒绝 $H_0$**。
- **求 Power 函数 $K(\mu)$**：
  $$K(\mu) = P(\bar{X} \ge 62 \mid \mu) = P\!\left(Z \ge \frac{62 - \mu}{2}\right) = 1 - \Phi\!\left(\frac{62 - \mu}{2}\right)$$
- **代入几个关键点**：
  - $\mu = 60$（即 $H_0$ 为真）：$K(60) = P(Z \ge 1) = 0.1587$ —— **这正是该规则的 $\alpha$！**
  - $\mu = 62$：$K(62) = P(Z \ge 0) = 0.5000$
  - $\mu = 64$：$K(64) = P(Z \ge -1) = 0.8413$（此时 Type II error $\beta = 1 - 0.8413 = 0.1587$）
  - R 一行：`1 - pnorm(62, mean = mu, sd = 2)`

#### 原例 2：每天咖啡摄入量（`0805 Example 2`）
- **背景**：$X_i \sim N(\mu, 16^2)$，$n = 16 \implies \text{SE}(\bar{X}) = \frac{16}{\sqrt{16}} = 4$。检验 $H_0: \mu = 100$ vs $H_1: \mu > 100$，显著性水平 **$\alpha = 0.01$**。求在真实均值 **$\mu = 108$** 时的 Power。
- **Step 1（求临界线 $\bar{x}_{\text{crit}}$）**：
  在 $H_0$ 下 $\alpha = 0.01$ 对应 $z_{0.01} = \text{qnorm}(0.99) = 2.326$，所以
  $$\bar{x}_{\text{crit}} = 100 + 2.326 \times 4 = 109.304$$
  即当 $\bar{x} \ge 109.304$ 时拒绝 $H_0$。
- **Step 2（跳到 $\mu = 108$ 算 Power）**：
  $$\text{Power}(108) = P(\bar{X} \ge 109.304 \mid \mu = 108) = P\!\left(Z \ge \frac{109.304 - 108}{4}\right) = P(Z \ge 0.326) = 0.3722$$
- **课件追问：如果把 $\alpha$ 放宽到 $0.05$ 呢？**
  - $z_{0.05} = 1.645 \implies \bar{x}_{\text{crit}} = 100 + 1.645 \times 4 = 106.58$（拒绝门槛降低了！）
  - $\text{Power}(108) = P\!\left(Z \ge \frac{106.58 - 108}{4}\right) = P(Z \ge -0.355) = 0.6388$（Power 大幅提升！）

---

### 4.3 概念必考：怎么提高 Power？理想的 Power 函数长什么样？

1. **提升 Power 的 4 个方向**：
   - **真实差异 $|\mu_1 - \mu_0|$ 越大** → 两座山峰离得越远 → Power $\uparrow$
   - **样本量 $n$ 越大**（或总体标准差 $\sigma$ 越小）→ $\text{SE} = \sigma/\sqrt{n}$ 变小，山峰变瘦，重叠减少 → Power $\uparrow$
   - **显著性水平 $\alpha$ 越大**（如 $0.01 \to 0.05$）→ 门槛变松，Type I error 变大但 Type II error $\beta$ 变小 → Power $\uparrow$
2. **理想检验的 Power 函数（课件第 10 页 `Ideal Power Function`）**：
   在 $H_0$ 成立区域（$\theta \in \Theta_0$）恒为 **$0$**（永不冤枉好人），在 $H_1$ 成立区域（$\theta \in \Theta_1$）直接跳成 **$1$**（百分之百抓出坏人）的**阶跃函数 (step function)**——现实中因样本有限无法达到，只能通过加大 $n$ 逼近它。

---

## 5. 卡方检验三兄弟 ($\chi^2$ Tests)

前面学的 $z$ / $t$ 都是在和**数字（均值、比例、方差）**较劲；到了第 9 章，我们处理的是**「分类计数表 (counts in categories / contingency tables)」**。比如：骰子六面准不准？男生女生选专业比例一样吗？

这三个检验共享**同一颗心脏**，但**抽样方式和问法不同**：

![卡方检验三兄弟辨析全景图](assets/post_mid3_05_chi2_three_brothers.svg)

### 5.1 核心统一公式与 3 条铁律

$$\chi^2 = \sum_{\text{all cells}} \frac{(\text{Obs} - \text{Exp})^2}{\text{Exp}} \sim \chi^2(\text{df})$$

1. **永远只看右尾 (Right-tailed only)**：为什么？因为只要有哪怕一个格子的实测频数 $\text{Obs}$ 跟理论期望 $\text{Exp}$ 差得很远，分子 $(\text{Obs} - \text{Exp})^2$ 就会暴涨，$\chi^2$ 只能往大的方向跑！所以：
   - 拒绝域：$\chi^{2*} \ge \chi^2_{\alpha}(\text{df})$
   - $p$-value：`1 - pchisq(chi2_star, df)`（或 `pchisq(chi2_star, df, lower.tail = FALSE)`）
2. **大样本近似前提**：Pearson 1900 年提出的这个检验是**大样本近似**，课堂硬条件是**所有格子的期望频数 $\text{Exp} \ge 5$**（是**期望 $\text{Exp} \ge 5$**，不是实测 $\text{Obs} \ge 5$！）。
3. **三兄弟一眼区分法**：

| 检验名称 | 表格维度 | 抽样方式（一眼辨别） | 期望频数 $\text{Exp}$ 怎么算 | 自由度 $\text{df}$ |
| :--- | :--- | :--- | :--- | :--- |
| **1. Goodness of Fit (拟合优度)** | 一维：$1 \times k$ 格 | **1 份样本**，照单全收分进 $k$ 个类 | $\text{Exp}_i = n \cdot p_{i0}$ | **$k - 1$** |
| **2. Homogeneity (同质性)** | 二维：$r \times c$ 列联表 | **$r$ 个独立样本**，**有一边边际总数事先固定**（如固定抽 50 个男生、50 个女生） | $\text{Exp}_{ij} = \dfrac{\text{Row}_i \times \text{Col}_j}{N}$ | **$(r-1)(c-1)$** |
| **3. Independence (独立性)** | 二维：$r \times c$ 列联表 | **1 个大样本 $N$**，按两个分类特征交叉装格，**行和列边际都不固定** | $\text{Exp}_{ij} = \dfrac{\text{Row}_i \times \text{Col}_j}{N}$ | **$(r-1)(c-1)$** |

---

### 5.2 课件 3 道原例逐行手算

#### 原例 1：Goodness of Fit — Molly 手写的「随机数字」真随机吗？（`0901 Ex 9.1-1`）
- **背景**：人手编随机数时，往往不愿连续写相同数字（如 `5 5`）或相邻递增/递减数字（如 `5 6` 或 `5 4`）。真随机数字序列中，相邻两位数**相同**的概率应为 $p_{10} = \frac{1}{10}$，**相邻（差 1）**的概率应为 $p_{20} = \frac{2}{10}$，其余情况为 $p_{30} = \frac{7}{10}$。Molly 写了 $51$ 个数字（构成 **$n = 50$ 对相邻数对**），在 $\alpha = 0.05$ 下检验是否随机。
- **统计实测频数 $\text{Obs}$ 与期望频数 $\text{Exp}$**：
  - 数完 50 对得到：相同 $= 0$ 对，相邻 $= 8$ 对，其它 $= 42$ 对。
  - 期望频数：$\text{Exp}_1 = 50 \times 0.1 = 5$，$\text{Exp}_2 = 50 \times 0.2 = 10$，$\text{Exp}_3 = 50 \times 0.7 = 35$（全 $\ge 5$ ✓）。
- **计算 $\chi^{2*}$ 与判定**：
  $$\chi^{2*} = \frac{(0 - 5)^2}{5} + \frac{(8 - 10)^2}{10} + \frac{(42 - 35)^2}{35} = 5 + 0.4 + 1.4 = 6.80$$
  自由度 $\text{df} = 3 - 1 = 2$。临界值 $\chi^2_{0.05}(2) = \text{qchisq}(0.95, 2) = 5.991$；$p\text{-value} = 1 - \text{pchisq}(6.80, 2) = 0.0334$。
- **结论**：$6.80 > 5.991$（$p = 0.0334 < 0.05$），**Reject $H_0$**——Molly 编的数字序列看起来并不真正随机。

#### 原例 2：Homogeneity — 两位老师给分分布一样吗？（`0902` 课件 p.6–8）
- **背景**：分别从两位老师（Group I, Group II）各独立抽 **50 名**学生（行边际固定为 $50, 50$ → **Homogeneity**），统计 A/B/C/D/F 分布：
  - Group I：`8, 13, 16, 10, 3`（合计 50）
  - Group II：`4, 9, 14, 16, 7`（合计 50）
  - 列合计分别为 `12, 22, 30, 26, 10`，总人数 $N = 100$。
- **算期望频数 $\text{Exp}$**：因为两行总人数都是 $50$（各占一半），每个等级的期望人数正好都是列合计的一半：`6, 11, 15, 13, 5`（全 $\ge 5$ ✓）。
- **算 $\chi^{2*}$ 与判定**：
  $$\chi^{2*} = \frac{(8-6)^2}{6} + \frac{(13-11)^2}{11} + \frac{(16-15)^2}{15} + \frac{(10-13)^2}{13} + \frac{(3-5)^2}{5} + \text{Group II 同理5项} = 5.18$$
  自由度 $\text{df} = (2-1)(5-1) = 4$。在 $\alpha = 0.05$ 下，临界值 $\chi^2_{0.05}(4) = 9.488$；$p\text{-value} = 1 - \text{pchisq}(5.18, 4) = 0.269$。
- **结论**：$5.18 < 9.488$，**Fail to reject $H_0$**——没有显著证据说明两位老师的给分分布不同。

#### 原例 3：Independence — Iowa 大学性别与学院独立吗？（`0902` 课件 p.9–10）
- **背景**：**随机抽取 1 个大样本共 400 名**本科生（行与列边际均为抽样后自然统计，未预设 → **Independence**），按 Gender（Male 190, Female 210）与 5 个 College（Business 35, Engineering 20, Liberal Arts 320, Nursing 15, Pharmacy 10）交叉制表，在 $\alpha = 0.01$ 下检验是否独立。
- **算期望频数 $\text{Exp} = \frac{\text{Row}\times\text{Col}}{400}$**：
  - 如 Male–Business：$\frac{190 \times 35}{400} = 16.625$；Male–Engineering：$\frac{190 \times 20}{400} = 9.5$；Male–Pharmacy：$\frac{190 \times 10}{400} = 4.75$（注意此格略低于 5，严格来说需留意近似精度）。
- **算 $\chi^{2*}$ 与判定**：
  $$\chi^{2*} = \frac{(21-16.625)^2}{16.625} + \frac{(14-18.375)^2}{18.375} + \cdots + \frac{(4-5.25)^2}{5.25} = 18.93$$
  自由度 $\text{df} = (2-1)(5-1) = 4$。在 $\alpha = 0.01$ 下，临界值 $\chi^2_{0.01}(4) = \text{qchisq}(0.99, 4) = 13.277$；$p\text{-value} = 1 - \text{pchisq}(18.93, 4) = 0.00081$。
- **结论**：$18.93 > 13.277$（$p = 0.00081 < 0.01$），**Reject $H_0$**——有极显著证据表明该校学生的性别与所在学院**不独立**（存在关联）。

---

## 6. Mid 3 后全考点选型总速查表

| 你想推断/检验什么？ | 关键前置判断 | 分布 & $\text{df}$ | 核心公式（检验统计量 / CI） | 易错提醒 |
| :--- | :--- | :--- | :--- | :--- |
| **两均值差 $\mu_1 - \mu_2$** | **配对** ($D_i = X_i - Y_i$) | $t(n-1)$ | $T = \frac{\bar{D}-\delta_0}{s_D/\sqrt{n}}$ | $n$ 是**对数**，不是总人数 $2n$ |
| **两均值差 $\mu_1 - \mu_2$** | 独立，**$\sigma_1,\sigma_2$ 已知** | $N(0,1)$ | $Z = \frac{(\bar{X}-\bar{Y})-\Delta_0}{\sqrt{\sigma_1^2/n_1+\sigma_2^2/n_2}}$ | 只有已知**总体** SD 才用 $z$ |
| **两均值差 $\mu_1 - \mu_2$** | 独立，未知 $\sigma$，**$0.5 \le \frac{s_1}{s_2} \le 2$** | $t(n_1+n_2-2)$ | $s_p^2 = \frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}$ | 用 $s_p\sqrt{\frac{1}{n_1}+\frac{1}{n_2}}$ |
| **两均值差 $\mu_1 - \mu_2$** | 独立，未知 $\sigma$，**方差不等** | $t(\text{保守或 Welch})$ | $T = \frac{(\bar{X}-\bar{Y})-\Delta_0}{\sqrt{s_1^2/n_1+s_2^2/n_2}}$ | Welch $\text{df}$ **向下取整** |
| **两比例差 $p_1 - p_2$** | CI 用**各自**；$H_0:p_1=p_2$ 用**合并** | $N(0,1)$ | CI：各自 $\hat{p}_i$；Test：$\hat{p}=\frac{y_1+y_2}{n_1+n_2}$ | **永远用 $z$**，绝不用 $t$ |
| **单方差 $\sigma^2$ / $\sigma$** | 需总体近似正态 | $\chi^2(n-1)$ | $\chi^2 = \frac{(n-1)s^2}{\sigma_0^2}$ | 记得平方 $s,\sigma_0$；R `qchisq` 用左尾 |
| **检验功效 Power** | 给定 $\mu_1$ 和拒绝规则/$\alpha$ | $N(\mu_1, \sigma^2/n)$ | ① 在 $H_0$ 定 $\bar{x}_{\text{crit}}$；② 在 $\mu_1$ 算拒绝概率 | $K(\mu_0) = \alpha$；分母用 $\sigma/\sqrt{n}$ |
| **$\chi^2$ Goodness of Fit** | 1 份样本分 $k$ 格 | $\chi^2(k-1)$ | $\sum \frac{(\text{Obs}-\text{Exp})^2}{\text{Exp}},\;\text{Exp}_i=np_{i0}$ | 右尾；要求所有 $\text{Exp}\ge 5$ |
| **$\chi^2$ Homogeneity** | $r$ 个独立样本（一边固定） | $\chi^2((r-1)(c-1))$ | $\text{Exp}_{ij}=\frac{\text{Row}_i\cdot\text{Col}_j}{N}$ | 右尾；问「分布是否相同」 |
| **$\chi^2$ Independence** | 1 个大样本交叉分两类（边际自由） | $\chi^2((r-1)(c-1))$ | $\text{Exp}_{ij}=\frac{\text{Row}_i\cdot\text{Col}_j}{N}$ | 右尾；问「两变量是否独立」 |

---

## 7. 英文题干高频关键词速查

- *"paired / matched pairs / before and after"* → 配对样本 $t$ 检验，先作差 $D_i = X_i - Y_i$，$\text{df} = n - 1$
- *"assume population variances are equal / pooled variance"* → Pooled $t$ 检验，$\text{df} = n_1 + n_2 - 2$
- *"Welch's t / conservative degrees of freedom"* → Unpooled $t$ 检验，不能用 $s_{\text{pooled}}$
- *"Type I error ($\alpha$) / Type II error ($\beta$) / Power of the test"* → $K(\mu) = P(\text{Reject } H_0 \mid \mu)$，Power $= 1 - \beta$
- *"goodness of fit / fits the claimed distribution"* → $\chi^2$ 拟合优度检验，$\text{df} = k - 1$
- *"share the same distribution across populations / fixed margins"* → $\chi^2$ 同质性检验，$\text{df} = (r-1)(c-1)$
- *"associated / independent / contingency table / no margins fixed"* → $\chi^2$ 独立性检验，$\text{df} = (r-1)(c-1)$

---

## 8. 期末概念与实操自测（先自己想 10 秒，再点开核对）

1. **选型判断**：测 12 名选手穿 A 牌跑鞋和 B 牌跑鞋各自的 1000 米成绩（每人两双都测一次），应该用 Pooled $t$ 还是 Matched Pairs $t$？自由度是多少？
<details>
<summary>点击查看解析</summary>

**Matched Pairs $t$**，自由度 $\text{df} = 12 - 1 = 11$。因为 A、B 两组数据来自**同一批人**，左右两列高度相关，不是独立双样本，必须先算每人的差值 $D_i = X_i - Y_i$。
</details>

2. **公式辨析**：做双比例假设检验 $H_0: p_1 = p_2$ 时要算合并比例 $\hat{p} = \frac{y_1+y_2}{n_1+n_2}$，那构造 $p_1 - p_2$ 的 95% 置信区间时，也能用这个 $\hat{p}$ 吗？为什么？
<details>
<summary>点击查看解析</summary>

**不能！** 做 CI 时并没有假设 $p_1 = p_2$，必须各自用 $\hat{p}_1$ 和 $\hat{p}_2$ 算标准误 $\sqrt{\frac{\hat{p}_1(1-\hat{p}_1)}{n_1} + \frac{\hat{p}_2(1-\hat{p}_2)}{n_2}}$。只有假设检验在 $H_0: p_1 = p_2$ 成立的前提下才能合并。
</details>

3. **R 代码纠错**：做右尾方差检验 $H_1: \sigma^2 > \sigma_0^2$（$\alpha = 0.05$，$n = 20$），有同学写临界值为 `qchisq(0.05, df = 19)`，错在哪里？正确该怎么写？
<details>
<summary>点击查看解析</summary>

`qchisq(0.05, 19)` 算的是**左侧**面积为 $0.05$ 的小数值（左尾临界值），而右尾检验要的是**右侧**面积为 $0.05$ 的大数值！正确写法：`qchisq(0.95, df = 19)`（或 `qchisq(0.05, df = 19, lower.tail = FALSE)`）。
</details>

4. **Power 概念秒杀**：某右尾均值检验 $H_0: \mu = 50$ vs $H_1: \mu > 50$，在显著性水平 $\alpha = 0.05$ 下进行。请问 Power 函数在 $\mu = 50$ 处的取值 $K(50)$ 等于多少？如果想在不增加样本量 $n$ 的前提下提高 Power，代价是什么？
<details>
<summary>点击查看解析</summary>

- **$K(50) = \alpha = 0.05$**（因为 $\mu = 50$ 时 $H_0$ 为真，拒绝 $H_0$ 的概率正好就是 Type I error 的概率 $\alpha$）。
- 不增加 $n$ 想提高 Power，只能**增大 $\alpha$**（比如从 $0.01$ 提到 $0.05$），代价是 **Type I error 概率上升**（更容易冤枉好人）。
</details>

5. **卡方双尾坑**：为什么卡方拟合优度、同质性、独立性检验**从来不做左尾或双尾**，而单方差检验 $\chi^2 = \frac{(n-1)s^2}{\sigma_0^2}$ 却分左尾、右尾和双尾？
<details>
<summary>点击查看解析</summary>

- **单方差检验**：$\chi^2$ 的大小直接反映 $s^2$ 与 $\sigma_0^2$ 的比值——方差变小会让统计量落在最左边，方差变大会落在最右边，所以需要区分左/右/双尾。
- **卡方三兄弟**：$\chi^2 = \sum \frac{(\text{Obs}-\text{Exp})^2}{\text{Exp}}$ 是所有格子偏离度的**平方和**，只要模型不合就会偏大（绝不会因为“拟合太坏”而变小），$\chi^2 \approx 0$ 反而说明实测和理论贴得极其完美！因此永远只看**右尾**。
</details>

6. **Homogeneity vs Independence**：某研究从大一、大二、大三、大四**各随机抽取 100 名**学生，调查他们最常用的 AI 工具（ChatGPT / Claude / Gemini / 其他），想比较四个年级的偏好分布是否相同。这是 Homogeneity 还是 Independence？自由度 $\text{df}$ 是多少？
<details>
<summary>点击查看解析</summary>

- **$\chi^2$ Test of Homogeneity（同质性检验）**！因为四个年级的样本量被事先固定为各 $100$ 人（一边边际总数固定，属于 4 个独立样本）。
- 行 $r = 4$、列 $c = 4$，自由度 $\text{df} = (4-1)(4-1) = 9$。
</details>
