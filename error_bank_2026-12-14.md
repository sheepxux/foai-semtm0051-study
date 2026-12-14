# SEMTM0051 当日错题本 · 2026 年 12 月 14 日

**ChatGPT（OpenAI Codex）** · 伦敦时间 · [原答与进度](SEMTM0051-handoff.md)

## 01 · Week 9 · 3.4 Output Projection · 输入笔误（已澄清）

给定 8 个 Token，拼接后各有 12 个特征，目标为每个 Token 输出 6 个特征。(a) 提示后答对 Wᴼ 为 12 × 6。

> 8*16对吗

> 不是，就是8*6，我输错了

ChatGPT（OpenAI Codex）记录。学生在讲评后澄清原意为 8 × 6，原消息 8 × 16 归为输入笔误，不计为概念错误。保留原文与澄清顺序。未报信心。每个 Token 对应一行，每列权重生成一个特征，故 (8 × 12)(12 × 6) = 8 × 6。此项不作为独立复测证据。

- [ ] 延迟复测 · A sequence has 7 tokens. Each token has 16 features after concatenation. The projection produces 5 features per token. Give the shapes of the projection matrix and the output.

## 02 · Week 9 · 3.5 Positional Encoding · 结论正确，理由误用题设

The cat chased the mouse / The mouse chased the cat。题干明确没有位置编码，也没有遮罩。

> 它不会不同，因为它是中间的这个词，它的位置加的这个权重是一样的，也就是加的 positional encoding 是一样的。
>
> The big question: why is positional encoding necessary?
>
> 因为句子通过不同的顺序能表达不同的意思，包括主语、谓语、宾语这些，顺序不同表达的意思也不同。而把 positional encoding 的权重加进来，就可以确定这个单词的位置

ChatGPT（OpenAI Codex）评阅。自拟概念练习 1.5/2，信心未报。(a) 结论正确，所给理由与无位置编码的条件冲突，0.5/1。(b) 说明词序改变语义、编码提供位置信息，1/1。加法式位置编码用 position vector，注意区分 attention weight。

> The output for “chased” stays the same. Its query is unchanged, and reordering the key–value pairs leaves the weighted sum unchanged.

中文对照　“chased” 对应的输出相同。它的查询向量不变，键和值成对换序，加权和不变。若它移动，输出也会跟着它换行。

> Positional encoding gives the model information about word order, which can change who did what to whom.

中文对照　位置编码提供词序信息，而词序可以改变谁对谁做了什么。

- [ ] 隔日复测 · Without positional information or a mask, a token moves to another row when the input is reordered. What happens to its output vector and the row in which it appears?

## 03 · Week 9 · 3.5 同一个 Query 的输出是否固定

> 一定相同，因为chased 这个位置的positional encoding的权重是一样的

ChatGPT（OpenAI Codex）记录。即时变式判断错误，信心未报。已注意到 chased 的位置向量相同，但把第一层 Query 相同推成输出必然相同。加入位置编码后，换位的词与不同位置配对，K、V 可能改变，注意力输出可能不同。前一题 1.5/2 独立保留。

> No. The query for “chased” is unchanged in the first layer, but swapping “cat” and “mouse” changes their positions and can change their keys and values. The weighted sum may therefore change.

中文对照　不能保证。第一层中 chased 的查询向量相同，但 cat 和 mouse 对调后位置变了，键和值可能随之变化，因此加权和也可能改变。

反例：某个头按位置给第 2、5 位分配 0.6、0.2，其余位置贡献为零。若 cat 的值为 10，mouse 的值为 2，交换后输出从 6.4 变成 3.2。位置向量和注意力权重须区分。

- [ ] 复测 · Is an unchanged query sufficient to guarantee an unchanged attention output? Explain using keys and values.

## 04 · Week 9 · 3.6.1 FFN · 表述提醒，不扣分

> 并不是哦，FFN是让同一层共享同一个FFN的权重参数，输入输出不同，但是不会直接读取其他token向量

ChatGPT（OpenAI Codex）评阅。3.6.1 FFN 中文概念首答 2/2，信心未报。正确指出同一层各位置共享参数、逐位置独立运算。措辞提醒：输入不同，输出可以不同，也可以相同。先前注意力层带来的上下文已包含在当前向量里。英文独立表述待验证。

> No. The same feed-forward network is applied independently to each token, with one set of weights shared across all five positions.

中文对照　不会。同一个前馈网络分别处理每个词元，五个位置共享同一套权重。

- [ ] 换情境复测 · Can two tokens have different FFN outputs when the weights are shared? Explain in English.

## 05 · Week 9 · 3.8 数值漏答，原理正确

> 第一个 token 的 LayerNorm 输出不会变，LayerNorm 是对每个 token 单独做的，只在它自己的特征维度上算，不会跨 token 去算。full self-attention 里，每个 token 都要和所有 token（包括它自己）算一次相似度。

ChatGPT（OpenAI Codex）评阅。3.8 中文首答 (a) 2/2，直接输入与参数固定，逐 token 沿特征维归一化，理由正确。(b) 理解每个 Query 都与全部 Key 配对，含自身。原题要求的前后分数个数、倍数均未写，待补，暂不结算总分。信心未报。

- [x] 单头完整自注意力，从 5 × 4 扩到 10 × 4，补齐 Before / After / Factor。
- [ ] 概念追问，LayerNorm 输出是否只会是 ±1？已讲反例，提问本身不记错。

> Before: 5² = 25. After: 10² = 100. The number increases by a factor of 4, because attention cost scales quadratically with sequence length.

