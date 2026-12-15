# SEMTM0051 当日错题本 · 2026 年 12 月 15 日

**ChatGPT（OpenAI Codex）** · 伦敦时间 · [续学交接](SEMTM0051-handoff.md) · [前一天的错题本](error_bank_2026-12-14.md)

## 01 · Q17 从训练好的 VAE 生成样本

00:09 · 样卷 A 首次交卷空白，保留 0/2。询问生成时是否需要编码器，学生答「不需要了我觉得，因为VAE可以实现通过decorder就实现这个」。已讲解先验分布和解码步骤并提供英文范句。补答如下。

> sample a latent from the prior, and pass it through the decorder.

按官方样卷答案第 4 页，先验采样和解码各得 1 分，讲解后 2/2。信心未报。拼写为 decoder，写 a latent vector 更完整。待无提示复测。

- [x] Q16 已独立复测，见第 19 项。Q18 已讲评，见第 4、8 项。

## 02 · 第四轮注意力复测

00:23 · ChatGPT（OpenAI Codex）按照片批改。自编题无提示首答 5/5，信心和实际用时未报。x₁ = (0, 3)，x₂ = (1, 0)，x₃ = (2, 2)。Q、K、V 投影均为单位矩阵，忽略缩放。题目只问位置 2。

| 小问 | 得分 | 卷面作答和核对 |
|---|---|---|
| (a) | 1/1 | 三行 (9, 0, 6)、(0, 1, 2)、(6, 2, 8) 均正确。单独写出位置 2 为 (0, 1, 2)。 |
| (b) | 2/2 | 第二行 (0, 1, −∞)，全矩阵遮罩也正确。解释中提到 information leakage 和 copy or check the next token，理由成立。 |
| (c) | 2/2 | 由 (1, 2.718, 0) 除以 3.718，写出权重 (0.27, 0.73, 0)，再对 Value 加权得到 (0.73, 0.81)。用未舍入权重复核，输出约 (0.731059, 0.806824)。 |

本轮已独立完成上一轮漏掉的加权求和。计时练习只需计算题目所问的行。建议英文写 The causal mask prevents the model from seeing future tokens during training. 即训练时遮住未来的词。

- [x] 第四轮反向传播已完成。注意力留待间隔复测，不改样卷 A 的首答。

## 03 · 第四轮反向传播复测

00:31 · ChatGPT（OpenAI Codex）按照片批改。自编 10 分题，x = (1, 3)，W₁ 两行为 (2, −1)、(1, −1)，W₂ = (1, −2)ᵀ，y = 1。按样卷答案第 6 页的得分点，练习计 10/10。按分量识读 (b)，按第二个单元理解 (d)。正式阅卷对记号的要求未确认。无额外提示，信心和用时未报。

| 小问 | 得分 | 纸面答案和反馈 |
|---|---|---|
| (a) | 3/3 | a₁ = (5, −4)，φ₁ = (5, 0)，f = 5，L = 16。前向点积正确。 |
| (b) | 3/3 | ∂L/∂f = 8，写了 8 · (5, 0) = (40, 0)。链式法则和两个数值正确。本题按列向量约定应写 ∂L/∂W₂ = 8φ₁ᵀ = (40, 0)ᵀ。 |
| (c) | 2/2 | ∂L/∂φ₁ = (8, −16)，再逐项乘 (1, 0) 得 ∂L/∂a₁ = (8, 0)。这次正区间的斜率用对了。 |
| (d) | 2/2 | 原答选第二列，写了 “because the ReLU(a₁)=0, so the slope=0”。从上下文可知指第二个单元。应明确写 a₁,₂ = −4，故该处导数为零，第二列梯度全为零。 |

第四轮自编题合计 15/15，和样卷 A 原始得分分开记录。下次检查 W₂ 梯度的方向和英文解释中的下标。

- [x] Q18 已讲评。Q16 的均值、方差和采样仍待无提示复测。

## 04 · Q18 稀疏自编码器

00:45 · ChatGPT（OpenAI Codex）记录。学生在 1000 个神经元的例子中选了 b（仅 10 个活跃），并解释全零将无法区分输入。看过英文范句和重建损失的例子后补答如下，信心未报。

> The L1 penalty encourage the hidden layer's activation to be zero.
> Because it can get more features, but just activate few features

参照样卷答案第 4 页，两句合看，补答估 2/2。第二句说明只有少数特征活跃，第一句可明确写 most hidden activations。宽层提供大量候选特征，每个输入只用其中少量。英文用 encourages 和 only a few。原卷 0/2 保留。

- [ ] 稍后换问法检查 Q18 能否独立作答。

## 05 · Q16 两次补答对照

00:53 · ChatGPT（OpenAI Codex）整理。无提示时学生说「omg, I forget it」。提示固定向量、均值与方差、采样和 KL 后，英文补答如下。

> AE is fixed latent feature, and VAE is mean and variance can be sampled from generate the new data

