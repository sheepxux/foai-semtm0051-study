# SEMTM0051 每日错题库 — `2026-12-08`

> 收录今天 **Unit Exam 1（Parts 1–2, Q1–Q13）** 全部失分点与留白题。按 **5 个核心错因**归类，每条含**当时写法 / 错因 + 考场满分写法**，睡前 5 分钟速览。

---

## 错因 A｜`kp06` + `kp07`：Week 3 公式表就在手边，但全空没代进去（失分 10/26）

> [!IMPORTANT]
> **Q5(b)、Q6(a)(b)、Q7(b)** 的公式全部原封不动印在考场最后一页 **Formula Sheet** 上！考场上遇到 `sigmoid` / `binary cross-entropy` / `multi-class cross-entropy`，**第一反应永远是翻最后一页直接代入计算器**，绝不能留白。

### 1. Q5（`kp06`）：`Sigmoid` 图像与计算
- **当时状况**：画了坐标轴后整题留白。
- **必背图像三要素（Q5a）**：
  1. 光滑 S 型曲线，严格递增；
  2. 必过中点 **$(0,\ 0.5)$**；
  3. 两条水平渐近线（`horizontal asymptotes`）：$x \to -\infty$ 时趋近 **$y = 0$**，$x \to +\infty$ 时趋近 **$y = 1$**。
- **直接代 Formula Sheet（Q5b）**：
  $$\sigma(-0.8) = \frac{1}{1 + e^{-(-0.8)}} = \frac{1}{1 + e^{0.8}} \approx 0.31002\dots \to \mathbf{0.310}\text{ (3 s.f.)}$$
  因为 $0.310 < 0.5$（或直接看 `logit` $-0.8 < 0$），预测类别 = **`0`**。

### 2. Q6（`kp06`）：`Binary Cross-Entropy` 二分类交叉熵
- **当时状况**：整题留白。
- **直接代 Formula Sheet**：$L = -y\ln p - (1-y)\ln(1-p)$，本题 $p = 0.85$：
  - **(a) $y = 1$**：$L = -\ln(0.85) = 0.1625\dots \to \mathbf{0.163}$ (3 s.f.)
  - **(b) $y = 0$**：$L = -\ln(1 - 0.85) = -\ln(0.15) = 1.8971\dots \to \mathbf{1.90}$ (3 s.f.，注意 `1.897` 四舍五入是 **`1.90`**，末尾 `0` 必须保留！)

### 3. Q12（`kp06`）：为什么 `logit` 要先过 `sigmoid` + 平局规则
- **当时状况**：整题留白。
- **考场满分答案**：
  - **(a)** *A raw `logit` can be any real number $(-\infty, +\infty)$, whereas `cross-entropy` requires a valid probability $p \in (0, 1)$ so that $\ln p$ and $\ln(1-p)$ are defined; `sigmoid` maps any real number smoothly into $(0, 1)$ and is differentiable for `gradient descent`.*
  - **(b)** $\sigma(0) = \dfrac{1}{1 + e^0} = \mathbf{0.5}$；课程平局规则（`tie-breaking`）：$p = 0.5$ 时预测类别 = **`0`**（保守判阴性）。

### 4. Q7(b) & Q13(a)(b)（`kp07`）：多分类 `cross-entropy`、平局规则、`mistake bound`
- **当时状况**：`softmax` 算出了概率，但后面的预测类别、交叉熵、错分上界全部留白。
- **考场满分步骤**：
  - **Q7(b)**：概率 $(0.665, 0.0900, 0.245)$ 中第 1 类最大 $\implies$ 预测类别 **`class 1`**；若真实类 $c = 3$，直接看 Formula Sheet：$L = -\ln(p_3) = -\ln(0.2447) = 1.4076\dots \to \mathbf{1.41}$ (3 s.f.)。
  - **Q13(a) 平局规则**：概率 $(0.0634, 0.468, 0.468)$ 中 class 2 与 class 3 并列最大 $\implies$ 选编号最小的 **`class 2`**。
  - **Q13(b) 错分上界**：$E(\boldsymbol{\theta}) \le \dfrac{L_{\mathrm{log}}}{\ln 2} = \dfrac{0.50}{0.6931} \approx 0.721$。因为错分次数 $E$ 只能是**非负整数**，小于等于 $0.721$ 的整数只有 **`0`** $\implies$ **`0` mistakes**。

---

## 错因 B｜`kp04`（Q4a + Q10 理由）：核心概念混淆——把“对 $x$ 非线性”当成“对参数非线性”（`misconception`）

- **当时写了什么**：
  - Q4(a)：*"$\ln x$ is a normal linear regression in parameter"*
  - Q10：*"because $x^2$ and $\sqrt{x}$ is Linear regression, but the $\cos(x)$ isn't"*