ChatGPT（OpenAI Codex）评阅。提醒补齐三项数值后，(b) 英文补答 2/2。固定每头维度，单头完整自注意力分数个数为 25 和 100，倍数为 4。3.8 分两次完成，共 4/4，信心未报。保留首次漏写记录，隔日换题复测。

中文对照　原来有 25 个分数，增加后有 100 个，变为原来的 4 倍，因为完整自注意力的计算量随序列长度呈二次增长。

## 06 · CNN 1.1 · 计算正确，符号解释不完整

> -4+1+-4+1=-6

> 因为用对应的位置\*Kernel的对应位置

ChatGPT（OpenAI Codex）评阅。首答 −6 正确。追问时说出了对应位置相乘，尚未解释符号。该核每行权重为 [−1, +1]，左列贡献 −8，右列贡献 +2，负项绝对值更大。信心未报。下一步换亮度和方向让学生先判断正负，再说明理由。

> The output is negative because the left column is brighter and has negative weights. Its contribution outweighs the positive contribution from the right column.

中文对照　左列更亮，权重为负，负贡献的绝对值大于右列的正贡献，所以输出为负。

- [ ] 换图块先判断符号，再用英文解释。区分相乘规则与结果的符号。

### CNN 1.1 · 整块符号变式首答

> I think it's positive because 2 is negative and occupies a smaller weight, while 8 is positive and occupies a larger weight.

ChatGPT（OpenAI Codex）评阅。正号判断正确，理由需修正。两行均为 [2, 8]，两列像素均为正。权重 −1 和 +1 的绝对值相同，每行加权贡献为 −2 和 +8。不能将负贡献说成负像素，也不能把贡献大小归因于权重幅度。信心未报。下一步只反转核的符号，检查能否独立区分像素、权重与贡献。

> The output is positive because each row contributes −2 on the left and +8 on the right. The positive contribution is larger in magnitude.

中文对照　每行左侧贡献 −2，右侧贡献 +8。正贡献的绝对值更大，所以输出为正。

### CNN 1.1 · 反转卷积核后的解释

> This is negative because the weight is the same, but the pixel values are 2 and 8. Since 8 is larger than 2, the contribution of 8 is larger than 2, so it is negative.

ChatGPT（OpenAI Codex）评阅。正确判断负号，已意识到 8 对总和影响更大。“the weight is the same” 需要明确是绝对值相同，两列分别为 +1 和 −1。每行贡献 +2、−8，后者绝对值更大，需说清 8 乘的是负权重。信心未报。下一步用不同权重幅度做一次简短迁移检查，再进入步幅、填充。

> The weights have the same magnitude but opposite signs. In each row, the negative contribution (−8) outweighs the positive contribution (+2), so the output is negative.

中文对照　权重的绝对值相同，符号相反。每行负贡献 −8 的绝对值大于正贡献 +2，所以输出为负。

### CNN 1.1 · 权重绝对值不同的变式

> 不可以了，因为绝对值是5更大

ChatGPT（OpenAI Codex）记录。每行输入 [2, 8]、权重 [+5, −1]，共两行。正确指出不能仅凭较大像素对应负权重判负，注意到 |+5| > |−1|。尚未写出加权贡献与总和，未报信心。下一步补算原题，保留首答与列式提示后的答案。

### CNN 1.1 · 分列提示后的补答

> 具体结果是左侧20 右侧-16，一共4

ChatGPT（OpenAI Codex）评阅。两列贡献与激活前输出全部正确。左列 2 × 5 × 2 = 20，右列 8 × (−1) × 2 = −16，合计 4。信心未报。保留首答记录，隔时复测英文解释。

## 07 · CNN 1.2 · 分子括号和向下取整

> 可以得到：6+2-3/2+1=
>
> 感觉不太对吧，这怎么是分数

ChatGPT（OpenAI Codex）记录。CNN 1.2 首答未完成，信心未报。数字代入齐全，横写缺分子括号与向下取整符号，未确认实际按键。已说明 (6+2−3)/2 = 2.5 是可移动距离除以步幅，只能移动 2 个完整步长，另计起始位置。保留首答与提示后结果的区别。

- [ ] 换题独立列式，区分完整移动次数和窗口位置数，写全高与宽。

### CNN 1.2 · 提示后补答

> 3
> 3

ChatGPT（OpenAI Codex）评阅。提示后边长 3 正确，输出 3 × 3。第二个 3 可能是宽度或信心，保留原答，不代填信心。完整列式与取整仍待换题独立验证。

## 08 · CNN 1.3 · 最大池化的窗口大小

> 那就是每次锁定9宫格，然后得到
>
> 8 9
> 9 9

ChatGPT（OpenAI Codex）评阅。首答矩阵形状 2 × 2 正确，未展示尺寸列式。学生使用 3 × 3 窗口，四个数完全符合该窗口在步幅 2、无填充时的结果。题设要求窗口 2 × 2，正确输出为 [[5, 8], [6, 7]]。两种设置输出形状恰好相同。已演示每个方向的起点为第 1 和第 3 格，2 × 2 窗口不会覆盖第 5 行和第 5 列。信心未报。

- [ ] 保持窗口大小，改变步幅，解释最右侧窗口的覆盖范围。

### CNN 1.3 · 步幅改为 1 的复测

> 那就变成了
> 2 5 1
> 4 1 8
> 6 2 3
>
> 然后得到：
> 5 8
> 6 8

