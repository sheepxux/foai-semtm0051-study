# SEMTM0051 当日错题本 · 2026 年 12 月 13 日

**ChatGPT（OpenAI Codex）** · 伦敦时间 · [原答与进度](SEMTM0051-handoff.md)

## Week 8 专项 · 6 题共 20 分

自编训练题，按过程和结果分开给分。以下半分为训练判断，正式卷以学校评分为准。未收到完整信心等级或净用时。Q1 圈 2 用意待确认。Q1 两个版本分别汇总，每列只计一次。

| 题目 | 最早首答 | 手写卷 | 得分依据 |
|---|---:|---:|---|
| Q1 AE | 0/2 | 1/2 | 原答 Yes，无训练目标依据。无反馈自行重写，判断及空洞得 1 分，训练目标解释未得分。 |
| Q2 VAE | 3/3 | 3/3 | 采样 1，标准正态先验 1，送进训练好的 Decoder 1。 |
| Q3 重参数化 | 3/4 | 3/4 | 公式与分布 1，原因 0，两条梯度各 1。 |
| Q4 KL、ELBO | 2.5/4 | 2.5/4 | KL 代入及数值各 1，ELBO 列式 0.5、结果 0，去掉 KL 的后果 0。 |
| Q5 SAE | 3.5/4 | 3.5/4 | 前三问各 1。注意到求和与筛选的区别 0.5，未说清控制机制。 |
| Q6 特征 | 1.5/3 | 1.5/3 | F2 及理由 1，指出无用 0.5，未解释容量代价，验证方法 0。 |
| 合计 | **13.5/20** | **14.5/20** | 67.5% 与 72.5%。 |

手写卷失分 5.5 分。除 ELBO 最后一步 0.5 分，另 5 分来自概念解释及未答。Q4 已给 KL 公式，Q5(b) 补发公式。未把答案写成更流畅英文的地方仅提醒，不重复扣分。

## 待复测 · 每次一题，交英文首答与信心 1–3

- [ ] D1 · Two ordinary autoencoders with the same encoder reconstruct every training input perfectly. Can they give different outputs for the same unseen latent code? Explain using the objective.
- [ ] D2 · Why can a gradient reach the encoder through z = μ + σε even though ε is random?
- [ ] D3 · A VAE has a reconstruction loss of 0.46 and a KL penalty of 0.19. Find its ELBO. Explain one risk of dropping the KL penalty for generation.
- [ ] D4 · A researcher wants at most three active features per input. Which method gives direct control, L1 or TopK? Explain.
- [ ] D5 · A 64-feature SAE has 20 features that never fire on the evaluation set. What is the cost? How would you test whether one of the other features responds to curved strokes?

## 逐项讲评

### Q1 · 同一潜在空间内的空洞

文字首答 “Yes, I think it must.” 手写自纠 “Not ... gap ... maybe is empty”。同一个 latent space 中的两个点之间可能缺少训练编码。必须明确训练目标只在训练样本的编码处计算重构误差。中点不保证真实，也不保证失真。用 No 回答一般疑问句。

**英文参考答案**

> No. The training loss compares each training image with its reconstruction. If no training image is encoded at the midpoint, the loss does not directly constrain what the decoder produces there.

**中文对照**　不能保证。训练时，每张训练图都和它自己的重构图比较。如果没有任何训练图被编码到中点，损失函数就没有一项直接约束解码器在中点的输出。

**补讲**　普通 AE 只用重构误差训练。假设训练集仅含两张图，编码分别为 −2 和 +2。训练损失只含两次比较，分别是原图 1 与 D(−2)、原图 7 与 D(+2)。在这个例子里，手动让解码器计算 D(0) 没有配对原图。训练损失里没有这一项，不能把它记作一项零误差。共享参数仍会间接影响中点的输出。

### Q2 · 正确，英文精简

z = −2 + 0.5 × 1.2 = −1.4。“get a point” 可换为 “sample”，生成图片用 image。按一维标量写乘法即可。

**英文参考答案**

> Sample z from the standard normal prior and pass it through the trained decoder to generate a new digit.