按表达意图估 1/2，信心未报。[前次补答](error_bank_2026-12-14.md#32--自编码器与变分自编码器)写出 KL，缺少均值、方差和采样。这次提到了均值、方差与采样，缺少 KL 与先验。两次分数分开记录，未独立通过。

VAE 编码器输出分布的均值和方差。训练时从该分布采样 z 送入解码器，KL 项鼓励该分布接近先验。Q17 生成新样本时直接从先验采样。

00:54 · 看过参考答案后，单独追问 KL 项的作用。原答如下。

> can close to prior

能回忆接近先验的方向，尚未说清哪个分布。信心未报。这次是提示后的补充，保留上面的 1/2，不另计分。可写 The KL term encourages the encoder’s distribution to stay close to the prior.

- [ ] 间隔后不提示关键词，要求一次完整写出采样过程和 KL 项的作用。

## 06 · Q10 全连接层参数计数

00:56 · ChatGPT（OpenAI Codex）自编滚动复习题。仿射层有 30 个输入、4 个输出，求含偏置的可学习参数总数。

> omg, I still forget it

无提示时未给出计算，信心未报。已用[曾经答对的单输出例子](error_bank_2026-12-14.md#17--卷积层与全连接层)提示按输出分别数权重与偏置。随后给出权重、偏置和总数公式。

00:59 · 提示后补答，信心未报。

> OK，weights=120
> biases=4
> 31*4=124

按样卷 Q10 评分点，权重 30 × 4 = 120 得 1 分，偏置 4 个得 1 分，总计 124 正确。补答 2/2，保留原卷成绩。

- [x] 换数后独立复测 2/2，见第 10 项。

## 07 · Q4 Softmax 的定义

00:59 · ChatGPT（OpenAI Codex）记录。官方样卷 Q4 无提示复测，信心未报。

> I forget it

未作答，本轮无提示 0/2。样卷答案将 2 分分给英文定义和公式，各 1 分。联系之前注意力题的两个可见分数 0 和 1，先取指数，再除以指数之和，得到约 0.27 和 0.73。

Softmax converts a vector of real numbers into a probability distribution.

Softmax 把一组实数分数转换成概率分布。

$$\operatorname{softmax}(a)_i=\frac{e^{a_i}}{\sum_j e^{a_j}}$$

01:01 · 看过范例后补答，信心未报。

> softmax converts a vector of real numbers into a probability distribution.

定义正确，得 1/1。公式尚未作答，本次补答暂计 1/2。保留无提示复测成绩。

01:03 · 追问分子和分母，原答如下。信心未报。

> 这个肯定记得，分子是eai，分母是eaj(所有e相加的值)

按括号中的解释，分母是所有指数项之和，公式口述 1/1。书写时指数放在右上角，分母写出求和符号。两次补答合计 2/2，保留本轮无提示 0/2。

- [x] 已复测，见第 23 项。

## 08 · Q18 稀疏自编码器无提示复测

01:07 · ChatGPT（OpenAI Codex）记录。自编变式，信心未报。与[第 4 项的讲解后补答](#04--q18-稀疏自编码器)分开记录。

> （a）L1 penalty encourage the hidden layer's features most to be zero.
>
> (b) Because wider layer has more features, but just choose fixed features

练习估分 1.5/2。样卷两问各 1 分，半分为练习反馈。第一问 1/1，能说出大部分变为零，用 hidden activations 更准确。第二问 0.5/1，记得候选特征多，但 fixed features 容易误解为每个输入都用同一组。每个输入只需激活少数特征，具体组合可随输入改变。

01:08 · 讲解 few 与 fixed 并提供范句后，学生补答 (b)，信心未报。

> because the wider hidden layer provides more features, but only activate few features

补答 (b) 估 1/1。能说明候选特征多、只激活少数。可以写成 only a few are active for each input。结合 (a)，订正后 2/2，保留无提示复测 1.5/2。

- [x] 补答 (b)。
- [x] 无提示回测 Q16，见下方第 9 项。
- [x] 换数回测 Q10，见第 10 项。

## 09 · Q16 无提示复测

01:10 · ChatGPT（OpenAI Codex）记录。官方样卷 Q16，信心未报。

> AE is fixed latent features. The VAE is mean and variance, and it samling the features, the KL is a probability distribution.

无提示估 1/2。按表达意图给第一点 1 分，已提及固定表示、均值、方差和采样。更准确地说，VAE 编码器给出均值和方差，从相应分布采样 z 交给解码器。第二点 0 分，误把 KL 当作概率分布。KL 散度衡量两个分布的差异。损失中的 KL 项鼓励编码器给出的分布接近先验。与[上次提示后的补答](#05--q16-两次补答对照)分开记录。

看过简短范句后学生回复「ok I remember」，尚未独立复述。

- [x] 间隔后复测 Q16，见第 12 项。

## 10 · Q10 换数独立复测

03:10 · ChatGPT（OpenAI Codex）记录。自编变式，仿射层 64 个输入、8 个输出，包含偏置。未给公式，信心未报。

> 512
>
> 8
>
> 520

独立作答 2/2。按样卷 Q10 评分，64 × 8 = 512 个权重得 1 分，8 个偏置得 1 分，合计 520 正确。[上次提示后补答](#06--q10-全连接层参数计数)与本次分开记录。

## 11 · Q11 两个线性层为什么能合并

03:14 · ChatGPT（OpenAI Codex）记录。样卷 Q11 无提示回测，学生请求讲解，信心未报。

> 不知道诶，你来教我吧

本轮无提示 0/2，讲解后待复测。先乘 2 再乘 3，对任何输入都等于直接乘 6。题中偏置为零，层间没有非线性函数。矩阵乘法可以改变分组，顺序保持不变。

$$y=(xW_1)W_2=x(W_1W_2)=xW, \qquad W=W_1W_2.$$

Since $W_1W_2$ is a single matrix, the two layers are equivalent to one linear layer.

两个权重矩阵的乘积仍是一个矩阵，所以一层就能实现同一个映射。

03:21 · 讲解后自编追问。三个线性层之间都没有激活函数，能否合并？信心未报。

> 当然可以，中间没有激活函数，才可以合成一个线性层

本题判断正确。更准确地说，没有非线性激活就可以合并。零偏置时令 $W=W_1W_2W_3$，则 $y=xW$。这次只问能否合并，未重评原题。

- [x] 讲解后判断三层能否合并。
- [x] 已独立用英文说明合并理由，见第 14 项。

## 12 · Q16 采样和 KL 项

03:27 · ChatGPT（OpenAI Codex）记录。间隔后再次口述，提醒使用之前的短句，未提示关键词。信心未报。

> AE is fixed latent feature, and VAE is mean and variance, and it sampling learned the KL close to probability distribution

按表达意图估 1/2。记住了固定编码、均值、方差和采样，需明确抽取的是 z。第二点没有说明先验，也没说清两个分布的关系。训练时从编码器给出的分布采样 z，KL 项鼓励该分布接近先验。

03:30 · 提供三句短答后，请学生填空 “KL keeps the ___ close to the ___.” 信心未报。

> distribution prior

两空正确。提示后已补出 KL 项的作用，保留本轮独立估分 1/2。这里的 distribution 指编码器给出的分布，prior 指先验分布。

- [x] 补出 KL 句子的两个空。
- [x] 间隔后已复测，见第 16 项。

## 13 · Q6 二分类与 sigmoid

03:31 · ChatGPT（OpenAI Codex）记录。官方样卷 Q6 无提示复测。信心未报。

> Because the sigmoid function can convert the output into a probability between 0 and 1.

按答题语意估 2/2。范围 (0, 1) 明确，可得 1 分。结合题干，理解为把分数转换成损失所需的概率，给第 2 分。原答只暗示了损失对概率的要求，严格评分有丢分风险。保留原卷 1/2。

The loss needs a probability, so sigmoid maps the score into (0, 1).

本题的损失函数需要概率，所以用 sigmoid 把分数映射到 (0, 1)。

## 14 · Q11 英文独立复测

03:33 · ChatGPT（OpenAI Codex）记录。给出原式，询问为什么没有非线性激活的两层等价于一层。无解题提示，信心未报。

> Because W1W2 can be combined into a single matrix W

独立复测估 2/2。已说明两个权重矩阵的乘积是单个矩阵。考场可写 $W=W_1W_2$，所以 $y=xW$。[首次未答和讲解后判断](#11--q11-两个线性层为什么能合并)保留。

## 15 · Q14 欠拟合

03:36 · ChatGPT（OpenAI Codex）记录。官方样卷 Q14 无提示复测，信心未报。

> 我理解的欠拟合就是训练数据不够，data不够多
>
> 第二个我不太会

本轮估 0/2。仅凭数据量无法判断欠拟合，第二问未答。欠拟合时模型连训练集里的规律也没学好，常见原因是模型过于简单或训练时间不足。用直线拟合 U 形曲线时，即使训练点很多，直线也无法贴合曲线。训练损失和验证损失通常都高且接近。

The model fails to learn the training patterns. Training and validation losses stay high and close together.

模型没学好训练数据的规律。训练损失和验证损失都居高不下，且彼此接近。

03:39 · 看过范句后英文补答，信心未报。

> The model is too sample, and it not trained long enough.
>
> Both training and validation lossed are so high and close to each other

按语意估 2/2。模型太简单或训练不足得 1 分，两种损失都高且接近得 1 分。保留无提示 0/2。拼写用 simple 和 losses，两种原因可单独出现，用 or 连接。

The model is too simple or has not been trained long enough. Training and validation losses are both high and close together.

模型太简单或训练时间不足。训练损失与验证损失都高且接近。

- [x] 用英文补答两个得分点。
- [x] 间隔后无提示复测 Q14 变式，见第 17 项。

## 16 · Q16 是否要写 KL

03:44 · ChatGPT（OpenAI Codex）记录。间隔后无关键词提示回测，信心未报。

> AE gives a fixed latent vector.
> VAE samples Z using mean and variance.
>
> 这种是不是不用写KL，还是要写？

现有两句按官方样卷估 1/2。已独立写出固定向量、均值、方差和采样。学生主动问到 KL，尚未写它的作用。另 1 分考查损失项如何使编码器给出的分布接近先验。无需展开 KL 公式。

The KL term encourages the latent distribution to stay close to the prior.

KL 项鼓励编码器给出的潜在分布接近先验。
03:45 · 说明评分点并给出范句后，学生补答如下，信心未报。

> KL let the distribution close to prior

按语意给 KL 项 1/1。结合前两句，补答后估 2/2，保留原先独立作答的 1/2。英文可写 “The KL term keeps the distribution close to the prior.”

- [x] 已独立写全两个得分点，见第 19 项。

## 17 · Q14 欠拟合独立复测

03:48 · ChatGPT（OpenAI Codex）记录。自编变式，要求给出欠拟合的一个原因，并描述训练与验证损失。信心未报。

> (a)The model is too sample and it trained not long enough
>
> (b)When it underfitting, the traning and validation losses be so high and close to each other

按语意估 2/2。第一问只需一个原因，训练时间不足可得 1 分。第二问两种损失都高且接近得 1 分。拼写注意 simple（简单的）、sample（样本）和 training。保留[最初的回答及订正](#15--q14-欠拟合)。

(a) The model is too simple. 模型太简单。

(b) Training and validation losses are both high and close together. 训练损失和验证损失都高且接近。

## 18 · Q8 深层网络的特征组合与效率

03:53 · ChatGPT（OpenAI Codex）记录。样卷 Q8 无提示口述，信心未报。

> 我感觉可能是更可以处理细节数据？

若只写这句话，按样卷估 0/2。想到细节是起点，还要解释如何逐层组合特征，以及相比单个宽隐藏层可以如何节省神经元。以识别人脸为例，前层提取边缘，后层把边缘组合成眼睛、鼻子等特征，再组合成脸。中间特征可以复用。

Deeper layers combine simple features into complex ones. This can require fewer neurons than a single wide hidden layer.

深层把简单特征组合成复杂特征。表示同样的复杂规律时，所需神经元可能比单个宽隐藏层更少。

03:57 · 看过范句后补答，信心未报。

> deep layers combine simple features into complex features
>
> It can improve its effiency, which compared with one wide layer

参照样卷按语意估 2/2。第一句明确说明组合特征，第二句提到和一个宽层相比的效率。英文比较句不完整，有丢分风险。efficiency 表示效率，直接写 fewer neurons 更具体。

A deep network can use fewer neurons than a single wide hidden layer.

深层网络可以用比单个宽隐藏层更少的神经元表示同样的规律。

- [x] 已补答两个得分点。
- [x] 已复测，见第 21 项。

## 19 · Q16 独立写全两个得分点

04:00 · ChatGPT（OpenAI Codex）记录。无提示复测，信心未报。

> AE gives fixed latent features.
>
> VAE sample z using mean and variance.
>
> KL keep the distribution close to prior.

按样卷估 2/2。固定编码、均值、方差与采样得 1 分，KL 项使编码分布接近先验得 1 分。首次在一次无提示作答中同时写出两点。保留[第 16 项的分步补答](#16--q16-是否要写-kl)。

An AE gives a fixed latent vector. A VAE samples z from a distribution with a learned mean and variance. The KL term keeps this distribution close to the prior.

AE 给出固定的潜在向量。VAE 从由编码器预测的均值和方差所确定的分布中采样 z。KL 项鼓励该分布接近先验。

- [x] 已无提示复测 Q17，见第 20 项。

## 20 · Q17 从先验生成新样本

04:01 · ChatGPT（OpenAI Codex）记录。样卷 Q17 无提示复测，信心未报。

> sample z to prior by mean and variance

按意图估 1/2。提到了采样和先验，方向要明确写 from the prior。第二步遗漏了 decoder。训练时从编码器针对输入给出的分布采样，生成全新样本时直接从先验采样，无需编码器预测均值和方差。与[第 1 项的提示后补答](#01--q17-从训练好的-vae-生成样本)分开记录。

Sample z from the prior and pass it through the decoder.

从先验分布中取样得到 z，再送入解码器生成新样本。

04:02 · 已给完整范句后，学生补答如下，信心未报。

> pass it through the decoder

解码这一步正确，得 1/1。it 指采样得到的 z。保留无提示首答估分 1/2。尚未在同一句里完整写出采样来源和解码。

- [x] 补出第二步。
- [x] 填写第一步的采样来源。

04:03 · 给出 “Sample z from the _____ and pass it through the decoder.” 学生填空，信心未报。

> prior

填空正确。两次提示后补答合计 2/2，保留无提示首答估分 1/2。

- [x] 已独立答出完整 Q17，见第 22 项。

## 21 · Q8 间隔复测

04:07 · ChatGPT（OpenAI Codex）记录。无提示复测，信心未报。

> 这个我还真忘了

未给出得分点，本次 0/2。与[第 18 项提示后的英文补答](#18--q8-深层网络的特征组合与效率)分开记录。用边缘、五官、人脸提示逐层组合，复用已有特征可以减少表示同样规律所需的神经元。改用两个词填空，分别检查 combine 和 fewer。

04:11 · 看过两个关键词和填空后，学生先答 combine，随后补出两句。信心未报。

> deep layers combine simple feature into complex features.
>
> This can require fewer neurous than a sigle wide layer.

补答估 2/2。能说明逐层组合特征，也能具体比较神经元数量。保留无提示 0/2。修正复数 features 及拼写 neurons、single。

- [x] 已用 combine 和 fewer 补出两句。
- [x] 已复测 Q8，见第 24 项。

## 22 · Q17 独立复测

04:13 · ChatGPT（OpenAI Codex）记录。未给关键词或填空，信心未报。

> Sample z from the prior and pass it through the decoder.

按官方样卷估 2/2。从先验采样 z 得 1 分，把 z 送入解码器得 1 分。已在一句英文中独立写出两步。保留[第 20 项的无提示首答和分步补答](#20--q17-从先验生成新样本)。

## 23 · Q4 Softmax 间隔复测

04:17 · ChatGPT（OpenAI Codex）记录。要求给出定义和公式。信心未报。

> Turn off the mics convert the number vector into the distribution. And from zero to one

按上下文理解为 softmax 将一组数转换成概率分布，按意图暂估 1/2。考试明确写 probability distribution。各项在 0 和 1 之间，且总和为 1。按样卷，另 1 分给公式，尚未作答。

Softmax converts a vector of scores into a probability distribution.

Softmax 把一组分数转换成概率分布。

04:18 · 追问分子和分母，未提供公式提示，信心未报。

> 分子是e^ai，分母是所有的e^aj相加

公式正确，得 1/1。结合前面的定义，本轮分步作答估 2/2。考试写明 probability distribution。

$$\operatorname{softmax}(a)_i=\frac{e^{a_i}}{\sum_j e^{a_j}}$$

- [x] 正确口述公式。

## 24 · Q8 无提示英文复测

04:21 · ChatGPT（OpenAI Codex）记录。样卷 Q8 换问法，信心未报。

> deeper neural network convert the sample features to complex simple, and it can require the fewer neurous than sigle layer

保守估 1/2。第二句已表达相比单层可能需要更少的神经元，考试写清比较对象 a single wide hidden layer。第一句未说清逐层组合特征。simple 表示简单的，sample 表示样本。直接写上一层的特征可以避开这对易混词。

Each layer combines features from the previous layer. A deep network may need fewer neurons than a single wide hidden layer.

每一层组合上一层的特征。深层网络表示同一规律时，可能比单个宽隐藏层需要更少的神经元。

04:24 · 学生希望沿用从简单特征到复杂特征的写法，询问下句是否准确。信心未报。

> deeper neural network convert the sample features to complex simple, and it can require the fewer neurons than single layer

本次为措辞核对，不另计分。neurons 和 single 已拼对。用 combines 表达组合，简单写 simple，样本写 sample。比较数量时用 fewer neurons，比较对象写 a single wide hidden layer。

A deep neural network combines simple features into complex features. It can require fewer neurons than a single wide hidden layer.

深度神经网络把简单特征组合成复杂特征。表示同样的规律时，它可能比只有一个宽隐藏层的网络需要更少的神经元。

- [x] 已按原句式复测，见第 27 项。

## 25 · Q18 宽度与稀疏性

04:26 · ChatGPT（OpenAI Codex）记录。学生看过 SAE 的解释后概括如下。本次为概念确认，未单独评分，信心未报。

> 那就是两个点，宽隐藏层，且激活值为0

要补充“为什么宽”和“大多数”。题中宽隐藏层提供大量候选特征。对每个输入，L1 惩罚鼓励大多数隐藏单元的激活值为零，只有少数特征活跃。不同输入可用不同的特征组合。

The wide hidden layer provides many candidate features. The L1 penalty encourages most hidden activations to be zero.

宽层提供许多候选特征，L1 惩罚鼓励大多数隐藏层激活值为零。

## 26 · Q19 卷积和最大池化

04:31 · ChatGPT（OpenAI Codex）记录。自编变式，未给公式。输入 32 × 32，卷积核 5 × 5，步长 1，填充 1。随后做 2 × 2 最大池化，步长 2，默认不填充。信心未报。

> (a) After convolution = 30
>
> (b) After max pooling = 25

把学生的数值按正方形边长理解，参照样卷 Q19 每问 1 分，估 1/2。卷积后 30 × 30。池化沿宽和高各分成 15 组，每个不重叠的 2 × 2 区块输出一个最大值，所以结果是 15 × 15。答 spatial dimensions 时写完整的高和宽。

04:33 · 学生说明上一题「哦，是我算错了，马虎了」。讲解后单独复测 46 × 46 输入，2 × 2 最大池化，步长 2，无填充。信心未报。

> 23

边长正确，单项复测 1/1。完整尺寸为 23 × 23。上一题的 1/2 保留。

- [x] 换尺寸单独复测池化。

## 27 · Q8 按原句式复测

04:40 · ChatGPT（OpenAI Codex）记录。学生自行回到 Q8，未给关键词提示，信心未报。

> deep neural networks combine simple features to complex simple, and it requires the fewer neurons than single layer.

按语意估 2/2。已明确提到组合简单特征，也与单层比较了神经元数量。原句仍有失分风险。前后均用 features，写成 combine simple features into complex features。比较时用 can 或 may，明确是一个宽隐藏层，避免断言所有深层网络用的神经元都更少。

Deep networks combine simple features into complex features. They can use fewer neurons than a network with one wide hidden layer.

深层网络把简单特征组合成复杂特征。表示同样的规律时，它们可能比只有一个宽隐藏层的网络需要更少的神经元。

- [x] 已独立写清 complex features 和 a single wide layer。

06:08 · ChatGPT（OpenAI Codex）记录。样卷 Q8 无提示间隔复测，信心未报。

> deep neural networks combine simple features into complex features, and it can require fewer neurons than a single wide layer.

按样卷估 2/2。简单特征组合成复杂特征得 1 分，与单个宽层相比可能用更少的神经元得 1 分。networks 为复数，后面用 they。补上 hidden 使比较更明确。

Deep neural networks combine simple features into complex features. They can require fewer neurons than a network with a single wide hidden layer.

深层神经网络把简单特征组合成复杂特征。表示同一函数时，它们可能比只有一个宽隐藏层的网络需要更少的神经元。

07:45 · ChatGPT（OpenAI Codex）记录。学生提问，结合前文按 Q8 回顾，不另计分，保留 06:08 独立复测成绩。

> neural network:
>
> 那两点是啥来着

记忆提示为 combine features 和 fewer neurons。写第二点时保留 can，并写清与单个宽隐藏层的比较。

## 28 · Q2 学习率过小和过大

04:56 · ChatGPT（OpenAI Codex）记录。官方样卷短题 Q2 无提示复测，信心未报。

> (a)When the learning rate is stable, it is small
>
> (b)When the learning rate is diverse and separate, it is too large

本次估 0/2，保留原卷 1/2。题干给出学习率的大小，要求解释对训练的影响。稳定本身不能说明学习率过小。diverse 表示多样的，diverge 表示发散。注意发散的主语是 loss。

(a) Steps are tiny, so training is slow. 步子太小，训练进展缓慢。

(b) Updates may overshoot the minimum, so the loss may oscillate or diverge. 更新可能跨过最低点，导致损失振荡或发散。

04:58 · 看过短句后补答，信心未报。

> oscillate and diverse
>
> small: converges is slowly

小学习率一问已说出收敛慢，按语意 1/1。大步长一问答出了振荡，但缺主语，误用 diverse，第二分有风险。保留无提示 0/2。可写 Training converges slowly. The loss may oscillate or diverge. 收敛与发散的英文分别是 converge 与 diverge。

- [x] 已补答两问。
- [x] 已回测大步长时损失的表现，见第 33 项。

## 29 · Q5 Softmax 排列顺序

05:00 · ChatGPT（OpenAI Codex）记录。将样卷 logits 换成 (0, 1, 1)，要求三位有效数字。提醒注意顺序，未提供公式或算式。信心未报。

> 0.155，0.422，0.422

数字和顺序正确。结合[第 23 项已口述的公式](#23--q4-softmax-间隔复测)，练习合计估 2/2，保留原卷 1/2。样卷方法和数值各 1 分，本条单独只写了数值。考场建议写 (1, e, e)/(1 + 2e) ≈ (0.155, 0.422, 0.422)。三项四舍五入后合计 0.999 正常。

## 30 · Q9 Sigmoid 的两端极限与纵轴交点

05:03 · ChatGPT（OpenAI Codex）记录。将样卷画图题改为口答，依次问 x 趋于负无穷、等于零和趋于正无穷时的函数值或极限。信心未报。

> 1. 0
> 2. 0.5
> 3. 1

三项全对。原卷 S 形正确，失分的两端极限和纵轴交点本次均答对。考场画递增的 S 形曲线，经过 (0, 0.5)，左右两端分别趋近 y = 0 和 y = 1。本轮未要求重新画图，保留原卷 1/2。

## 31 · Q12 ReLU 分段函数复测

05:05 · ChatGPT（OpenAI Codex）记录。自编变式 ReLU(3x − 2)，依次问折点横坐标、左段和右段。信心未报。

> 1. 2/3
> 2. 0
> 3. 3x-2

三项均正确。分段函数按样卷得分点计 1/1。x < 2/3 时取 0，x ≥ 2/3 时取 3x − 2。图像另占 1 分，本次口答未评图。作图时左段沿横轴画到 (2/3, 0)，从该点向右画经过 (1, 1) 的射线，斜率为 3。保留原卷 1/2。

## 32 · Q13 Epoch 和参数更新次数

05:07 · ChatGPT（OpenAI Codex）记录。自编变式，训练集 12,000 个样本，minibatch 大小为 80。未提示定义或公式，信心未报。

> (a) An epoch is one pass through the whole training data. (b) 12000/80=150 updates

无提示复测 2/2。完整遍历训练集一次，定义 1 分。每个 minibatch 更新一次，12,000 ÷ 80 = 150，计算 1 分。原卷 1/2 保留。

本轮五题已答。Q5 换序正确，Q9 两端极限及纵轴交点正确，Q12 折点及分段正确，Q13 两项正确。Q9、Q12 未重画图，不合计整轮卷面成绩。Q2 仍需无提示回测。

## 33 · Q2 学习率过大

05:09 · ChatGPT（OpenAI Codex）记录。间隔后单问学习率过大的后果，未给关键词，信心未报。

> the loss may oscillate and deverge

按语意估 1/1。主语 loss 正确，想起了振荡和发散。发散拼作 diverge，两种可能用 or 连接更准确。仅评本问。

The loss may oscillate or diverge.

损失可能振荡或发散。

- [x] 已复测学习率过小的后果，见第 34 项。

## 34 · Q2 学习率过小

05:10 · ChatGPT（OpenAI Codex）记录。单问学习率过小的后果，信心未报。

> the loss may slowly

> 这里如果用了decent可以吗

想起了速度慢，漏了说明损失如何变化的动词，按原句暂不计分。may 后用动词原形 decrease。decent 是形容词，表示还不错的。gradient descent 里的 descent 是名词。动词 descend 表示下降，描述损失常用 decrease。

The loss may decrease slowly. 损失可能下降得很慢。

更短的答法是 Training is slow. 训练进展缓慢。

05:11 · 看过范句后，学生决定两句都用 The loss 开头。信心未报。

> 确实，那就都用the loss
>
> 一个是the loss decrease slowly
>
> 另一个是the loss may oscillate and diverge

按语意补答估 2/2，保留无提示成绩。选用相同句型便于记忆。没有 may 时主语 loss 搭配 decreases，有 may 时用 decrease。两种可能用 or 连接。

- Too small — The loss may decrease slowly. 损失可能下降缓慢。
- Too large — The loss may oscillate or diverge. 损失可能振荡或发散。

- [ ] 间隔后再独立复述两句。

## 35 · Q3 线性回归的特征向量

05:13 · ChatGPT（OpenAI Codex）记录。样卷 Q3 无提示复测，信心未报。

> because the sinx and cosx is linear in the paremeters.

按意图估 1/2。想起 linear in the parameters，但主语应为 the model，参数是 a、b、c。未给出完整特征向量。把 a 写成 a × 1，按顺序读出三个参数分别乘的量。

Use the features (1, sin x, cos x). The model is linear in the parameters a, b and c.

用 1、sin x、cos x 作特征，模型对参数 a、b、c 是线性的。

05:15 · 讲解后换为 y = a + bx + cx²，只问特征向量。学生还给出了参数线性的理由，信心未报。

> The feature vector is (1, x, x2)
>
> The model is linear in the parameters a,b,c

按题干将 x2 读作 x²。特征向量和参数线性各对一项，参照样卷 Q3 的两个得分点，变式估 2/2。手写时将 2 写成上标。保留原题复测 1/2。

- [x] 换为二次多项式后写出完整特征向量。
- [ ] 稍后再独立复测三角函数题。

## 36 · Q21 卷积层参数较少的原因

05:22 · ChatGPT（OpenAI Codex）记录。间隔复测，未给出关键词。信心未报。

> yes, I remeber it.
>
> Because it share weight and local patch

按语意估 2/2。权重共享、局部连接各 1 分。原句可能让人误解为共享图像块，考场要说清共享的对象是权重，每个输出只依赖一小块输入。保留样卷首答 0/2。

Weights are shared across positions, and each output uses only a local patch.

不同位置共享权重，每个输出只用一小块输入。

## 37 · Q22 查字典与注意力

05:25 · ChatGPT（OpenAI Codex）记录。按样卷题干用字典类比，未给提示词，信心未报。

> Q: Search word you look for
>
> K: Compare the word you need to find
>
> V: The information from the word

按样卷三项全对得 2 分、两项正确得 1 分，保守估 1/2。Q 说明想查什么，V 说明取回的内容。K 提到比较，尚未说明各词条的键与查询匹配，从而决定注意力权重。

Each key is compared with the query to determine attention weights.

把每个键与查询进行比较，用匹配结果计算注意力权重。字典中的词条名相当于键，释义相当于值。

05:26 · 看过范句后单独补答 Key 的作用，信心未报。

> compared with query to determine the attention weight

已说清与查询比较以确定注意力权重。结合前面的 Q 和 V，补答后估 2/2，保留本轮首答 1/2。考场可写完整句。

Each key is compared with the query to determine its attention weight.

每个键都与查询进行比较，用来确定对应的注意力权重。

- [x] 已补答 Key 的作用。
- [ ] 间隔后独立复述 Q、K、V 三者的作用。

## 38 · Q23 自注意力和交叉注意力

05:32 · ChatGPT（OpenAI Codex）记录。间隔复测，题后提醒从 Q、K、V 的来源回答，未给出分组。信心未报。

> 我记得是，Q K V all from the same sequence. In the cross-attention, the Q from the sequence, but the K and V from another sequence.

按样卷估 2/2。自注意力中三者来自同一序列，交叉注意力中 Q 来自一个序列、K 和 V 来自另一个序列，各得 1 分。两种来源均正确，保留原卷 0/2。

In self-attention, Q, K and V all come from the same sequence.
In cross-attention, Q comes from one sequence, while K and V come from another.

Q 单独作主语用 comes from，并列主语用 come from。

## 39 · Q24 因果掩码

05:36 · ChatGPT（OpenAI Codex）记录。样卷 Q24 间隔复测，未给提示词，信心未报。

> causal mask can hidden the feature, and causal mask can prevent the model to get the information leakage, and prevent model read next token during training

保守估 1/2。已说明防止训练时读取下一个词造成信息泄露。定义中的 feature 表示特征，需写 future tokens，覆盖当前位置之后的所有词。对每一行，先把未来位置的分数设为负无穷，再做 softmax，这些位置的权重就为零。原卷 0/2 保留。

A causal mask sets attention scores for future tokens to −∞ before softmax. This prevents the model from copying the next token during training.

因果掩码在 softmax 前将未来位置的注意力分数设为负无穷，防止模型训练时直接照抄下一个词。

05:39 · 看过范句后，学生补全 “A causal mask sets the scores of ______ tokens to ______.” 信心未报。

> future -∞

两空正确。结合之前对信息泄露的解释，补答后估 2/2。保留本轮无提示 1/2 和原卷 0/2。未来位置的分数在 softmax 前设为负无穷，转换后的权重为零。

- [x] 提示后补出掩码的定义。
- [x] 间隔后独立复述定义和目的。

05:57 · ChatGPT（OpenAI Codex）记录。Q24 再次间隔复测，无提示，信心未报。

> A causal mask sets the scores of future token to -∞
> and causal mask can prevent the information leakage during training

本次独立复测估 2/2。定义和目的各 1 分。已说明屏蔽未来位置并防止训练时的信息泄露。保留原卷、首次复测及提示后补答记录。用复数 future tokens，并说明模型看不到要预测的下一个词，表达更准确。

A causal mask sets the attention scores of future tokens to −∞ before softmax. It prevents information leakage by blocking access to the next token during training.

因果掩码在 softmax 前把所有未来位置的注意力分数设为负无穷。这样模型在训练时看不到要预测的下一个词，避免了信息泄露。

## 40 · Q25 多头注意力

05:41 · ChatGPT（OpenAI Codex）记录。样卷 Q25 间隔复测，信心未报。

> 你说答案吧，我忘了这一题了

本轮未答，独立复测按 0/2 记。已提供范句，尚未独立复述。样卷的两个得分点是多个头如何计算和多个头有什么好处。

Several heads run in parallel, each with its own Q, K and V matrices. Their outputs are concatenated and projected. Different heads can capture different relationships at once.

多个注意力头并行计算，每个头有自己的 Q、K、V 投影矩阵。将各头的输出拼接后再投影。不同的头可以同时捕捉不同的关系。

05:55 · ChatGPT（OpenAI Codex）记录。隔题后无提示复测，信心未报。

> 1. multi-head attention runs uses multiple heads parallel
> 2. multi-head allowed model capture different relationship at the same time

本次练习估 1.5/2，保留 05:41 未答记录。能独立说出并行计算和同时捕捉不同关系。第一问尚缺每个头独立的 Q、K、V 投影矩阵，以及输出拼接后再投影。第二问的理由完整。样卷按两问各 1 分标注，半分为练习估计。英语用 run in parallel 和 allow the model to capture different relationships。

- [x] 隔题后已独立回答 Q25。
- [ ] 下次复述时补齐各头的投影和输出合并方式。

## 41 · Q7 变式 二元交叉熵

05:44 · ChatGPT（OpenAI Codex）记录。自编变式，给定正类概率 0.8，分别求真实标签为正、负时的损失。信心未报。

> 我忘了咋做了

无提示时未答，按 0/2 记。已讲解两种标签的取值，补答和独立复测待做。

Use the probability assigned to the true class. For a positive label, the loss is −ln(0.8) ≈ 0.223. For a negative label, the loss is −ln(1 − 0.8) ≈ 1.609.

先看真实标签，再取模型给这个类别的概率，最后取负自然对数。正类用 0.8，负类用 0.2。模型给真实类别的概率越小，损失越大。

05:45 · 讲后练习。正类概率换成 0.7，依次填 Positive 和 Negative 的 −ln 括号。信心未报。

首次填写

> 0.2
> 0.8

提醒题目已换数且顺序颠倒后，学生改答

> 0.3
> 0.7

两次均为 0/2 空正确。改答时已算出互补概率，仍将类别对应顺序写反。保留原变式得分，练习不另计入样卷总分。

The model assigns 0.7 to the positive class and 1 − 0.7 = 0.3 to the negative class.

正类概率已给出，故 (a) 填 0.7，(b) 填 0.3。先标出题目给的是哪一类，再取真实类别对应的概率。

05:46 · 讲后单空练习。正类概率 0.6，真实标签为 Negative，求 −ln 括号内的数。信心未报。

> 0.4

答对 1/1 空。原变式独立得分保留，未要求计算对数。

The probability of the negative class is 1 − 0.6 = 0.4, so the loss is −ln(0.4) ≈ 0.916.

负类概率为 0.4，对应损失约为 0.916。

- [x] 讲解后正确选择负类概率。
- [x] 隔题独立写出两种标签的损失表达式。
- [ ] 下次若要求三位小数，独立算出并写下数值。

05:58 · ChatGPT（OpenAI Codex）记录。Q7 自编变式间隔复测，正类概率 0.75，要求三位小数。无提示，信心未报。

> -ln0.75
> -ln0.25

独立列式 2/2 项正确，正负类别对应正确。未写三位小数，数值由助教补算。保留之前各次记录。

Positive label, −ln(0.75) ≈ 0.288. Negative label, −ln(0.25) ≈ 1.386.

正类损失约为 0.288，负类损失约为 1.386。给真实类别的概率越高，损失越小。

## 42 · Q16 复测与 Q18 主动回顾

06:23 · ChatGPT（OpenAI Codex）记录。Q16 无提示间隔复测，学生主动补充 SAE，信心未报。

> AE uses the fixed latent features
>
> VAE samples z by mean and variance
>
> KL keep the disctribution close to prior
>
> SAE（这个你没说，但我一起说了，一起记）: L1 penalty ,SAE has a wide layer to choose fetures, and it is sparse activations

**Q16 估 2/2。** 已写出固定编码与分布采样的区别，并说明 KL 项的作用。用 from a distribution 写清采样来源，注意 distribution 的拼写和 The KL term keeps 的主谓一致。

An AE gives a fixed latent vector for each input. A VAE samples z from a distribution whose mean and variance the encoder predicts. The KL term keeps this distribution close to the prior.

同一个输入经普通 AE 编码后得到固定的潜在向量。VAE 编码器预测均值和方差，从对应分布中采样 z。KL 项鼓励该分布接近先验。

**Q18 主动回顾，不另计分。** 已记起 L1、宽层和稀疏激活。需把 L1 与隐藏层激活值联系起来，并说明宽层提供的候选特征多。题中的宽度是设计选择。

A wide hidden layer provides many candidate features. The L1 penalty encourages most hidden activations to be zero for each input.

宽隐藏层提供许多候选特征。对每个输入，L1 惩罚鼓励大多数隐藏单元的激活值为零，只有少数特征活跃。

- [x] 已单独复测 Q18，见[第 44 项](#44--q18-稀疏自编码器)。

## 43 · Q17 生成新样本的间隔复测

06:25 · ChatGPT（OpenAI Codex）记录。无提示复测，信心未报。

> 这个我忘了

本轮未答，按 0/2 记。保留[第 22 项](#22--q17-独立复测)之前独立答对的 2/2。已给范句，待补答。

Sample z from the prior and pass it through the decoder.

从先验分布中采样 z 得 1 分，将 z 送入解码器生成新数据得 1 分。生成全新样本时没有给定输入，直接从先验取样即可。

06:27 · ChatGPT（OpenAI Codex）记录。看过范句后补全 “Sample z from the ______ and pass it through the ______.” 信心未报。

> prior decoder

两个空均正确，提示后 2/2 空。保留本轮无提示 0/2 和之前独立复测 2/2。

- [x] 提示后填对 prior 和 decoder。
- [ ] 隔几题独立复述生成新样本的两个步骤。

## 44 · Q18 稀疏自编码器

06:29 · ChatGPT（OpenAI Codex）记录。Q18 分两问复测，信心未报。

> 我忘了诶

本次未答，按 0/2 记。保留第 42 项的主动回顾。举例解释宽度与稀疏性后，学生追问模型与惩罚项的区别。

> L1是惩罚，那SAE是啥

SAE stands for sparse autoencoder. It reconstructs each input using only a few active features.

SAE 是稀疏自编码器。它用少数活跃特征重建每个输入。本题在训练损失中加入针对隐藏层激活值的 L1 惩罚。

(a) The L1 penalty encourages most hidden activations to be zero.

L1 惩罚鼓励大多数隐藏单元的激活值为零。

(b) A wide hidden layer provides many candidate features.

宽隐藏层提供大量候选特征。可选的多，每次用的少。每个输入激活的特征和数量都可以不同。

- [ ] 先确认 SAE、L1 和隐藏层宽度各自的作用，再隔题独立复述 Q18。

06:31 · ChatGPT（OpenAI Codex）整理。学生询问样卷中涉及 SAE 的题目和答案。本次为讲解，未评分。

> SAE有题吗，那道题答案是啥

[官方样卷](https://github.com/semtm0051/2026_27/blob/main/exams/2026_sample_semtm0051.pdf)第 2 页 Q18 必答，参考上面两句。第 5 页 Section B Q3(d) 是选做 Q3 中的 2 分，考特征和可解释性。[参考答案](https://github.com/semtm0051/2026_27/blob/main/exams/2026_sample_semtm0051_ans.pdf)见第 4 和第 8 页。

A feature is a hidden unit of the SAE that activates for only a few inputs. To test interpretability, check whether the texts that activate it most strongly share a common theme.

一个特征对应 SAE 中只对少数输入激活的隐藏单元。查看让它激活最强的文本，检查它们是否有共同主题，例如是否都在讨论足球。

- [ ] 若选做 Q3，独立复述 Q3(d) 的特征定义和一种检查方法。

## 45 · Q19 池化公式中的加一

06:40 · ChatGPT（OpenAI Codex）记录。自编变式。输入 36 × 36，卷积核 5 × 5，步长 1，填充 1。随后做 2 × 2 最大池化，步长 2，无填充。未给公式，提醒注意第二问的输入尺寸，信心未报。

> 34
>
> 18

将两个数视为边长，参照样卷估 1/2。卷积结果正确，池化边长应为 17。学生追问如下。

> 等会，第二问不+1吗

After convolution the spatial dimensions are 34 × 34. After max pooling they are 17 × 17.

完整公式有 +1。池化输入是卷积输出，边长为 34。先减窗口宽度 2，除以步长 2，得到 16 次移动。加上最开始的一个窗口，共 17 个位置。无填充且窗口大小与步长同为 2 时，⌊(N − 2)/2⌋ + 1 = ⌊N/2⌋，简式已计入首个窗口。

学生继续追问填充参数。

> 等会，为啥34-2，那P呢

卷积和池化分别确定填充。本题只有卷积使用 P = 1，池化未指定填充，按 P = 0 计算。池化的输入尺寸取自卷积输出。

06:42 · ChatGPT（OpenAI Codex）记录。讲解后换数练习，输入 40 × 40，其余参数不变。信心未报。

> 38
>
> 19

两项边长均正确，按样卷结果估 2/2，保留上一题 1/2。学生未写过程或完整高宽，以下由助教补充。

The spatial dimensions are 38 × 38 after convolution and 19 × 19 after max pooling.

卷积边长 (40 + 2 × 1 − 5) / 1 + 1 = 38。池化边长 (38 + 2 × 0 − 2) / 2 + 1 = 19。

- [x] 换尺寸后两个边长均正确。
- [ ] 下次练习写全计算步骤和高 × 宽。

## 46 · Q7 给定负类概率

06:47 · ChatGPT（OpenAI Codex）记录。自编变式，给定负类概率 0.7，依次求真实标签为正、负时的交叉熵损失。提示读清题目中指定的类别，信心未报。

> (a)0.3
>
> (b)0.7

两项真实类别的概率均选对，未写负自然对数或损失值。按每问求损失的要求，保守估 0/2。以下由助教补算。

(a) Positive label. L = −ln(0.3) ≈ 1.204.

(b) Negative label. L = −ln(0.7) ≈ 0.357.

题目给出的是负类概率。先找真实标签对应的概率，再取负自然对数。给真实类别的概率越高，损失越小。

- [ ] 隔题再测完整计算，检查是否能从概率算到损失。

## 47 · Q3(a) VAE 中的 KL 项

06:48 · ChatGPT（OpenAI Codex）记录。学生提问，已讲未测，不计分。

> 去掉KL会咋样？KL的作用是啥

[官方样卷参考答案第 7 页](https://github.com/semtm0051/2026_27/blob/main/exams/2026_sample_semtm0051_ans.pdf#page=7)的 Section B Q3(a) 共 3 分。以下三点各 1 分。

1. The reconstruction term rewards accurate reconstruction of the input.
   重建项鼓励解码器还原输入。
2. The KL term encourages the encoder’s distribution to stay close to the prior.
   KL 项惩罚编码器给出的分布 q(z|x) 偏离先验 p(z)。
3. Without KL, gaps may form in the latent space, so samples from the prior may decode poorly.
   去掉 KL 后，编码器可能使标准差趋近于零，把不同输入的编码分得很远。即便重建良好，从先验采样也可能落到解码器很少见过的区域，导致生成质量下降。

- [ ] 结合 Q17 独立解释为何重建良好仍可能生成很差。