ChatGPT（OpenAI Codex）记录。学生在原图左上 3 × 3 范围内的四个最大值均正确，已会重叠取窗。未覆盖完整 5 × 5 输入，未答指定的右上角列号和最大值。信心未报。步幅只改变窗口移动的距离。步幅 1 时第一行窗口依次覆盖第 1–2、2–3、3–4、4–5 列，最右上角取 [3,9] 和 [2,9]，最大值为 9。输出为 4 × 4。

- [x] 更换输入宽度后正确判断覆盖范围，见下方 6 × 6 新题。

### CNN 1.3 · 6 × 6 新题独立复测

前题讲解后，学生确认步幅 1 的第一行为 [5, 8, 8, 9]，并指出此前误解了窗口大小。7 列口头追问未另交，改做以下新题。

题设为单通道 6 × 6 输入，3 × 3 最大池化，步幅 2，无填充。要求写尺寸与过程、每窗比较数、完整输出。

> 3*3, so the every matrix is 3\*3,and is stride=2*
> 所以就是不要最右侧一列和最底下一行
> 得到
> 7 7
> 8 9
>
> 9 values are campared

ChatGPT（OpenAI Codex）评阅。自编题首答按练习标准 3.5/4，信心未报。(a) 0.5/1，矩阵形状与边界判断正确，缺明确的尺寸推导。3 × 3 按窗口理解。(b) 1/1，每窗比较 9 个值，campared 应为 compared，不扣分。(c) 2/2，四个最大值全部正确。能独立处理本题的末行末列，不能泛化为每题都要去掉一行一列。补写 (a) 和信心后再学习卷积参数量与权重共享。

### CNN 1.3 · (a) 补写公式

> o=n+2p-k/s+1
>
> 然后可以代入了

ChatGPT（OpenAI Codex）记录。横写分子括号与向下取整再次遗漏，关联错题 07。按所写顺序只有 k 除以 s，实际按键和心算方式未确认。已提示 O = floor((N + 2P − K) / S) + 1。具体代入和信心未交，首答 3.5/4 保留，不重复扣分。

### CNN 1.3 · 尺寸代入追问

> N为啥=6呢

解释 N 是原始输入边长后，学生回复：

> 3

ChatGPT（OpenAI Codex）记录。单独的 3 未注明步骤，不能确定指分子还是最终边长，不代填信心。分子为 3，除以步幅 2 得 1.5，向下取整为 1，加起始位置得到边长 2，与原答矩阵一致。首答记录不变，待确认向下取整和加 1 的原因。

> 没有，我说的是分子，正确答案是2

ChatGPT（OpenAI Codex）更正。学生明确 3 指分子，2 指最终边长，均正确。没有四舍五入错误。原答矩阵 2 × 2 正确，首次未完整列式的记录保留，信心未报。

## 09 · CNN 1.4 · 参数共享

以下自编题由 ChatGPT（OpenAI Codex）整理，均未设分值、未报信心。[完整作答记录](SEMTM0051-2026-12-14-session.md)

> 那就是需要计算4次，一共有4个可学习参数

次数对，漏列共享的 w、b。讲解后改为 8 个位置，答对 8 次、2 个参数。单通道三核题首答 784，未列式，应为 3 × (3² + 1) = 30。输入翻倍时参数量不变，漏说各位置复用同一套参数。英文可写 The number of learnable parameters stays the same because each filter shares its weights and bias across positions. 双核变式经提示补对整层算式，52 由评阅者算出。

## 10 · CNN 1.5 · 权重和偏置分开数

RGB 双核 5 × 5 答 52，应为 152。十核 3 × 3 正确识别通道和核尺寸，但答 152，应为 280。去偏置答少 1 个，整层应少 10 个。四核题答 4、4、112，仅权重数应改为 108。

> （3x3+1）x3x2=60

双核 54 个权重算对，偏置按每核一个，共 2 个，总数 56。三核题将总数 84 也写作权重数，讲评后更正为 81，另有 3 个偏置。

- [ ] 换题独立列出权重、偏置、总数，再用英文解释参数共享。

## 11 · CNN 1.6 · 输出尺寸与感受野

三层 3 × 3 卷积，步幅 1、无填充。7 × 7 输入答「1个像素区域」，输出为 1 × 1，单点感受野为 7 × 7。换 9 × 9 后两项均对。12 × 12 两层题答「5x5 / 也是5」，感受野边长对，输出应为 8 × 8。给起点后，14 × 14 变式两行均对。

- [ ] 无提示逐层写出两种边长。

## 12 · RNN 2.1–2.2 · 状态与激活

> 不会相同，因为中间can的状态h也不一定相同

同一确定性模型中，读 can 前状态均已清零，输入也相同，因此新状态与下一词分布相同。换成相同非零状态后答对，也能指出 fly 接收 h₂。

第四步问激活前的值，答 0.595。先否认又澄清「哦哦，我是算了，所以分为激活前和激活后是吧」。按给定近似值，z₄ = 0.6832，h₄ ≈ 0.594。提示后二选一答对传递 h₄。

- [ ] 换数独立算出并标注 z、h 和传给下一步的值。

## 13 · RNN 2.3–2.4 · 英文与漏答

「I think is cant」判断和理由对，改为 No, it can't. Each hidden state depends on the previous one. 翻倍数列正确，漏标第 4 步为 16，继续会指数增长。裁剪例题 −2 和 0.000001 均对，漏写一般结论。Gradient clipping limits large gradients but does not amplify small ones.

## 14 · RNN 2.5 · LSTM 保留、写入与输出

保留旧记忆时两个门方向正确，「most access」改为 should be close to。输出门接近 0 的理由首答漏写，提示后只说当步无需输出。信息可留在细胞状态中，保留多少取决于遗忘门。

