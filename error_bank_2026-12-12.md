# SEMTM0051 当日错题本 · 2026 年 12 月 12 日

整理与复测题编写　**ChatGPT（OpenAI Codex）** · 伦敦时间  
[原答与首答记录](SEMTM0051-handoff.md) · 今日更新至 Week 8 · 5.3。分数为自编练习评分，未报信心的地方留空。

## 先闭卷，再核对

下次复习从这里抽题，一次一题。交卷时写步骤和信心 1–3。先做最有把握却做错的题和留白题。以下为新编练习，未作答。

- [ ] **R1 · 设计矩阵**　For y = a/(1+x) + b + cx³ with x = 0, 1, 2, write X for θ = (a,b,c)ᵀ. Explain why linear regression applies.
- [ ] **R2 · 二分类**　A binary classifier outputs a logit of −0.6. The true label is 1. Calculate the probability of class 1 and the binary cross-entropy loss to three significant figures.
- [ ] **R3 · 多分类**　The logits for A, B and C are (2, −1, 0). The true class is B. Compute all three softmax probabilities and the cross-entropy loss to three significant figures.
- [ ] **R4 · 潜在空间**　An autoencoder reconstructs all training faces perfectly. A point halfway between two groups of training codes decodes to a distorted face. Explain in two sentences why both observations can be true.
- [ ] **R5 · 采样与重构**　A VAE samples z = 0.6 while reconstructing a training image. Later, the same decoder is given z = 0.6 without any reference image. Which case provides a target for reconstruction loss, and why?
- [ ] **R6 · 正态分布**　A Gaussian latent variable has mean −2 and variance 0.25. Find its standard deviation and the central interval containing approximately 68% of the probability. Give numerical endpoints.
- [ ] **R7 · 采样方向**　Given μ = −1.2, σ = 0.4 and ε = −1.5, predict whether z is above or below the mean. Calculate z and show your working.
- [ ] **R8 · 重参数化与链式法则**　Let z = μ + σε and suppose L_rec depends on μ and σ only through z. For ε = −0.4 and ∂L_rec/∂z = −5, find both ∂L_rec/∂μ and ∂L_rec/∂σ. Show the chain rule for each.
- [ ] **R9 · 两项损失**　A VAE uses a standard normal prior. For one image the encoder gives μ = 0 and σ = 1. The decoder yields a reconstruction with mean squared error 0.4. Find the KL term and total loss. Explain each value.
- [ ] **R10 · 一维 KL 手算**　A Gaussian encoder has mean −1 and standard deviation 0.6. Calculate its KL divergence to the standard normal prior. Show your working and give three significant figures.
- [ ] **R11 · 方差与总损失**　A VAE has a standard normal prior. The encoder outputs a Gaussian with mean 0.5 and variance 0.49. The reconstruction loss is 0.1. Show the KL substitution and report the total loss to three significant figures.
- [ ] **R12 · ELBO**　For the same input, model A has an ELBO of −1.2 and model B has an ELBO of −1.8. Which has the lower standard VAE loss? Give both losses and explain in one English sentence.
- [ ] **R13 · 下界与负数比较**　For a log evidence of −1.25, which of the following are possible ELBO values? −1.40, −1.25, −1.10. Justify your choices.
- [ ] **R14 · 两个 KL**　For a standard VAE, ELBO = −2.1, log evidence = −1.8 and reconstruction loss = 0.7. Compute the KL divergence from the approximate posterior to the prior and to the true posterior. Label each expression.
- [ ] **R15 · ELBO 符号**　A standard VAE has an expected log-likelihood of −1.25 and a KL divergence to the prior of 0.35. Calculate the ELBO and the total loss. Show both expressions.
- [ ] **R16 · VAE 生成与重构**　For a VAE with a standard normal prior, contrast how z is obtained when reconstructing a given digit and when generating a new digit. Which case requires the encoder?
- [ ] **R17 · TopK**　Apply TopK with k = 3 to [2, 0.1, 4, 0.7, 0.2, 3]. Write the full SAE activation vector.

复测时记录日期、题号、无提示首答、信心、是否重复同一错误。若已看过下面的解答，下次换数据或情境。

---

## 01　设计矩阵与参数线性 · kp04

**Q1 首答 1/2，信心 3/3。优先复测 R1。**