**中文对照**　从标准正态先验分布中抽取 z，再将它输入训练好的解码器，生成一张新的手写数字图像。

### Q3 · 漏写为什么需要重参数化

只给出公式也要补一句说明。抽样写 ε ∼ N(0,1)，手写符号看似 ∈，分布含义明确，不扣第二次分。对 μ 的步骤可写全 (∂L_rec/∂z)(∂z/∂μ) = (−8)(1) = −8；对 σ 的梯度为 (−8)(−0.25) = 2。

**英文参考答案**

> A direct random draw can block backpropagation. Sampling independent noise ε and writing z = μ + σε makes z differentiable in μ and σ for a fixed ε, allowing reconstruction gradients to reach the encoder.

**中文对照**　直接随机采样可能阻断反向传播。先采样独立噪声 ε，再写成 z = μ + σε。对于这次固定的 ε，z 对 μ 和 σ 都可求导，重构损失的梯度就能传回编码器。

### Q4 · ELBO 负号复发及漏答

(a) KL = (0.25 + 0.64 − 1 − ln 0.64)/2 = 0.16814355…，三位有效数字为 0.168。手写 0.446 是中间近似，最终值正确。建议最后再舍入。
(b) 写出 −0.30 − 0.168 后误算为 +0.132。先加两项再取负，ELBO = −(0.30 + 0.16814355…) ≈ −0.468。减去非负 KL 不可能让结果高于 −0.30。
(c) “I can't.” 缺少原因和影响。KL 约束编码分布接近先验。去掉它可能使编码分布分离或过窄，先验采样时容易落入训练覆盖不足处。

**英文参考答案**

> Without the KL penalty, the encoded distributions may drift away from the prior. Samples from the prior may then fall in poorly trained regions and decode to unrealistic images.

**中文对照**　去掉 KL 惩罚后，编码器输出的分布可能偏离先验分布。从先验抽取的样本就可能落在训练不足的区域，解码后生成的图像可能不够逼真。

### Q5 · L1 与 TopK

L0 为非零项数 4，L1 为绝对值之和 3，本题各项非负。L_SAE = 0.30 + 0.2 × 3 = 0.90，TopK 为 [0, 1.5, 0, 0.8, 0]。原答 “add together” 和 “choose some number” 未说明选择最大 K 个以及 L1 不直接规定数量。英文用 “the two largest activations”。

**英文参考答案**

> L1 penalises the sum of absolute activations without fixing their number. TopK keeps only the k largest activations and sets the rest to zero.

**中文对照**　L1 惩罚激活值的绝对值之和，不固定激活的特征数量。TopK 只保留最大的 k 个激活值，其余位置全部置零。

### Q6 · 死特征、容量和解释性

(a) 判断正确。

**英文参考答案**

> Feature 2 is dead because it never activates on the evaluation set.

**中文对照**　特征 2 是死特征，因为它在整个评估集上从未激活。

(b) “unuseful” 说明意识到无贡献，但 “L1 is too heavy” 不能从表格推出。TopK 中同样可能出现死特征。需说明后果。

**英文参考答案**

> Dead features contribute nothing to reconstruction on these inputs, wasting capacity that could represent useful patterns.

**中文对照**　死特征对这些输入的重构没有任何贡献，浪费了本可用于表示有用模式的模型容量。

(c) “I cant.” 仅看到 F1 在 A 最强，不能由这五行数值推断具体含义。应回看输入并做对照。

**英文参考答案**

> Inspect the inputs that activate Feature 1 most strongly. Check whether they share a pattern that is less common in weakly activating inputs.

**中文对照**　查看最能激活特征 1 的输入，检查它们是否有某个共同的模式，并且该模式在特征 1 激活较弱的输入中较少出现。

## 07 · Week 9 Attention · 权重和输出

**课堂首答，信心未报。** “query, key and value, all of this is the attention weight”。正确指出 V 变化影响提供的信息。误以为 V 参与计算同一层的注意力权重。先用 Q 与 K 计算匹配分数，经过 Softmax 得到权重，再对 V 加权求和。