> The memory that is before is hidden this step, and the input will not display, jus output will display this step

当 f、i 接近 0，o 接近 1，旧记忆几乎被清除，新写入很少，c、h 均接近 0。

> 最终输出不会接近于0，因为有过往的记忆，即使不写入新信息也会有过往的记忆

改为 f 接近 1 后，先答对旧记忆保留，再补对 h 不接近 0。理由还需补上 o 接近 1，故 h ≈ tanh(0.8) ≈ 0.664。

- [ ] 换门值独立解释 c 和 h 的变化，用英文区分遗忘与暂不输出。

## 15 · 样卷 A 首次交卷

2026 年 12 月 14 日 16:19（伦敦）收到三张作答照片。学生已确认这是全部作答，空白一律记错。ChatGPT（OpenAI Codex）按[官方样卷评分细则](https://github.com/semtm0051/2026_27/blob/main/exams/2026_sample_semtm0051_ans.pdf)第 2–8 页估分。只记录与学习有关的作答要点，未上传照片。信心、计时、是否全程闭卷均未报。交卷前刚讲过学习率，Q2 标记为近期提示过。补答和换题成绩另记。

| 部分 | 得分 | 核分依据 |
| --- | ---: | --- |
| 短题 Q1–7 | 8/14 | 2、1、1、0、1、1、2 |
| 短题 Q8–14 | 4/14 | 0、1、1、0、1、1、0 |
| 短题 Q15–18 | 0/8 | 0、0、0、0 |
| 短题 Q19–21 | 2/6 | 0、2、0 |
| 短题 Q22–25 | 0/8 | 0、0、0、0 |
| 长题 Q1 | 4/10 | 3、1、0、0 |
| 长题 Q2、Q3 | 各 0/10 | 都空白，各小问均记错。三题取最高两题，只有一个零分计入总分。 |
| **总计** | **18/70** | **短题 14/50，长题 4/20，约 25.7%。距 42 分的训练目标差 24 分。** |

### 短题逐项记录

| 题 | 分数 | 卷面作答和判分 |
| --- | ---: | --- |
| 1 | 2/2 | 写出取均值，30/5 = 6。 |
| 2 | 1/2 | 学习率太小收敛慢、迭代多，给 1 分。太大时原答写成 η 自己振荡或发散。严格按主语扣 1 分，若老师认可上下文可多 1 分。 |
| 3 | 1/2 | 写到 sin x、cos x 及 linear in parameters (a,b,c)，给参数线性 1 分。未明确完整特征向量 (1, sin x, cos x)。 |
| 4 | 0/2 | “the softmax is the step” 未说明概率分布，未写完整计算式。Softmax 把实数向量变成各项为正、和为 1 的概率向量。第 i 项为 exp(aᵢ) 除以所有 exp(aⱼ) 的和。 |
| 5 | 1/2 | 分母写 2.718 + 1 + 2.718，给方法分。结果依次写 0.422、0.155、0.422。前两个 logits 相同，应依次为 0.422、0.422、0.155。 |
| 6 | 1/2 | 写出 sigmoid 输出范围 (0,1)。还要说明二元交叉熵在本题中需要正类概率，原始分数未必在此区间。 |
| 7 | 2/2 | 明确标记 y = 0 时 2.303，y = 1 时 0.105。顺序不同不扣分。 |
| 8 | 0/2 | 空白。多层可组合低层特征来学习高层特征，表达某些复杂函数时比单个宽隐藏层需要更少的单元。 |
| 9 | 1/2 | S 形正确，画成经过原点、两端趋近 −1 和 1。sigmoid 经过 (0, 0.5)，两端趋近 0 和 1。 |
| 10 | 1/2 | 写 50 × 10 + 1 = 501。权重数对，每个输出各有一个偏置，故 500 + 10 = 510。 |
| 11 | 0/2 | 写到参数的非线性，未解释合并。令 W = W₁W₂，便有 y = xW。没有中间非线性，整体仍是一个线性映射。 |
| 12 | 1/2 | 画对折点及两侧，给图形分。文字算出 0.5，但未完整列出分段条件。x < 0.5 时输出 0，x ≥ 0.5 时输出 2x − 1。 |
| 13 | 1/2 | “training round” 未说明遍历全部训练集一次。10 000/100 = 100 次更新正确。 |
| 14 | 0/2 | 原答为缺训练数据、两条曲线间距大。欠拟合指模型没能学到数据结构，例如容量不足或训练不足。训练损失和验证损失通常都高、彼此接近。 |
| 15 | 0/2 | 只提解释数据、提升效率。自编码器用编码器和解码器重构输入，瓶颈表示可用于压缩或去噪。 |
| 16 | 0/2 | 空白。VAE 编码器给出分布参数并从中采样，KL 项使后验靠近先验。 |
| 17 | 0/2 | 空白。从先验抽取 z，再交给解码器生成样本。 |
| 18 | 0/2 | 空白。L1 鼓励大部分激活为零，宽隐藏层提供大量候选特征，每次只激活少量。 |
| 19 | 0/2 | 只标了 K = 3、S = 1、P = 1，未写两次输出。卷积后边长 (64 + 2 − 3)/1 + 1 = 64。按不重叠池化，64 × 64 变为 32 × 32。 |
| 20 | 2/2 | 放大复核，读作 (5 × 5 × 8 + 1) × 32 = 6432。包括 6400 个权重和 32 个偏置。 |
| 21 | 0/2 | 空白。两个要点是同一卷积核跨位置共享权重，以及每个输出仅连接局部输入。 |
| 22 | 0/2 | “query is search” 接近正确。Key 未说清与 query 匹配，Value 被当作 bias。细则要求至少两个角色说对方可得 1 分。Q 是想找什么，K 用于匹配，V 是取回并按权重混合的内容。 |
| 23 | 0/2 | 只见划掉的标题，按空白记错。Self 的 Q、K、V 同源。Cross 的 Q 来自一个序列，K、V 来自另一个序列。 |
| 24 | 0/2 | 写不同单词有不同权重和特征。缺少遮住未来位置和避免训练时偷看下一个词两个要点。 |
| 25 | 0/2 | 空白。多组独立 Q、K、V 投影并行计算，拼接后再投影，让不同的头同时捕捉不同关系。 |

### 长题逐项记录

| 题 | 分数 | 卷面作答和判分 |
| --- | ---: | --- |
| 1(a) | 3/3 | a₁ = (1,−1)，φ₁ = (1,0)，f = 2，右上角 L = 1。全部正确。 |
| 1(b) | 1/3 | ∂L/∂f = 2 正确。后面试图倒推 W₂，写出 (1/2,0)。题目要求梯度。对每个分量，∂L/∂W₂,ᵢ = (∂L/∂f)φ₁,ᵢ，因此梯度是列向量 (2,0)ᵀ。 |
| 1(c) | 0/2 | 空白。先把 2 乘以 W₂ᵀ 得 (4,2)，再逐项乘 ReLU 导数 (1,0) 得 (4,0)。 |
| 1(d) | 0/2 | 只圈题号，未作答。第二列不变，第二个隐藏单元的预激活为负，ReLU 导数为零，梯度传不到这一列。 |
| 2(a–d) | 0/10 | 全部空白，分项为 0/3、0/2、0/3、0/2。待换题检查原始分数矩阵、遮罩、加权输出和复杂度。 |
| 3(a–d) | 0/10 | 全部空白，含第 5 页末问，分项为 0/3、0/2、0/3、0/2。待复测 ELBO、KL、重参数化和稀疏特征。 |

### 下次练习

- [x] 讲解后换输入写出卷积与池化尺寸，并用英文解释权重共享和局部连接。仍待无提示复测。
- [ ] 从头做一道新的注意力长题。先保留原始得分矩阵，再做遮罩和逐行归一化。复测短题 22–25。
- [ ] 口述 AE 和 VAE 的区别、生成步骤及稀疏项，再换数重做全连接偏置和反向传播。
- [ ] 对所有未满分小题复测。按新题实答另记分数和信心，保留本次首答。

## 16 · 卷积输出边长与元素总数

12 月 14 日 · ChatGPT（OpenAI Codex）整理。样卷 A Q19 后的自编辅导，信心未报，无独立得分。A 卷首答分不变。

> 那卷积公式就是 image size side + paddingx2，然后kernel - window size，再除1的值再+stride对吧

已解释卷积核就是滑动窗口。标准无膨胀卷积中，先用加上两侧填充后的边长减去核边长，再除以步幅、向下取整，最后加 1 计入起点。32 × 32 输入、5 × 5 核、填充 1、步幅 1，再做 2 × 2 步幅 2 的池化，这道题已提示，尚未交答案。学生接着询问公式用途和卷积含义，已用滑动示例讲解。

> 5+0-3/1+1=9

5 × 5 输入、3 × 3 核、无填充、步幅 1 的辅助题。边长为 3，应写空间尺寸 3 × 3，单张输出图有 9 个元素。原式缺少分子括号，未确认是否有意将两边相乘。讲评后待换题复测。

- [x] 已在提示后换数据写出两次输出的高和宽。
- [x] 单通道池化换题，区分输出尺寸和取最大值次数。
- [ ] 待无提示列式，检查多通道总次数与池化层数。

### 19:40 · Q19 讲评与自编变式

ChatGPT（OpenAI Codex）记录。信心均未报。A 卷原题空白，仍计 0/2。以下池化均为窗口 2 × 2、步幅 2、无填充。

- 10 × 10 输入，卷积核边长 3，步幅 1，无填充。首答「8」边长对，已提示完整尺寸写 8 × 8。下一步池化答「4x4」正确。分步辅导未设分值。
- 22 × 22 输入，卷积核边长 5，步幅 2，填充 1。首答「10x10 / 8x8」得 1/2。卷积后边长 10 正确，池化后边长应为 5。讲解后学生改答「哦哦如果变成了10x10，那就是5x5」。不改首答。
- 28 × 28 输入，卷积核边长 5，步幅 1，填充 1。讲解池化也能用窗口尺寸公式后，学生首答「26x26 / 13x13」，两项结果均对，2/2。未展示列式，尚未验证无提示复现。32 × 32 初始练习仍待答。

> 所以这个公式就是用来算有这些元素之后的新的排布的是吗

> 那比如我记得有的第二题会这样问着你，有几个max polling，你怎么去算呢

公式沿高、宽分别数有效窗口。每个通道中每个输出格对应一次取最大值，13 × 13 即每个通道 169 次。若统计所有通道则再乘通道数。本例只有一层池化，标准最大池化没有可学习参数。原题英文未提供，按提问用词区分。

**换题复测**　单通道 16 × 16 输入，2 × 2 最大池化，步幅 2，无填充。学生首答「输出尺寸是8x8 / 64」，尺寸和取最大值次数各得 1 分，合计 2/2，信心未报。多通道总次数和层数未测。下一题为 A 卷 Q21。

## 17 · 卷积层与全连接层

12 月 14 日 20:03 · ChatGPT（OpenAI Codex）整理。A 卷 Q21 原卷空白，保留 0/2。以下练习均未报告信心。

- 自编练习用 10 × 10 灰度图、一个全连接输出神经元或一个 3 × 3 卷积核。忽略偏置时首答「全连接层有10个 / 卷积层有2个队吗」。全连接权重为 100 个，卷积权重为 9 个。随后问「不考虑b的话是9个，如果考虑b的话是18个，对吧」。一个卷积输出通道仅加一个偏置，共 10 个参数。
- 讲解后换为 20 × 20 灰度图。单个 5 × 5 卷积核答「weight是25 / 然后bias1 / 26」，单个全连接输出神经元答「400，1，401」。两次均按权重、偏置、总参数各 1 分，分别为 3/3。
- 已展示英文参考答案，随后请学生用自己的话回答 A 卷 Q21。

> Because the covolutional layer uses local connections and it shares the same weights.

按官方样卷答案第 5 页，局部连接和权重共享各 1 分，讲解后补答 2/2。拼写改为 convolutional，建议明确写出 across spatial positions。待换题独立复测。下一题为 Q22，用查词典的例子区分 Query、Key 和 Value。

## 18 · 注意力中的查词类比

12 月 14 日 20:07 · ChatGPT（OpenAI Codex）整理。A 卷 Q22 原卷 0/2 不变。已用查词典举例并翻译题干，以下为讲解后补答，信心未报。

> The query is the thing that want finding
>
> the Key is compare with the word that you want find
>
> value is the final result word

按官方样卷答案第 5 页，答对两个角色得 1 分，三个得 2 分。补答保守估 1/2。Q 表达了想查什么，K 提到了与查询比较。V 的「final result word」含义不够明确，容易与预测出的单词混淆。查词时，词条对应的释义就是 V。在注意力中，模型根据 Q 和 K 的匹配程度分配权重，再按权重把各个 V 加起来。

- [x] 20:10 · 在提示后用英文重新解释 Value，原答「the information you get」。查词典的语境下，已说清 Value 是获取的信息。结合前两句，修正后可得 2/2，信心未报。保留原卷和首次补答分数。
- [ ] 稍后无提示复测三个角色。

## 19 · 两种注意力中 Q、K、V 的来源

12 月 14 日 20:12 · ChatGPT（OpenAI Codex）整理。A 卷 Q23 原卷空白，保留 0/2。展示来源表及翻译例子后，问 Q 来自中文序列、K 和 V 来自英文序列时属于哪一种注意力，学生答「cross」，判断正确。提示 same sequence 和 different sequences 后，学生补答如下，信心未报。

> self-attention is from the same sequence, but the cross-attention is different sequences

按官方样卷答案第 5 页，两种机制各 1 分。学生抓住了同源和不同源的区别。仅按英文补答保守估 1/2，第二句缺少分组。先前只提示两个关键词，未强调答题时要写出主语。Self-attention 中 Q、K、V 来自同一个序列。Cross-attention 中 Q 来自一个序列，K 和 V 一起来自另一个序列。

- [x] 20:15 · 看过英文范句和 AAA、ABB 提示后，补全了两种注意力的来源分组。
- [ ] 稍后无提示复测。

> In the self-attention, the Q K V from the same sequence. In the cross-attention, the Q from a sequence, but the K and V from the another sequence

修正后两项概念均正确，讲解后补答 2/2，信心未报。英文表达用 Q, K and V come from，单独的 Q 用 comes from。another sequence 前省去 the。

## 20 · 因果掩码

12 月 14 日 20:19 · ChatGPT（OpenAI Codex）整理。A 卷 Q24 原卷 0/2 不变，信心未报。用 I love eating apples 说明下一个词预测，问提前看到 eating 会怎样，学生答「作弊」。展示遮罩表及参考答案后，学生英文补答如下。

> the causal mask can prevent the model from seeing the next tokens

按官方样卷答案第 5 页，单看英文补答估 1/2。写出了阻止关注后续位置，建议用 future tokens 表示所有未来位置。中文已说出「作弊」，英文还缺原因。若训练时能看到目标词，模型就可以照抄，而实际生成时目标词尚未出现。

- [x] 20:20 · 提示 prevent information leakage 和 during training 后，学生补写了原因。
- [ ] 稍后无提示复测。

> next half sentence:and the model can't copy or look the next token during training

两句合看可得 2/2。copy 说明模型在训练时可能照抄目标词。建议用 so 连接前后两句，直接写 so the model cannot simply copy the correct next token during training。若保留 look，需用 look at。信心未报。

## 21 · 多头注意力

12 月 14 日 20:24 · ChatGPT（OpenAI Codex）整理。A 卷 Q25 原卷空白，仍计 0/2。信心未报。用 Tom gave Mary a book 举例，问一个头能否为同一查询同时生成多套独立注意力权重，学生答「no」，判断正确。展示范句并提示并行、独立投影和不同关系后，学生英文补答如下。

> Multi-head attention uses the multiple attention heads in parallel. And each has its own Q, K and V matrices, allowing the model can capture different relationship

按官方样卷答案第 5 页估 2/2。写出多个头并行计算且各有自己的投影矩阵，解释了可以同时捕捉不同关系。完整描述还可补充各头输出拼接后再投影。语法上用 multiple attention heads，不加 the。用 allowing the model to capture different relationships，或用 so the model can capture different relationships。

- [ ] 稍后无提示复测 Q22–25。

## 22 · 点积与原始注意力得分矩阵

12 月 14 日 20:29 · ChatGPT（OpenAI Codex）整理。A 卷 Section B Q2(a) 原卷空白，保留 0/3。信心未报。

- 求 x₁ 与 x₂ 的点积，首答「我记得没错的话，是1 0对不」。已说明对应位置相乘后还要相加，1 + 0 = 1。再问 x₁ 与自身的点积，学生答「2」，正确。
- 表中已填 S₁₁ 和 S₁₂，学生自行补对余下七格，提交的完整矩阵如下。

```text
2 1 1
1 1 0
1 0 1
```

与官方样卷答案第 7 页一致，辅导后补答 3/3。本题 Q 和 K 都等于输入，所以原始得分矩阵对称。一般注意力层的 Q、K 投影可以不同。

- [ ] 换数据无提示复测点积和矩阵。

## 23 · 因果掩码的位置和原因

12 月 14 日 20:32 · ChatGPT（OpenAI Codex）整理。A 卷 Section B Q2(b) 原卷空白，保留 0/2。提示只能看到自己和过去，用 X 标出需要遮住的位置。学生先回答了原因，信心未报。

> Because the model has information leakage, and need hidden the information during the training phase.

补答提到了信息泄露。要说清因果关系，训练时遮住未来的词，可以防止当前位置提前看到正确答案。英文用 to prevent information leakage 或 needs to hide future tokens。按样卷答案第 7 页，位置和原因各 1 分。首句仅回答了原因。

- [x] 20:33 · 逐行提示可以看到哪些词后，学生用问号标出了遮罩位置。

```text
2 ？？
1 1 ？
1 01
```

末行按 1 0 1 理解。S₁₂、S₁₃、S₂₃ 位置全对，位置得 1/1。结合此前防止信息泄露的解释，辅导后合计估 2/2。考试应明确写出防止看到未来词。softmax 前把这三格的分数设为 −∞。S₂₃ 原本是 0 也要遮住，S₃₂ 保留 0。信心未报，待无提示复测。

## 24 · 注意力权重与输出向量

12 月 14 日 20:44 · ChatGPT（OpenAI Codex）整理。A 卷 Section B Q2(c) 原卷空白，保留 0/3。信心未报。按官方样卷答案第 7 页区分三个得分点。

- 位置 1 的输出。已列出 softmax 算式，学生答出权重「1 0 0」。助教示范如何用这组权重对三个 Value 加权，得到 (1.00, 1.00)。
- 位置 2 的权重。学生追问 Value 的出处、为何按位置取行、指数和输出的含义。已说明本题的单位矩阵使 vᵢ = xᵢ，每个位置取相应一行做 softmax。位置 3 取行小测答「101」，正确。助教给出位置 2 的权重 (0.5, 0.5, 0) 和加权算式。
- 位置 2 的输出。学生原答如下。

> 奥，我懂了，(0.5 0.5)+(0.5,0)+(0,0)=1, 0.5

逐坐标相加正确，最后一步得 1/1。按题意写为 (1.00, 0.50)。整题为分步辅导，未单独评总分。

- [ ] 换数据无提示复测。先自己算每一行的权重，再算各位置的输出，保留两位小数。

## 25 · 注意力得分的计算成本

12 月 14 日 20:45 · ChatGPT（OpenAI Codex）整理。A 卷 Section B Q2(d) 原卷空白，保留 0/2。信心未报。用 3、4、5 个 token 分别对应 9、16、25 个原始分数举例后，问 n 个 token 对应多少个分数，学生答「nxn」。

完整得分矩阵有 n² 个元素。在每个头的向量维度固定时，计算这些分数的时间复杂度为 O(n²)。按样卷答案第 7 页，辅导中第一部分得 1 分。

20:47 · 列出长度翻倍的例子后，学生回答如下。

> because the long sequnence need to calculate more data and token

知道长序列的计算量会增大，但未说出增幅或时间与内存代价。结合前答，保守估 1/2。已讲解长度翻倍后，矩阵的行数和列数都翻倍，(2n)² = 4n²。建议用 attention scores 指明要算的对象，用 long sequences require more time and memory 说明影响。信心未报。

- [ ] 换成长度变为 3 倍，检查能否推算分数个数的变化并用英文解释代价。

### 20:50 · Q2(d) 英文表述

ChatGPT（OpenAI Codex）记录。讲解后学生询问复杂度的适用范围，并提出「the computational cost is O(n2), need more time and memory.」。已提到平方增长、时间和内存。建议写成 “The computational cost is O(n²), so long sequences require more time and memory.” 本题讨论固定向量维度下的标准自注意力得分计算。换成三倍长度的练习未答，保留待测。按学生要求继续下一题。

## 26 · 第一轮滚动复习

12 月 14 日 21:00 · ChatGPT（OpenAI Codex）整理。两道自编换数题独立首答合计 3/4，信心未报。讲解后的补答单列，保留 A 卷成绩。

**第 1 题 · 注意力输出 1/2**　位置 2 得分 (2, 2, −∞)，V₁ = (2, 0)、V₂ = (0, 4)、V₃ = (1, 1)。首答如下。

> （a)(0.5, 0.5, 0)
>
> (b) 0.5+0.5=1
> and V1 out put=(2,0)
> V2 out put=(0,4)
> V3 out put=(1,1)