- **矩阵漏列**　原题 y = a + bx² + c/(1+x)。首答给了三行 [1,x]。按参数 a、b、c 的顺序，分别找每个参数乘的特征。正确的三行是 [1,0,1]、[1,1,1/2]、[1,4,1/3]。
- **理由多写了一句错误判断**　“linear in parameters” 正确。x² 和 1/(1+x) 对 x 都是非线性的。英文可写 “The model is linear in its parameters because the features are fixed functions of x.”
- **常数列位置**　变式 y = a√x + b + c(x−1)² 第一版仍写了 [1,x]。反馈前自行改为 [√x,1,(x−1)²]，最终 2/2，信心 3/3。常数列跟着 b 走。自检时把任意一行乘回参数列，看能否还原原式。

## 02　Sigmoid 与二元交叉熵 · kp06

**Q2 首答留白 0/2，Q2-Retry 首答 1/2。优先复测 R2。**

- **公式提取**　见到 logit 先求 p = 1/(1+exp(−z))。z 是原始分数，p 是类别 1 的概率。两侧满足 σ(−z) = 1−σ(z)，输入等量增加时，概率的增量通常不同。
- **符号与范围**　z = 1.2 时曾算出 1.43。正的 z 应给出 0.5 < p < 1。检查分母的加号和指数的负号，实际按键未知。引导后算对 p = 0.769，真实标签为 0 时 L = −ln(1−p) ≈ 1.46。
- **口误，已自行更正**　0.767 随即更正为 0.769。不重复扣分，也不当成新的计算错误。
- **选错真实类别概率**　z = −1.5、y = 1，p = 0.182 正确。写出的 Loss 0.201 对应 y = 0。此题应取 −ln(p) = 1.70。用未舍入的 p 算到最后。Loss 可以大于 1。
- **漏交最终数值与英文措辞**　写了 “because y=1, so the computing is -ln(0.85)” 后，经提醒补交 0.163，信心 3/3。完整写法为 “Since y = 1, the loss is −ln(0.85) ≈ 0.163.” 这次补答正确，仍保留原题留白和变式首答。

## 03　Softmax、有效数字与交叉熵 · kp07

**Q3 首答 0.5/2。R3 要看完整计算过程。**

- **公式书写**　“eai/Ej eaj” 的思路已给方法分。手写时明确写出求和号和指数，pᵢ = exp(aᵢ) / Σⱼ exp(aⱼ)。
- **数值与有效数字**　原题 logits 为 (1,2,−1)。首答 (0.259,0.704,0.035)，正确为 (0.259,0.705,0.0351)。0.035 只有两位有效数字。先保留精度，三个概率分别舍入。总和接近 1 只能粗查。
- **损失多算了两项**　真实类别为 C，原答将三个负对数相加，还用了 1−p_C。单标签任务取 L = −ln(p_C) ≈ 3.35。所有类别都参与 Softmax 分母，真实标签决定最终取哪个概率。
- **展开式漏符号**　变式中已选对 −ln(0.15)，但展开式漏了括号外的负号，C 项也漏了 ln。应写 L = −[0·ln(0.60) + 1·ln(0.15) + 0·ln(0.25)]。
- **小数与末尾的 0**　原答 1.9001。复算得 1.897119…，三位有效数字为 1.90。1.9 仅两位。具体按键未知。
- **预测类别与真实类别**　原话 “the class A and C is False” 没有分清预测和标签。可以写 “The model predicts A, but the true class is B.” 编码为 (0,1,0)。

## 04　普通 AE 的潜在空间空洞 · kp14

**W8-1.5-Q1 首答 1/2，信心未报。能解释手动解码没有原图，中文像素检查已答对，英文变式 Q2 得 2/2，隔天复测 R4。**