**英文参考答案**

> No. With the queries, keys and mask fixed, changing only the values leaves the attention weights unchanged. The weighted sum of the values can change.

**中文对照**　不会。查询、键和掩码固定时，只改变值向量，注意力权重保持不变。值向量的加权和可能改变。

**当场变式正确。** 两个 Value 均为 8，权重仍为 75% 和 25%。学生列式正确，未写最终数值，信心未报。卷面将加权和写完，8 × 0.75 + 8 × 0.25 = 8。英文用 “the attention output”。

- [ ] D6 · A single query attends to two tokens with weights 0.6 and 0.4. Only the second value changes, from 3 to 8. What happens to the weights and by how much does the scalar output change?

## 08 · Week 9 Scaling · Key 数量与维度

**首答 d_k = 3，信心未报。** 用对了除以 √d_k 的方法。题中 three keys 决定一个 Query 有三个分数，each key has four components 决定每次点积要加四项。按每行一个 Key，K 的形状为 3 × 4。缩放分母是 √4 = 2。先前两把 Key 恰好都是二维，两种数量相同，不能据此推断维度。手算根号保留精度到最后，英文小数写小数点。

**英文参考答案**

> Each key has four components, so d_k = 4. Dividing each raw score by √4 gives [1, 2, 3].

**中文对照**　每个 Key 都有四个分量，因此 d_k = 4。每个原始分数除以 √4，得到 [1, 2, 3]。

**追问，不另扣分。** 截图 [2,4,6] 是点积后的三个原始分数。仅凭分数列表的长度不能确定 d_k。如果题目把 [2,4,6] 定义为单个 Key，才可由它读出 d_k = 3。用 q = [1,1,1,1] 和三个四维 Key 演示每次点积只输出一个数。

**课堂变式追问**　“两把 Key，每个九维”时学生询问是否为 2。看单个 Key 的长度。2 是 Key 数量，9 是 d_k，3 是 √d_k。缩放结果由老师示范，待独立核验。

**独立变式通过，2/2，信心未报。** 四个 Key 各 16 维，学生正确答出 d_k = 16 和 [2, 3, 1, 4]。术语提醒，4 行 16 列描述的是 K，一个 Query 与四个 Key 的点积组成一行四个原始分数。建议卷面写出 √16 = 4。

- [ ] D7 · The five rows of K are key vectors, each of length 16. The raw scores for one query are [8, 4, 0, −4, 12]. Find the scaling divisor and the scaled scores.

## 09 · Week 9 Attention · 加权后按列求和

**课堂检查，信心未报。** 所问第二列四项 0、0.237、0.0321、1.288 全部正确，缺少最终加法。第一列只作参考时可保留原数。若写完整加权过程，每行的权重要乘该行所有分量，再按列相加。一个 Query 配四个二维 Value，输出仍是一个二维向量。

**英文参考答案**

> The second component is 0 + 0.237 + 0.0321 + 1.288 = 1.5571 using the given rounded weights.

**中文对照**　用题中给出的近似权重，将第二列的四个乘积相加，得到第二个分量 1.5571。

**变式首答，信心未报。** 写出加权两行 [1, 0.5] 和 [1.5, 1.5]，输出 [2.5, 2]。已自行按列相加，右下角乘积应为 0.75 × 6 = 4.5。第二分量随之算错，未重复计错。两行是中间过程，矩阵积 WV 只写一行。自检时看第二分量应更靠近权重较大的 6。待独立复测。

**英文参考答案**

> The attention output is WV = 0.25[4, 2] + 0.75[2, 6] = [1, 0.5] + [1.5, 4.5] = [2.5, 5].

**中文对照**　将两个 Value 向量分别乘以各自的权重，再把对应分量相加，得到注意力输出 [2.5, 5]。

评阅人 ChatGPT（OpenAI Codex）

**即时变式已答对（ChatGPT（OpenAI Codex）评阅）**　W = [0.4, 0.6]，V 的两行为 [5, 2]、[1, 4]。学生独立写出加权行 [2, 0.8]、[0.6, 2.4] 和最终输出 [2.6, 3.2]。信心未报。D8 仍待延迟复测。