权重正确。第二问只验证了权重之和并列出原向量。给出加权算式后学生答「(1, 0)+(0,2)+(0,0)」，三个乘积正确。最后的逐坐标相加由助教演示，得到 (1, 2)。

**第 2 题 · 卷积与池化 2/2**　输入 32 × 32，卷积核 5 × 5、步幅 1、无填充，接 2 × 2 最大池化、步幅 2、无填充。独立首答「28x28 / 14x14」，两项正确。

- [ ] 完成 Q1(b) 后穿插一题新的注意力问题，独立写出权重和最终向量。卷积尺寸留到更晚抽查。


## 27 · 反向传播与不更新的列

12 月 14 日 21:26 · ChatGPT（OpenAI Codex）整理。A 卷 Section B Q1(b–d) 辅导及自编变式，信心未报，保留原卷成绩。

- Q1(b) 练习。学生判断第二项系数为零时改变第二个权重不会改变输出，答「no」正确。换系数后答「3 / 5」正确。求两个权重的梯度时两次只给一个分量「2」「20」。学生希望用整道题练习。
- 完整变式。x = (1, 2)，W₁ 两行为 (2, 1)、(−2, 1)，W₂ = (−1, 2)ᵀ，y = 4。学生先报 ∂L/∂W₂ 为「0，12」，两分量正确。未见完整前向过程和链式法则列式，不评整题总分。
- Q1(c) 讲解。学生问「那以后可以理解为直接就是Lt x W2t」。本题 L 和 ∂L/∂f 恰好同为 4。讲解用 ∂L/∂f 乘 W₂ᵀ，示范得到 (−4, 8)。经提示后学生答「0，8」，ReLU 反传结果正确。
- Q1(d) 首答「第二列，我忘了为啥了，是为啥来着」，本小问 0/2。已讲解每列对应一个隐藏单元。若某分量的预激活为负，ReLU 在该点导数为零，这次普通梯度下降中对应列的梯度全为零，权重不变。