- **结论对，缺少原因**　已知道完美重构不保证生成质量。还要说清重构损失只在训练图编码得到的位置直接计算。训练点为 −2、+2 时，z = −0.5 处没有对应训练图直接约束输出。这一带可能解码失真，也可能恰好合理。
- **需要补讲的环节**　学生明确表示尚未理解为什么不扣分。每张训练原图既是输入又是重构目标。手动挑一个 z 只会得到输出，此时没有原图与它配对，训练损失中没有这一项。未计入与比较后误差为零是两种情况。此次提问不额外扣分。
- **概念追问，不另扣分**　“除了 1 和 7 就全是 loss 吗？” 普通 AE 按这次输入的原图计算像素差。即使输出是训练集里的 7，输入为 1 时仍会有误差。只给 z 单独生成一幅图时，没有对应训练原图。
- **固定输入和输出再作答**　训练图 7 → 输出 1，最初说不产生损失，解释时把输出换成了 7。先写明本次原图和输出图，再比较像素。示例中同一张输出 1，若原图是 7 则有 11 格不同，若原图是完全相同的 1 则为 0。只给 z 且没有目标图时无此项。能解释最后一种。
- **当场订正正确**　原图与输出均为数字 7，但有 3 个二值像素不同，学生选 C。按题设每格差异计 1、求和为 3。分类相同不保证逐像素相同。已通过当场英文变式，待隔日验证。
- **英文变式 Q2 · 2/2**　能独立写出两个解码器在训练图编码处必须一致，其他位置不受重构损失直接约束的原因。首次 Q1 分数保留，信心未报。
- **术语**　原答 “subspace” 和 “every subset” 容易误解。此题用 latent space 表示潜在空间，用 a latent vector 表示一个潜在向量，用 a gap 表示样本覆盖不足的区域。
- **回应问题**　题目问 “Does this contradict …?”，开头 “I think it's not true” 指代含糊。先写 “No.”，再给原因。用 “realistic images” 表达逼真的图像。英文措辞不重复扣分。

> No. The loss only measures reconstruction at the codes of training images. A random latent vector may fall in a gap where the decoder has little training data to guide its output.

## 05　VAE 采样与重构目标 · kp14

**2.1 直觉检查，坐标距离变式答对，隔日待复测 R5。信心未报。**

- “只要 Encoder 和 Decoder 阶段存在，就一定会存在 Reconstruction Loss。” 只跑一次模型可以只看输出。算重构误差时，需要拿输出和这次对应的目标原图比较。
- “原图上的坐标和当时那个随机坐标……有差距。” 潜在坐标决定解码器收到的输入。误差的大小取决于重构图与原图的差异。即使使用完全相同的 z，单独生成时也没有配对的目标图。
- **当场订正**　能判断在中心处把 7 画成 1 比在偏离中心处完美还原 7 的重构误差大。坐标可以通过解码结果间接影响误差。考试中把 “RL” 写成 reconstruction loss，以免误读为 reinforcement learning。
- 自检时先指明用于比较的两张图。无法配对和配对后误差为零是两种情况。

## 06　正态分布区间的书写 · kp14

**W8-2.2-Q1 首答 2/2，信心 3/3。仅作卷面提醒，隔日复测 R6。**

学生正确地将方差 0.36 转为标准差 0.6。中文检查和英文首答均写对两端的算式，连续两次停在算式。考试时补齐最后一步，把两个端点合写成区间，如 [−1 − 0.6, −1 + 0.6] = [−1.6, −0.4]。答完检查两端是否各距均值一个标准差。

## 07　重参数化采样中的口误 · kp14

**2.3 原题未计分，原题信心未报。当场变式答对，信心 3/3。隔日复测 R7。**

首行 −1 + 0.6 × (−0.5) = −1 − 0.3 = −1.3 正确，末句却写成 −0.7。学生最终确认 −1.3，说明 −0.7 为口误。仅作表达提醒，未计为计算错误。自检时先判方向，σ > 0 时，ε 为负就应有 z < μ。

当场变式 ε = −0.25，学生算得 z = −1.15，判断向左，两项均正确。

## 08　重参数化的偏导方向与链式法则 · kp14

**2.3 课堂检查，首答信心未报。隔日复测 R8。**

- (a) 原答写 du/dz。沿 μ → z → L_rec 求导时需要 ∂z/∂μ。∂L_rec/∂μ = (∂L_rec/∂z)(∂z/∂μ) = 4 × 1 = 4。结果正确，方向需改。
- (b) 原答 −0.25 是 ∂z/∂σ = ε。要得到损失的梯度还要乘上游梯度，∂L_rec/∂σ = 4 × (−0.25) = −1。
- 书写提醒。μ 读 mu，σ 读 sigma，表示标准差。sigmoid 是激活函数。ε 读 epsilon，表示本次噪声。重构损失写 L_rec。先写完整偏导再代数字。

### 08 补充　手写变式，首答信心 3/3，优先复测 R8

- 第一张照片把 −6 抄成 6，得到 3。经提示后第二张照片改为 −6 × 0.5 = −3，数值已订正。
- 两次末行都写了 (∂L_rec/∂μ)(∂μ/∂σ)。本题求 σ 的偏导，固定 μ 和 ε，所以 ∂μ/∂σ = 0。正确路径是 σ → z → L_rec，写 (∂L_rec/∂z)(∂z/∂σ)。
- 本题 ∂z/∂μ = 1 使 ∂L_rec/∂μ 与 ∂L_rec/∂z 数值相等。这不表示 μ 与 z 是同一个变量。自查时先画路径，再代数值。