- **致命误区**：
  1. $x^2$、$\sqrt{x}$、$\ln x$、$\cos(x)$ **都不是**“linear regression”，它们全都是**对输入 $x$ 的非线性特征函数（`fixed nonlinear features`）**！
  2. 如果模型是 $y = w_1\cos(x)$，它**完全可以**用 `linear regression` 拟合（直接算一列 $\cos(x)$ 放进 $\boldsymbol{\Phi}$ 就行）！
  3. Model 2 $w_1\cos(w_2 x)$ 不能用线性回归的**唯一原因**是：**参数 $w_2$ 被锁死在非线性函数 $\cos(\cdot)$ 里面了**，所以整个模型不是 **linear in the parameters**！
- **考场满分模板（Q4a 直接背这 2 句）**：
  > *"The model is **linear in the parameters** $(w_0, w_1, w_2)$. We pre-compute the fixed nonlinear features $(1, x, \ln x)$ into the `transformed design matrix` $\boldsymbol{\Phi}$ and solve standard `linear regression` (using the `normal equations`)."*

---

## 错因 C｜`kp07`（Q7a + Q13a）：`3 significant figures (3 s.f.)` 规则混淆（`misconception`）

- **当时错在哪**：
  - Q7(a)：$1 / 11.107 = 0.09003\dots$ 写成了 **`0.09`**（只有 **1 位**有效数字！）。
  - Q13(a)：$e^{-1}/5.804 = 0.06338\dots$ 写成了 **`0.064`**（为了凑 `0.468 + 0.468 + 0.064 = 1` 硬改末位！）。
- **死规则（绝不再错）**：
  1. **开头的 `0` 不算有效数字**，从**第一个非零数字**开始数 3 位；末尾的 `0` 要保留：
     - `0.09003...` $\to$ 从 `9` 数 3 位 = **`0.0900`**
     - `0.06338...` $\to$ 从 `6` 数 3 位 = **`0.0634`**
     - `1.8971...` $\to$ 从 `1` 数 3 位 = **`1.90`**
  2. **四舍五入后的概率之和不需要硬凑成 `1.000`**！比如 `0.0634 + 0.468 + 0.468 = 0.9994` 完全正常，**禁止用 `1 - p2 - p3` 倒减**！
  3. 算 $\sum e^{a_j}$ 和除法时，用计算器里**完整精度的 `Ans`**，只对**最终答案**做 3 s.f. 四舍五入。

---

## 错因 D｜`kp05`（Q11）+ `kp03`（Q9）：概念英文复述卡壳

### 1. Q11（`kp05`）：`learning rate` $\eta$ 过大 / 过小
- **当时错在哪**：写成 *"If the ___ is stable, and it too small"*——① 忘了主语（`updates` / `loss`）；② 把**因果写反了**（题问“$\eta$ 太小/太大会怎样”，不是“怎么判断 $\eta$ 太小/太大”）。
- **考场满分 2 句（固定主语 + 动词）**：
  - **(a) Too small:** *Gradient descent **converges very slowly** (requires **many iterations** to reach the minimum).*
  - **(b) Too large:** *Parameter updates **overshoot** the minimum, causing the **loss to oscillate or diverge**.*

### 2. Q9（`kp03`）：`squared-error loss` vs `absolute loss` 抗异常值
- **当时错在哪**：(a) 只写了 `squared-error loss` 的 `mean = 2`，漏了 `absolute loss`；(b) 留白。
- **考场满分答案**：
  - **(a)** `squared-error loss`: $b^* = \text{mean} = \mathbf{2}$；`absolute loss`: $b^* = \text{median} = \mathbf{0}$（排序 `0, 0, 0, 0, 10` 最中间是 `0`）。
  - **(b)** **`Squared-error loss`** is more sensitive to `outliers`, because errors are **squared**, so a large outlier receives a **quadratically larger penalty** than under `absolute loss` (which penalises errors linearly).

---

## 错因 E｜细节扣分（粗心但真考必丢分）

1. **Q1(a) 行向量写成列向量（`kp01`）**：
   - 算出了 `(8, 8)`，但写成了列向量 $\begin{pmatrix} 8 \\ 8 \end{pmatrix}$！
   - 形状铁律：$(1 \times 2)(2 \times 2) = (1 \times 2)$，必须横着写 **$(8,\ 8)$**！Week 4–5 神经网络全程用行向量约定，形状写反会连环出错。
2. **Q8 抄漏负号 + 拼写（`kp02`）**：
   - 上一行明明写对了 $4w_2 - 3w_3$，下一行抄漏负号写成 `3`（应为 **`-3`**）！
   - 拼写是 **`scalar`**（结尾 `-ar`），不是 `scaler`。
3. **英文卷勿夹杂中文**：Q3 里写了 `可得`、`而`，真考统一写 `Thus` / `Since` 或纯公式。