| 题目 | 激活前 a₁ | ∂L/∂a₁ | 不更新的列 |
|---|---|---|---|
| A 卷原题 | (1, −1) | (4, 0) | 第二列 |
| 自编变式 | (−2, 3) | (0, 8) | 第一列 |

- [x] 第二轮已按顺序复测注意力和 Q1(c–d)。无提示复测仍待完成。

## 28 · 第二轮滚动复习

12 月 14 日 21:59 · ChatGPT（OpenAI Codex）整理。两道自编题均未报信心，原卷成绩不变。

**注意力 3/3（提示后）**　位置 2 原始得分为 (0, 0, 3)，V₁ = (2, 6)、V₂ = (4, 2)、V₃ = (8, 4)。先问「我还真忘了思路了，是啥来着」。讲解遮罩、softmax 和加权输出后，依次答「0 0 负无穷」「0.5 0.5 0」。学生写出三项「1 3 / 2 1 / 0 0」，提示逐坐标相加后答「3， 4」。仍需无提示完整做一次。

**反向传播 3/4（分步练习）**　a₁ = (3, −2)，W₂ = (2, 5)ᵀ，∂L/∂f = −2。

- (a) 独立首答「-4 -10 / -12 0」，1/2。第一步正确。第二步把正激活值 3 当成斜率，ReLU′(3) = 1，故 ∂L/∂a₁ = (−4, 0)。
- (b) 在 (a) 订正后作答，2/2。原答「second, because the ReLU=0, the 斜率 also is 0, so it will not change」。选对第二列，并指出斜率为零。英文可写 “The second column stays unchanged because the second preactivation is negative, so the ReLU derivative and the gradient for that column are both zero.” 第二个神经元的激活前值为负，ReLU 导数为零，第二列的梯度全为零，因此该列保持不变。