## 09　采样分散程度、重构误差和 KL · kp14

**2.4 课堂检查，信心 2/3，隔日复测 R9。**

- 正确部分是 σ = 0.01 使 z 集中在 μ = 2 附近。区间 [1.99, 2.01] 的概率约为 68%，仍有约 32% 的样本落在外面。
- 原答认为重构误差一定很小。小 σ 不能保证解码准确。本题明确给定逐像素完全相同，故本次像素误差恰好为 0。
- 漏答总损失。编码分布与标准正态先验不同，KL > 0，所以总损失 = 0 + KL > 0。复习时逐项写明比较对象。
- **只换 Decoder 的变式**　信心未报。学生提到 A，又说“只有 KL 是发生变化的”。模型和选项重名，不据字母判断。固定同一输入的编码分布及先验，两次 KL 都大于 0 且相等。从逐像素重构 7 变成输出 1，像素重构损失从 0 变为正数。区分单次是否为零和两次是否相同。
- **固定完美重构、改变编码分布**　当场判断正确，两次重构误差均为 0，KL 从 0 增至 2。读表提醒，μ 从 0 变成 2，σ 始终为 1。比较 KL 时检查相对先验的偏离程度，参数改变不一定使 KL 数值改变。信心未报。

## 10　一维高斯 KL 手算 · kp14

**2.4 首答 −1.068，未报信心，未交步骤。隔日复测 R10。**

- μ = 0，σ = 0.5，方差为 0.25。ln(0.25) ≈ −1.386294，故 −ln(0.25) ≈ +1.386294。KL = (0.25 − 1 − ln(0.25))/2 ≈ 0.318（三位有效数字）。
- 若写成 +ln(0.25) 可复现 −1.068，未见原式，具体错因待确认。KL ≥ 0，出现负数先查符号与括号。保留中间精度，最后按三位有效数字作答。
- **当场变式，信心 3/3**　μ = 0、σ = 0.4，首答 0.495，未写步骤。若将 ln(0.16) 提前舍入为 −1.83 可复现此数。保留计算器精度，(0.16 − 1 − ln(0.16))/2 = 0.496290731874… ≈ 0.496。两者均为三位有效数字，末位数值不同。优先复测 R10。

## 11　方差重复平方与对数内的小数 · kp14

**2.4 综合题手写首答 0.466，信心未报。隔日复测 R11。**

- 公式和题目给定值均写对。variance 已是 σ²，先令 v = σ²，KL = (μ² + v − 1 − ln v)/2。给的是标准差时才先平方。本题 v = 0.25，两处都填 0.25。
- 原答重复平方后写出 0.0625，对数内又改为 0.625。−ln(0.625) ≈ 0.4700，可复现手写数值。两处 v 要一致。
- 总损失相加思路正确。中途把对数项取成 0.47，KL 又先取到 0.266。以后最后一步再舍入。正确 KL = (1 + 0.25 − 1 − ln(0.25))/2 ≈ 0.81814718，总损失 = 0.2 + KL ≈ 1.02（三位有效数字）。
- **当场变式通过，信心未报**　方差 0.36，学生划掉 0.1296，改用两处 0.36。−ln(0.36) ≈ 1.021651…，手写近似为 1.022。本次 KL ≈ 0.691、总损失 ≈ 0.891 均正确。中途保留计算器精度，近似值用 ≈。隔日仍测 R11。

## 12　ELBO 与损失的英文表述 · kp14

**3.1 方向和理由均正确，信心未报。仅作表达提醒，隔日复测 R12。**

原答 “The Model B has lower” 省略了比较对象。建议写 “Model B has the lower VAE loss because its ELBO is higher (−0.750 > −0.891).” 两个损失分别为 0.891 和 0.750。

## 13　下界与负数比较 · kp14

**3.1 课堂检查，信心未报。隔日复测 R13。**

能说出 ln p(x) ≥ ELBO，但首答认为 −0.900 可以满足下界 −0.750。数轴上 −0.900 在 −0.750 左边，故更小。用 ln p(x) − ELBO 自检，本题为 −0.150，而 KL(q(z|x) ‖ p(z|x)) 必须非负。

**当场变式正确，信心 3/3。** 改用 ln p(x) = −0.600 后，能判断该值高于下界 −0.750，并正确算出后验 KL = −0.600 − (−0.750) = 0.15。隔日复测 R13。

