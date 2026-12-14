# SEMTM0051 每日错题库 — `2026-12-09`

> 收录 **Cumulative Exam 2（Q1–Q22，37 / 60 = 62%）** 剩余漏洞。按考场最容易提分的 **4 块**整理，睡前 3 分钟复盘。

---

## 1. 两个 `I can't` 必背概念（Q16a + Q18 + Q22c，共 5 分送分题！）

### Q16(a)｜为什么二分类 `logit` 必须先过 `sigmoid` 再算 `cross-entropy`？
> **考场满分英文（2 句）**：
> *"A raw `logit` $s$ can be any real number in $(-\infty, +\infty)$, whereas `binary cross-entropy` requires a valid probability $p \in (0, 1)$ so that $\ln p$ and $\ln(1-p)$ are defined. `Sigmoid` maps $\mathbb{R}$ smoothly into $(0, 1)$ and is differentiable for `gradient descent`."*

### Q18(a)｜为什么不能直接用 `gradient descent` 最小化错分次数 $E(\boldsymbol{\theta})$（`0–1 loss`）？
> **考场满分英文（1 句）**：
> *"$E(\boldsymbol{\theta})$ is **piecewise constant** (its gradient is **zero almost everywhere**) and **discontinuous** at the decision boundary, so `gradient descent` provides no useful direction to update $\boldsymbol{\theta}$."*

### Q18(b) & Q22(c)｜错分上界 $E(\boldsymbol{\theta}) \le L_{\mathrm{log}}(\boldsymbol{\theta}) / \ln 2$ 怎么算？
- **只需 1 步按计算器**（$\ln 2 \approx 0.6931$）：
  - **Q18(b)**：$L_{\mathrm{log}} = 1.20 \implies E \le \dfrac{1.20}{\ln 2} \approx 1.731$。因为错分个数 $E$ 必须是**整数**，最大可能值 = **`1`**（向下取整！）。
  - **Q22(c)**：直接把 (b) 算的两个数代进去比大小：$E = 2$，右边 $= \dfrac{2.0794}{\ln 2} = 3.0$，显然 **$2 \le 3$**，成立！

---

## 2. $2\times 2$ 矩阵求逆（Q2 + Q21b，连错两道！）

$$\begin{pmatrix} a & b \\ c & d \end{pmatrix}^{-1} = \frac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$$

记住三句口诀，绝不再错：
1. **主对角（$a, d$）互换位置**；
2. **副对角（$b, c$）原地变负号，绝不互换位置！**（Q2 把 $b=2, c=1$ 错换了位置，正解是 $\frac{1}{6}\begin{pmatrix}2 & -2\\-1 & 4\end{pmatrix}$）；
3. **前面必须除以行列式 $ad - bc$！**（Q21b 忘了除以 `8`，把 `(5, 3)` 算成了 `(40, 24)`）。

---

## 3. 两个规则再钉死（Q22b 平局 + Q8a/Q9a/Q17a `3 s.f.`）

1. **二分类平局规则（Q22b 写反了！）**：
   - **$p > 0.5 \to \text{class } 1$**
   - **$p \le 0.5$（含 $p = 0.5$）$\to \text{class } 0$**（保守判 `0`，所以 Q22b 三点全判 `0`，跟真标签 `(0, 1, 1)` 对比错了 **`E = 2`** 个！）
2. **`3 significant figures (3 s.f.)`**：
   - Q8(a)：`1.386` 是 **4 位** $\to$ **`1.39`**
   - Q9(a)：`0.04201...` $\to$ 从 `4` 开始数 3 位 = **`0.0420`**（不能写 `0.042`！）
   - Q17(a)：`0.02429...` $\to$ 从 `2` 开始数 3 位 = **`0.0243`**（不能把第 3 位划掉！）
3. **英文答题规范**：
   - **Q5b / Q13**：绝不能写 *"`e^x` / `x^3` is linear regression in parameter"*！永远写：*"**The model is linear in the parameters** $(w_0, w_1, w_2)$; $e^x$ / $\cos(x)$ are **fixed features**."*（你 Q14b 就写得很好！）
   - **Q20a**：真考必须用英文写：*"Without a `nonlinear activation`, composing `affine` layers collapses into a single `affine` layer, so the network cannot learn nonlinear functions."*
   - **Q12 / Q17b**：写英文 **`median = 1`**、**`squared-error loss`**、**`predicted class = 1`**，别写中文。

---

## 4. 高信心 (`Confidence = 3`) 粗心警示清单（白丢 7 分！）
- **Q1(a)**：`(-1)(-4) + 3×0 = 4`，别把 `3×0` 算成 `3`！
- **Q3**：$(2w+5b-1)^2$ 求导后指数从 `2` 降成 **`1`**，别保留 `^2`！
- **Q4(a)**：`2+5+8+9+11 = 35`，`35/5 = 7`（多按一次计算器验加法）。
- **Q21(b)**：算完 $\boldsymbol{\theta}^*$ 用数据点肉眼验一下量级（$y$ 在 2–8 之间，$b^*=40$ 一眼不对）。
- **Q22(d)**：算完梯度 $\nabla L_{\mathrm{log}} = (-0.5, -1)^\top$ 别漏最后一步 $\boldsymbol{\theta}^{(1)} = \boldsymbol{\theta}^{(0)} - 0.5\nabla L = (0.25,\ 0.5)^\top$！