- [ ] D8 · The weights are [0.2, 0.3, 0.5]. The value vectors are [1, 2], [3, 0] and [0, 4]. Find the full output vector.

## 10 · Week 9 Attention · 最终精度与英文表达

ChatGPT（OpenAI Codex）评阅。自拟完整计算首答 9.5/10，信心未报。两列已写对 1.515、2.421，末行又写 [1.52, 2.42]，精度扣 0.5。权重写成 [0.245, 0.665, 0.090]。保留计算器内部精度，最后按要求一次舍入。第一分量 1.514820… 直接取两位为 1.51，经 1.515 再取两位会变成 1.52。近似值用 ≈。英文措辞不另扣分。

> Each key vector has four components, so d_k = 4.

中文对照　每个键向量有四个分量，所以 d_k = 4。

- [ ] D9 · Round 2.36481 directly to three decimal places and independently to two decimal places. Explain why rounding twice may change the result.

## 11 · Week 9 Attention · Self 与 Cross 的判断依据

ChatGPT（OpenAI Codex）评阅。自拟题首答 1/2，信心未报。选对 Cross-Attention，理由写了两种语言和 “the key and the value need cross-attention”。要说明 Q 与 K、V 的来源。即使原文和摘要都是英文，生成摘要的 Decoder 也可以对原文的 Encoder 输出做交叉注意力。

> This is cross-attention because the queries come from the English decoder, while the keys and values come from the Chinese encoder’s output.

中文对照　这是交叉注意力，因为查询向量来自英文解码器，键和值向量来自中文编码器的输出。

- D10（已答，未通过）· A model processes one sequence containing both English and Chinese words. Q, K and V are all computed from that same sequence. Which type of attention is this, and why?

## 复测记录

D1–D9 待答。D10 重讲后当场变式 0/2，信心未报，原题 1/2 独立保留。

> I think this is a cross-attention because the query is from the one language, and the key and the value are from the other language.

ChatGPT（OpenAI Codex）评阅。学生尝试追溯来源，但按语言拆分了题中明确的同一序列。判断与理由均错。先标明每个投影矩阵左边的输入。英文可直接说 “the queries come from …”。

> This is self-attention because the queries, keys and values all come from the same input sequence.

中文对照　这是自注意力，因为查询、键和值都来自同一个输入序列。

- [x] D10b · A model encodes an English headline as X and an English article as Y. Q = XW_Q, K = YW_K, V = YW_V. Which type of attention is this, and why?

> 首先 Q 是来自 X，然后 K 和 V 是来自 Y，so this is Cross-Attention, not self-attention, because it has X and Y (this is a different area).

ChatGPT（OpenAI Codex）评阅。D10b 重讲后即时变式 2/2，信心未报。判断与来源各 1 分。中文已明确 Q 来自 X，K、V 来自 Y。英文 “different area” 不准确，改用 “different input sequences”。保留 D10 的 0/2，待隔日无提示复测。

> This is cross-attention because the queries come from the headline (X), while the keys and values come from the article (Y).

中文对照　这是交叉注意力，因为查询来自标题 X，键和值来自正文 Y。

- [ ] D10c · 隔日换情境无提示复测，要求用一句英文说明 Q 和 K、V 的来源。

原题首答和无反馈重答均保留。

## 12 · Week 9 Causal Masking · 漏写解释

> If for the query at position 2 we need to apply causal masking, so the 1 2 4 3 will be 1 2 负无穷 负无穷

ChatGPT（OpenAI Codex）评阅。3.2 首答 [1, 2, −∞, −∞] 正确，保留当前位置，未说明 3、4 属于未来位置以及遮挡目的。按漏写解释记录，信心未报。

> The masked scores are [1, 2, −∞, −∞]. Positions 3 and 4 are masked because the query at position 2 must not attend to future tokens.

中文对照　遮罩后分数为 [1, 2, −∞, −∞]。第 2 个位置的查询不能关注未来的词元，因此遮住第 3、4 个位置。