## 14　辨认 KL 的比较对象 · kp14

**3.1 首答 0.15，信心未报。隔日复测 R14。**

- 题目给的是 prior，即 p(z)。标准 VAE 的总损失为 −ELBO = 0.750，扣除重构损失 0.200，得到 KL(q(z|x) ‖ p(z)) = 0.550。
- 原答 ln p(x) − ELBO = 0.150 算术正确，对应 true posterior，即 p(z|x)。选公式前看清第二个分布是否带有条件 x。
- **当场变式正确，信心未报。** 根据 prior 选对公式，1.20 − 0.50 = 0.70。英文可将 “the question has the prior” 改为 “the question asks for the KL divergence to the prior”。保留 R14 隔日复测。

## 15　期望对数似然与重构损失的符号 · kp14

**3.1 首答 0.1，信心未报。隔日复测 R15。**

正确将期望对数似然 −0.4 转为重构损失 0.4，但代回 ELBO 时写成 0.4 − 0.3。直接用期望对数似然，ELBO = −0.4 − 0.3 = −0.7。若使用重构损失，先求总损失，再整体取负，ELBO = −(0.4 + 0.3)。自检时注意 KL 非负，减去它后不能超过原来的期望对数似然。

**当场变式，信心未报。** 公式已改对，原答 ELBO = −0.6 − 0.2 = 0.8，最后一步漏负号。用括号写成 −(0.6 + 0.2) = −0.8。0.8 是本题总损失。隔日复测 R15 时检查两者相加是否为 0。

**当场配对题通过，信心未报。** 学生写出总损失 0.35 + 0.15 = 0.50，再取负得到 ELBO = −0.50。两步均正确，隔日换题复测 R15。

## 16　无条件生成时的分布名称 · kp14

**3.2 中文流程正确，信心未报。术语提醒，隔日复测 R16。**

原答说从正态分布抽样，再交给 Decoder。补充说明应按训练时指定的先验 p(z) 采样。本课一维例子为标准正态 N(0, 1)，均值 0、方差 1。任意正态分布都能给 Decoder 提供数值，但未必符合所设先验。

**英文变式首答 Yes，信心未报。** 送入 Decoder 这步正确。题目问抽样分布是否符合先验，须比较分布参数。N(5,1) 和 N(0,1) 的均值不同，所以答 No。英文可用 “The student passes z through the decoder.” 或 “The decoder can still process z.” 注意 through 的拼写，主动语态用 passes。复测 R16 时追问先验的均值和方差。

**方差变式，信心未报。** 判断不匹配正确，理由未点明参数。N(0,4) 和 N(0,1) 的均值均为 0，采样分布方差为 4，先验方差为 1。问题以 Does 开头，直接用 No 回答。可用 “does not match the prior” 表达不匹配，再给出具体原因。原答 “much” 的意图未确认。

**补句后概念正确，信心未报。** 原答 “variance is not same，is 4 instead of 1.” 已点明方差不同。接在 because 后直接写 “its variance is 4 instead of 1.” 若保留 same，写 “the same”。隔日复测 R16。

## 17　过完备与稀疏性 · kp15

**4.2 两问判断和理由均正确，信心未报。仅作英文表达提醒。**

“has an activation vector” 不能说明向量是否稀疏。原答已给出 8 个单元全部激活这一关键依据。可省去重复语和 “even I think”，直接写 “The hidden layer is overcomplete because it has 8 units for 2 input dimensions. The activation vector is dense because all 8 units are active.”

## 18　比较两个表示的稀疏程度 · kp15

**4.3 选择正确，信心未报。表达与判断标准提醒。**

学生准确指出 B 只有第 3 个特征激活。同维比较时直接数非零项，零值超过一半并非必要条件。可将 “adapted to be sparse” 换成 “B is sparser than A because it has only one active feature, while A has two.”

## 19　L0 与 L1 的比较 · kp15

**5.1 手写三问全对，信心未报。仅作英文表达提醒。**

C 的非零项更少，D 的绝对值之和更小。用 “C is sparser than D” 回答比较题。把 “more non activation” 和 “two activation” 写成 “C has one active feature, while D has two.” L0 可写 “the number of non-zero entries”。不计为概念错误。

## 20　λ 与 SAE 总损失 · kp15

**5.1 手算及选择均正确，信心未报。仅作书写提醒。**