- [ ] 下次闭卷换数据检查注意力输出、ReLU 导数和零梯度列。先交完整答案再批改，避免后面的判断受前一问订正提示。


## 29 · 注意力整题变式

12 月 14 日 22:10 · ChatGPT（OpenAI Codex）整理。学生选择继续复习。自编 10 分题，向量依次为 (1, 0)、(1, 1)、(0, 1)，Q、K、V 的投影均为单位矩阵，忽略缩放。按官方样卷答案第 7 页的给分点类比批改，数字按本题重算。照片可见部分暂估 4/10。未报告信心或实际用时，不改原卷成绩。

| 小问 | 暂估 | 首次提交和讲评 |
|---|---|---|
| (a) | 3/3 | 学生问思路，提示两两点积并示范 S₁₂ 后提交三行 (1,1,0)、(1,2,1)、(0,1,1)。九格全对，标记为提示后完成。 |
| (b) | 1/2 | 正确将 S₁₂、S₁₃、S₂₃ 改为 −∞。未写防止当前位置提前看到未来词的理由。 |
| (c) | 0/3 | 正确写出两行的指数值 (2.718,0,0) 和 (2.718,7.389,0)。未写逐行归一化后的权重和两行输出。三个给分点依次是位置 1 的输出、位置 2 的权重、位置 2 的输出。 |
| (d) | 暂计 0/2 | 可见部分读作 “Because the long-sequence need calculate more token and …”。照片右边截断，不能推断后文。未见明确的平方增长或其代价，若收到原答余文再核。 |

位置 1 的权重为 (1,0,0)，输出 (1.00,0.00)。位置 2 每项除以本行总和 e + e²，得到约 (0.27,0.73,0)，对 V 加权得到 (1.00,0.73)。检查时先看权重和是否为 1，再看输出是否为两维。序列长度翻倍，完整得分矩阵的格数变成四倍。

- [ ] 无提示复测不同分数下的逐行 softmax 和输出。补写遮罩理由与复杂度解释。后续安排完整反向传播变式。
