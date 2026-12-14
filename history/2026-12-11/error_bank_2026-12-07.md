# SEMTM0051 每日错题库 — `2026-12-07`

> 睡前 5 分钟速览用：每条包含**原题 + 当时错在哪 + 考场满分写法**。今天后面新出现的错题（含今晚全英文单元卷）我会实时追加进来。

---

## 错题 1｜`kp03`：`constant model` 统计量英文名（`memory_lapse`）
- **原题**：A `constant model` $f_b(x)=b$ minimises `squared-error loss` on $y = 2, 2, 5, 7$. What is the English name of $b^*$?
- **当时卡壳**：算对了 $b^* = 4$ 和 $r_3 = -1$，但忘了“平均值”的英文词。
- **必背记忆点**：
  - `squared-error loss` 最优常数 = **`mean`**（平均值，$\bar{y}$）
  - `absolute loss` 最优常数 = **`median`**（中位数，带 `med`）
  - 顺手防复发：`constant model` $f_b(x)=b$ **没有输入 $x$**，预测值永远是常数 $b^*$，绝不乘 $x$ 或 $y$。

---

## 错题 2｜`kp04`：`nonlinear basis functions` 与 `transformed design matrix` $\boldsymbol{\Phi}$（`memory_lapse` + 英文表达不准）
- **原题**：Consider $y = w_0 + w_1 x + w_2 e^x$. (1) Explain how it can be fitted using `linear regression`. (2) Write $\boldsymbol{\Phi}$ for $x_1 = 0,\ x_2 = 1$.
- **当时错在哪**：
  1. 把 $e^x$ 写成了 *"non-linear regression"*（错：$e^x$ 是特征函数，不是回归模型）；
  2. 忘了怎么从公式写出矩阵 $\boldsymbol{\Phi}$。
- **考场满分答案**：
  1. *"The model is **linear in the parameters** $(w_0, w_1, w_2)$, so we can pre-compute $(1, x, e^x)$ as **fixed features** (`basis functions`) and apply standard `linear regression` / `normal equations`."*
  2. 抠掉参数 $w_0, w_1, w_2$ 得 $\boldsymbol{\phi}(x) = (1,\ x,\ e^x)$（有 `intercept` $w_0$ 必加全 `1` 列；注意 $e^0 = 1$）：
     $$\boldsymbol{\Phi} = \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & e \end{pmatrix}.$$

---

## 错题 3｜`kp05`：线性回归 `gradient descent` 手算梯度（`careless`）
- **原题**：Compute $\nabla L_{\mathrm{sq}}(\boldsymbol{\theta}^{(0)}) = 2\mathbf{X}^\top\mathbf{r}^{(0)}$ for $(0, 2), (1, 5)$ with $\boldsymbol{\theta}^{(0)} = (0, 0)^\top$.
- **当时错在哪**：梯度第二项误用了前面例题的 $x_2 = 2$ 且漏负号，算成 `20`。
- **正确步骤**：本题 $\mathbf{X}^\top = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$，$\mathbf{r}^{(0)} = \begin{pmatrix} -2 \\ -5 \end{pmatrix}$，所以第二项 $= 2\big(0\cdot(-2) + 1\cdot(-5)\big) = -10$，完整梯度 $\begin{pmatrix} -14 \\ -10 \end{pmatrix}$。

---

## 错题 4｜`kp05`：`learning rate` $\eta$ 过大 / 过小的影响（`misread` + 主语错误）
- **原题**：In `gradient descent` $\boldsymbol{\theta}^{(t+1)} = \boldsymbol{\theta}^{(t)} - \eta\nabla L(\boldsymbol{\theta}^{(t)})$, what goes wrong if $\eta$ is (1) `too small` and (2) `too large`?
- **当时错在哪**：
  1. 1 和 2 顺序写反；
  2. 主语写成 *"the learning rate is not stable"*（错：$\eta$ 是写死的常数，震荡发散的是 **`parameter updates` 和 `loss`**）；
  3. 漏掉核心得分动词。
- **考场满分答案（2/2）**：
  1. **Too small**: *Gradient descent **converges very slowly** and requires **many iterations** to reach the minimum.*
  2. **Too large**: *The updates **overshoot** the minimum, causing the **loss to oscillate or diverge**.*

---

## 错题 5｜`kp07`：`Softmax` 3 位有效数字、平局规则与多分类 `cross-entropy`
- **原题**：`logits` $\mathbf{a} = (0, 2, 2)$，求 `softmax` 概率（3 s.f.）、预测类别、以及真类 $c=1$ 时的 `cross-entropy`。
- **当时错在哪**：
  1. $p_1 = 1 / 15.7781 = 0.06338\dots$，写成了 `0.064`（不能用 $1 - 0.468 - 0.468$ 倒减！且开头 `0` 不算有效数字，从 `6` 数 3 位是 **`0.0634`**）；
  2. 漏答第 2 问平局规则和第 3 问 $-\ln(p_1)$。
- **正确要点**：
  1. 概率：`0.0634, 0.468, 0.468`；
  2. 平局规则（`tie-breaking`）：class 2 与 class 3 并列最大 $\implies$ 选编号最小的 **`class 2`**；
  3. 真实类 $c = 1$ 的 `cross-entropy`：$L = -\ln(p_1) = -\ln(0.0634) \approx \mathbf{2.76}$。