λ = 0.20 时，C 的总损失 1.1，D 的总损失 0.8。手写范数时标明下标 1，写作 λ‖f‖₁。可用 “D has the lower total SAE loss because its smaller L1 penalty outweighs its higher reconstruction error.” 补全解释。D 的非零项更多，激活值绝对值之和更小。

## 21　TopK 的输出位置 · kp15

**5.2 选值正确，向量未写完整，信心未报。隔日复测 R17。**

学生选出 3、1.5。SAE 的每个位置对应一个特征，原向量 [0.4,3,0.2,1.5,0.7] 经 TopK 后为 [0,3,0,1.5,0]。维度不变，未选中的位置填 0，保留的数值按原位置写。

**当场变式正确，信心未报。** 输入 [0.6,1.2,0.1,0.8,4]，学生答 [0,1.2,0,0,4]。保留原来的第 2、5 个位置且零值完整。隔日复测 R17。

## 22　Dead Feature 的英文表达 · kp15

**5.3 判断和理由均正确，信心未报。仅作表达提醒。**

F3 在 A、B、C 上均为 0。用 “F3 is a dead feature because it never activates on any input in the evaluation set.” 明确覆盖整个评估集。表中 A、B、C 是输入样本，可称为 inputs。

---

<details>
<summary>R1–R17 参考答案 · 作答后再展开</summary>

- **R1**　[1,1,0]、[1/2,1,1]、[1/3,1,8]。The features are fixed, and the coefficients enter linearly.
- **R2**　p = 1/(1+exp(0.6)) ≈ 0.354。L = −ln(p) ≈ 1.04。
- **R3**　分母 exp(2)+exp(−1)+1。概率为 (0.844,0.0420,0.114)。末尾 0 有效。L = −ln(p_B) ≈ 3.17。
- **R4**　The training loss is evaluated at the encoded training examples. The midpoint may lie in a region with few or no training codes, so a realistic output there is not guaranteed.
- **R5**　The training image is the reconstruction target in the first case. The second case has no paired target, even though the latent coordinate is identical.
- **R6**　σ = √0.25 = 0.5。约 68% 的中心区间为 [−2 − 0.5, −2 + 0.5] = [−2.5, −1.5]。
- **R7**　Below the mean. z = −1.2 + 0.4 × (−1.5) = −1.8。
- **R8**　∂L_rec/∂μ = (∂L_rec/∂z)(∂z/∂μ) = −5 × 1 = −5。∂L_rec/∂σ = (∂L_rec/∂z)(∂z/∂σ) = (−5) × (−0.4) = 2。
- **R9**　The encoder distribution matches the prior, so KL = 0. The total loss is 0.4 + 0 = 0.4.
- **R10**　KL = (1 + 0.36 − 1 − ln(0.36))/2 ≈ 0.691。
- **R11**　KL = (0.5² + 0.49 − 1 − ln(0.49))/2 ≈ 0.2266749。总损失 = 0.1 + KL ≈ 0.327。
- **R12**　Model A has the lower loss (1.2 versus 1.8) because the standard VAE loss is the negative ELBO.
- **R13**　−1.40 and −1.25 are possible. The gaps are 0.15 and 0. The value −1.10 would give a negative gap of −0.15.
- **R14**　KL(q(z|x) ‖ p(z)) = 2.1 − 0.7 = 1.4。KL(q(z|x) ‖ p(z|x)) = −1.8 − (−2.1) = 0.3。
- **R15**　ELBO = −1.25 − 0.35 = −1.60。Total loss = 1.25 + 0.35 = 1.60。
- **R16**　For reconstruction, the encoder provides q(z|x), from which we sample z. For generation, we sample z directly from the standard normal prior and pass it to the decoder. Only reconstruction requires the encoder.
- **R17**　[2, 0, 4, 0, 0, 3]。保留第 1、3、6 项。

</details>

## 复测记录

12 月 13 日 Week 8 专项中进行了同考点换题，未勾选未做的原题。详见[当日讲评](error_bank_2026-12-13.md)。

- R4 对应 Q1。首答 Yes，自行改为 No，仍缺训练目标解释，待复测 D1。
- R7、R8、R16、R17 对应 Q2、Q3(b)、Q5(c)。采样、两条梯度、从先验生成和保留 TopK 位置均正确。重参数化原理另需 D2。
- R10、R11 的 KL 计算在 Q4(a) 正确代入方差、处理 ln 并给出三位有效数字。R15 符号问题在 Q4(b) 复发，列式正确但末行误算，待复测 D3。
- 其余考点未据此认定稳固。