- [ ] D11 · For a query at position 3 in a five-token sequence, the scaled scores are [0, 1, −2, 6, 4]. Apply a causal mask and explain your choice in English.

## 13 · Week 9 逐行 Softmax · 第二行沿用了遮罩前的分数

> (a)
> 0 - -
> 2 0 -
> 0 1 0
> (b)
> 1 0 0
> 0.117 0.016 0.867
> 0.212 0.576 0.212

ChatGPT（OpenAI Codex）评阅。3.3 自拟题首答 3/4，信心未报。按短横线表示 −∞ 计 (a) 1/1，考试需写全。(b) 2/3，第一、三行正确，第二行恰好是未遮罩 [2,0,4] 的 Softmax。

第二行应为 [2,0,−∞]。分母 e² + 1 + 0 ≈ 8.389，得到 [0.881,0.119,0]。自检两条：每行之和约为 1，主对角线上方的权重全部为 0。仅检查行和会漏掉本题的错误。

**即时变式 · 将第 2 行的第 3 项由 4 改为 100**

> 这里先不管该是多少，它最后都是一个 2、0、负无穷。所以到时候算的时候，依旧是 e 的二次方加上 e 的零次方，加上 e 的负无穷次方

ChatGPT（OpenAI Codex）评阅。讲解后即时变式原理正确，能指出遮罩后整行和 Softmax 分母不变。英文答卷开头可直接写 No。信心未报，保留原题 3/4，D12 待独立复测。

- [ ] D12 · For the query at position 2, the scaled scores are [0, −1, 3, 5]. Apply a causal mask and compute all four weights. Show the denominator.

## 14 · Week 9 多行 AV · Show your working 漏写过程

> 1.762  0.238
> 0.636 1.364

ChatGPT（OpenAI Codex）评阅。示范第一行后，学生独立给出第二、三行，按题中已舍入权重，四项结果全部正确。未展示题目要求的步骤，信心未报。

考场可每行写一个向量等式。O₂ = 0.881[2,0] + 0.119[0,2] + 0[1,1] = [1.762,0.238]。O₃ = 0.212[2,0] + 0.576[0,2] + 0.212[1,1] = [0.636,1.364]。下次矩阵题复查过程是否齐全。

## 15 · Week 9 Multi-Head Attention · 单个 token 与完整矩阵的形状

> concat = [1.762 0.238 0.4 1.6]
> 就是一行的这样的matrix
> 信心2

ChatGPT（OpenAI Codex）评阅。3.4 自拟题首答 1/2，信心 2/3。(a) 第二个 token 的拼接向量正确，1/1。(b) 未给出完整矩阵形状，0/1。“一行”可以准确描述 (a)，不推断学生明确把整张矩阵判为一行。

> The full concatenated matrix has shape 3 × 4. Each of the three tokens keeps its own row, and the two heads contribute two columns each.

中文对照　完整拼接矩阵为 3 × 4。三个词元各占一行，两个头各贡献两列。题目中的 full 表示要计入所有词元。这里只讨论输出投影前的形状。

**即时变式 · 三个头各输出 5 × 2**

> 30
> 5*6

ChatGPT（OpenAI Codex）评阅。3.4 即时变式 1/2，信心未报。按答题顺序，(a) 30 是整张矩阵的元素总数，单个 token 的行形状应为 1 × 6。三个头各提供两个分量。(b) 完整矩阵 5 × 6 正确。

**3.4 再测 · 4 个头各输出 8 × 3，求单个 token 的形状、完整矩阵形状和元素总数。**

> (a) 12
> (b) 8*12
> (c) 96

ChatGPT（OpenAI Codex）评阅。按单个向量维度计，课堂概念 3/3，信心未报。12 表示 12 维，答矩阵行形状建议明确写 1 × 12。完整形状和元素数均正确。保留之前两次 1/2 和 D13 隔日复测。

- [ ] D13 · Four heads each output a 7 × 3 matrix. State the shape of the concatenated matrix before output projection and explain what its rows represent.
