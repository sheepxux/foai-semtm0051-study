# Error Bank — 2026-12-11 (Weeks 1–5 Capsule Exam, Cold Attempt Q1–Q11)

- **Attempted**: Q1–Q11 = **14.0 / 30 (47%)** *(taken 100% cold without reading the 4-page Review Pack first; Q12–Q13 not yet attempted)*
- **Confirmed Wins (Old Errors Eliminated!)**:
  - `Q8a`: **2×2 matrix inverse** (`1/4 [[2,-2],[-1,3]]`) — 100% fixed!
  - `Q8b`: **Chain rule exponent drop** (`10(5w-2b+3)`, `-4(5w-2b+3)`) — 100% fixed!
  - `Q1`: **Affine shapes (`12×5`, `1×5`), depth `L=3`, param count (`65`, `62`)** — 2/2 full marks!
  - `Q11a, b`: **2-layer NN forward pass + `∇_{W2} L = φ_1^T · δ_2`** — 5/5 full marks!
  - `Q5a`: **Underfitting vs overfitting loss curves** — 1/1 full marks!

---

## High-Priority Bugs Found Today

### 1. Backprop Bug #1: Used `φ_1 = (3, 0)` instead of `ReLU'(a_1) = (1, 0)` (`Q11c`, `c=2`)
- **What happened**: Computed `δ_1 = (12, -8) ⊙ (3, 0) = (36, 0)` instead of `(12, -8) ⊙ (1, 0) = (12, 0)`.
- **Fix**: `ReLU(3) = 3` (no prime = forward value), **`ReLU'(3) = 1`** (prime = **0/1 gate ONLY**!).

### 2. Backprop Bug #2: Treated outer product `x^T · δ_1` as a scalar dot product (`Q11c`, `c=2`)
- **What happened**: Computed `[[3],[1]] · (36, 0) = 108` (a single scalar!), which also hid the zero column needed for `Q11d`.
- **Fix**: Check dimensions! `x^T` is **`(2×1)`**, `δ_1` is **`(1×2)`** → `(2×1) × (1×2)` = **`(2×2)` matrix** (MUST match the shape of `W_1`!):
  $$\nabla_{\mathbf{W}_1} L = \begin{pmatrix} 3 \\ 1 \end{pmatrix}\begin{pmatrix} 12 & 0 \end{pmatrix} = \begin{pmatrix} 36 & 0 \\ 12 & 0 \end{pmatrix}$$
  Column 2 is `(0, 0)^T` → immediately unlocks `Q11d` ("Column 2 of `W_1` will not change because `a_{1,2} = -1 < 0` → `ReLU'(-1) = 0` → `δ_{1,2} = 0`").

### 3. Cold English Recall Gaps (`Q3`, `Q4a/b`, `Q5b`, `Q6`, `Q7`, `Q9b`, `Q10b`, `Q11d`, all `c=1`)
- **What happened**: Left blank or wrote partial/Chinese notes because the exam was taken cold before reviewing `SEMTM0051_Weeks1_5_Review_ErrorBank_Concepts.pdf`. Also skipped `Q7b` (Momentum/Adam calculation) even though formulas are printed on Page 6 Formula Sheet.
- **Fix**: Read Page 1–3 of [SEMTM0051_Weeks1_5_Review_ErrorBank_Concepts.pdf](SEMTM0051_Weeks1_5_Review_ErrorBank_Concepts.pdf) (15 min) + do 1 quick repair drill on `Q11c/d` & `Q7b`!

### 4. Repeat Old Traps (Occurred Because Tested Cold Before Reading Rule #3 & #6)
- **`Q9a` (`c=3`!)**: Wrote `"sin(x) and e^x are linear regression in parameter"` again!
  - **Fix**: Subject MUST be **"The model is linear in the parameters (`w_0, w_1, w_2`)"**; `sin(x)` and `e^x` are **fixed nonlinear features** in `Φ`.
- **`Q10a` (`c=1`)**: Rounded `0.02429` to `0.024` (2 s.f.!) to force `0.488 + 0.024 + 0.488 = 1`, and forgot `CE = -ln(0.02429) = 3.72`.
  - **Fix**: `0.02429 → 0.0243` (3 s.f.!), NEVER force rounded probabilities to sum to 1, and always check the second sub-question (`c = 2` CE).
- **Chinese characters on English exam** (`Q1`, `Q5b`): Never write Chinese words (`参数`, `因为`, `故`) on the actual exam paper!
