# SEMTM0051 · 自编模拟卷 D 和 E 批改参考

ChatGPT（OpenAI Codex）整理。下列评分点只用于本次自编练习。交卷后仅展开已交的卷别，未交卷请返回[打印版](SEMTM0051-D-E-Print.pdf)。

<details>
<summary>Mock D · 交卷后展开评分细则</summary>

**For use after submission.** Independent mock and marking guide by ChatGPT (OpenAI Codex). Mark the submitted work first. Keep corrections and later attempts separate.

**交卷后使用。** ChatGPT（OpenAI Codex）自编卷及批改参考。保留首答，另记提示、订正和复测。信心未报时留空。

- Section A contributes 25 × 2 = 50. Mark all three Section B questions out of 10 and count the best two for 20. Each blank earns zero. Record A /50, B /20 and the total /70.
- 25 道短题全部计分。长题三选二，若全做取最高两题。所有空白均按错题记录，每题零分，未计入总分的第三题不重复扣分。
- Each bracketed value is a separate marking point. Accept mathematically equivalent wording, notation and diagrams. Keep working precision until the final answer. A misplaced class label or a rounding error loses only the affected result mark.
- 方括号内各为独立给分点。接受等价表述、记号和图示。中途保留精度，类别顺序或舍入错误只扣相关结果分。
- Carry an earlier numerical error forward if the later method is correct and still tests the intended skill. For example, award the pooling mark on a consistent convolution size and the chain-rule marks on a consistent forward pass. Do not award an unshown explanation or count an earlier error twice.
- 前面数值出错，后续方法正确且仍考查相同技能时，按学生自己的数值继续给分。卷积尺寸错仍可得池化分，前向计算错仍可得链式法则分。漏写的理由不给分，同一错误不重复扣。
- The revision targets are 42/70 (60%) and 49/70 (70%). Below 42, identify recoverable marks. At 42–48, check partial answers and the weaker counted long question. At 49 or above, prioritise confident errors and new variants. These are practice targets only.
- 复习目标为 42 分和 49 分。低于 42 分先找能补回的得分点，42–48 分优先补只得部分分数的题及较弱的计分长题，49 分及以上优先复测高信心错题和变式。以上仅供训练使用。

## Section A · 50 marks

### Q1 · 2 marks

The least-squares constant is the sample mean [1]. Thus $c=(1+3+4+7+10)/5=5$ [1].

最小二乘的最佳常数为样本均值 [1]，即 25 ÷ 5 = 5 [1]。

### Q2 · 2 marks

In A, a very small learning rate makes each step tiny, so convergence is slow [1]. In B, an excessive rate makes the updates overshoot the minimum repeatedly and the loss can diverge [1].

A 的学习率太小，更新幅度小，收敛慢 [1]。B 的学习率过大，更新反复越过最低点，损失可能发散 [1]。

### Q3 · 2 marks

A design row is $(1,t,t^3)$ [1]. The prediction is linear in the fitted coefficients $(a,b,c)$ even though it is cubic in $t$ [1].

设计矩阵的一行为 $(1,t,t^3)$ [1]。模型对 $t$ 是三次的，对待估系数 $(a,b,c)$ 仍是线性的 [1]。

### Q4 · 2 marks

For logits $a$, $p_i=e^{a_i}/\sum_j e^{a_j}$ [1]. Every probability is non-negative and the probabilities sum to one [1].

每个分数取指数后除以所有指数之和 [1]，得到各项非负且总和为 1 的概率分布 [1]。

### Q5 · 2 marks

Normalise $(1,e^2,e^2)$ by $1+2e^2$ [1]. In A, B, C order the probabilities are **(0.0634, 0.468, 0.468)** to three significant figures [1].

分母为 $1+2e^2$ [1]，按 A、B、C 原顺序保留三位有效数字得 **(0.0634, 0.468, 0.468)** [1]。舍入后总和略小于 1 可接受。

### Q6 · 2 marks

A negative score cannot be a probability and $\ln(-2.4)$ is undefined over the reals [1]. Sigmoid maps every finite real score into $(0,1)$, here giving about 0.0832 [1]. No numerical evaluation is required.

负分数不能直接作为概率，且负数没有实数对数 [1]。Sigmoid 将实数分数映射到 $(0,1)$ [1]。本题不要求算出数值。

### Q7 · 2 marks

For $y=0$, $-\ln(1-0.8)=1.609$ [1]. For $y=1$, $-\ln(0.8)=0.223$ [1].

负类取真实类别概率 0.2，损失为 1.609 [1]。正类取概率 0.8，损失为 0.223 [1]。

### Q8 · 2 marks

Successive nonlinear layers compose simple features such as edges into corners and then shapes [1]. Reusing intermediate features can represent some complex functions with fewer units or parameters than one wide hidden layer [1].

层层组合低级特征，从边缘到角点再到形状 [1]。复用中间特征，表达某些复杂函数时可减少单元或参数数量 [1]。

### Q9 · 2 marks

Draw a smooth increasing S-curve through $(0,0.5)$ [1]. Label its horizontal asymptotes $y=0$ on the left and $y=1$ on the right [1].

画平滑上升的 S 形曲线并标出 $(0,0.5)$ [1]，左端趋近 0，右端趋近 1 [1]。

### Q10 · 2 marks

There are $24\times7=168$ weights [1]. Seven output biases give $168+7=175$ trainable parameters [1].

权重为 24 × 7 = 168 个 [1]。7 个输出各配 1 个偏置，总参数为 175 个 [1]。

### Q11 · 2 marks

Set $W=AB$. Then $y=(xA)B=xW$ [1]. The composition remains linear, so stacking such layers alone cannot express a nonlinear mapping [1].

令 $W=AB$，则 $y=xW$ [1]。整体仍是线性映射，单靠堆叠这类层不能表达非线性关系 [1]。

### Q12 · 2 marks

The activation is $0$ for $x<2$ and $3x-6$ for $x\ge 2$ [1]. Sketch the horizontal ray at zero up to $(2,0)$, then a rising ray of slope 3, marking the join [1].

$x<2$ 时输出 0，$x\ge 2$ 时输出 $3x-6$ [1]。图中左侧贴着横轴，在 $(2,0)$ 转折后以斜率 3 上升 [1]。两段在等号处可互换归属。

### Q13 · 2 marks

One epoch is a complete pass through the training set [1]. There are $7680/64=120$ minibatches and therefore **120 updates** [1].

一个 epoch 要完整遍历一次训练集 [1]。每批更新一次，合计 120 次 [1]。

### Q14 · 2 marks

This is underfitting [1]. A low-capacity model cannot represent the relevant patterns even in its training data, so both training and validation errors remain high and close [1].

这是欠拟合 [1]。模型容量太小，连训练数据里的结构都学不充分，训练和验证损失都高且接近 [1]。

### Q15 · 2 marks

The target is the original 100-dimensional input itself [1]. The six-dimensional bottleneck forces a compact representation useful for compression or as features for a later task [1].

重构目标是原来的 100 维输入本身 [1]。6 维瓶颈可学习紧凑表示，用于压缩或下游任务 [1]。

### Q16 · 2 marks

The encoder predicts distribution parameters such as a mean and variance, then a latent code is sampled from that distribution [1]. A KL penalty encourages the encoder distribution to stay close to the prior [1].

编码器预测均值、方差等分布参数，再从该分布中采样编码 [1]。KL 惩罚让编码分布靠近先验 [1]。

### Q17 · 2 marks

Draw $z\sim\mathcal N(0,I)$ from the prior [1]. Pass $z$ through the decoder and use its output or sample from the resulting observation distribution [1].

从标准正态先验采样 $z$ [1]。用解码器处理 $z$ 得到新样本，或从其输出分布采样 [1]。

### Q18 · 2 marks

The L1 penalty favours sparse hidden activations, so few units are active per example [1]. A wide layer supplies a large dictionary of candidate features, allowing different examples to use different small subsets [1].

L1 鼓励隐藏激活稀疏，每个样本只有少数单元活跃 [1]。宽隐藏层提供大量候选特征，各样本可选择不同的小子集 [1]。

### Q19 · 2 marks

The convolution side length is $\lfloor(32+2-3)/2\rfloor+1=16$, giving **16 × 16** [1]. Pooling gives $\lfloor(16-2)/2\rfloor+1=8$, hence **8 × 8** [1].

卷积时先把 15.5 向下取整，再加 1，输出 16 × 16 [1]。池化后尺寸为 8 × 8 [1]。仅写元素总数没有给出空间尺寸。

### Q20 · 2 marks

There are $5\times5\times6\times12=1800$ weights [1]. Adding 12 biases gives **1812 parameters** [1].

权重有 1800 个 [1]，每个输出通道一个偏置，共 1812 个参数 [1]。

### Q21 · 2 marks

The same filter weights are shared across spatial positions, so a larger image only increases the number of applications [1]. Each convolutional output uses a local patch, whereas a fully connected output connects to all input coordinates [1].

各位置共享同一组卷积核权重，图像变大只会增加使用次数 [1]。卷积的单个输出只连接局部区域，全连接输出连接全部输入坐标 [1]。

### Q22 · 2 marks

A query describes what is sought. Each key describes a record for matching against the query, and the match determines its attention weight. Values hold the returned content, combined as a weighted sum. Award [2] for all three correct roles, [1] for exactly two, otherwise [0].

Q 表示要找什么。K 与 Q 匹配，匹配程度决定注意力权重。V 是按权重加总取回的内容。三者正确得 2 分，正确两个得 1 分，少于两个得 0 分。

### Q23 · 2 marks

In text self-attention, $Q,K,V$ all come from the text sequence [1]. In word-to-image cross-attention, words provide $Q$ and image features provide both $K$ and $V$ [1].

文本自注意力的 Q、K、V 都来自文本 [1]。词语关注图像时，Q 来自文本，K 和 V 来自图像特征 [1]。

### Q24 · 2 marks

Suppress $S_{ij}$ for every $j>i$, normally by setting these scores to $-\infty$ before softmax [1]. Otherwise the model can read the next token directly during training, leaking the target it must predict [1].

屏蔽全部 $j>i$ 的未来位置，通常在 softmax 前把相应分数设为负无穷 [1]。否则训练时模型可以直接看到待预测的下一个词 [1]。

### Q25 · 2 marks

Each parallel head uses its own query, key and value projections. Concatenate the head outputs and apply an output projection [1]. Even at fixed total width, separate attention patterns can capture distinct relationships simultaneously [1].

各头使用自己的 Q、K、V 投影并行运算，结果拼接后做输出投影 [1]。即使总宽度固定，各头仍可同时关注不同关系 [1]。

## Section B · Best two of three · 20 marks

### Q1 · Backpropagation · 10 marks

#### (a) · 3 marks

$a_1=(1-4,0+2)=(-3,2)$ [1]. Hence $\phi_1=(0,2)$ [1]. The output is $f=0\times3+2\times(-1)=-2$ and $L=(-2-1)^2=9$ [1].

预激活为 $(-3,2)$ [1]，ReLU 后为 $(0,2)$ [1]，输出为 −2，损失为 9 [1]。

#### (b) · 3 marks

$\partial L/\partial f=2(f-y)=-6$ [1]. Each $\partial f/\partial W_{2,i}=\phi_{1,i}$, so $\partial L/\partial W_{2,i}=-6\phi_{1,i}$ [1]. Thus $\nabla_{W_2}L=-6(0,2)^\top=(0,-12)^\top$ [1].

输出梯度为 −6 [1]。链式法则要求将其乘以每个对应的隐藏激活 [1]，得到列向量 $(0,-12)^\top$ [1]。

#### (c) · 2 marks

$\nabla_{\phi_1}L=-6W_2^\top=(-18,6)$ [1]. Apply the ReLU derivative elementwise to obtain $\nabla_{a_1}L=(-18,6)\odot(0,1)=(0,6)$ [1].

先乘输出权重得到 $(-18,6)$ [1]。再逐项乘 ReLU 导数 $(0,1)$ 得到 $(0,6)$ [1]。

#### (d) · 2 marks

The **first column** of $W_1$ remains unchanged [1]. Its unit has negative preactivation, so its ReLU derivative is zero and no gradient reaches the incoming weights [1].

$W_1$ 第一列不变 [1]。对应单元预激活为负，ReLU 导数为零，传回该列权重的梯度为零 [1]。

### Q2 · Causal self-attention · 10 marks

#### (a) · 3 marks

Each entry is the unscaled dot product $S_{ij}=x_i^\top x_j$. Award [1] for each correct row.

$$
S=\begin{pmatrix}4&0&2\\0&1&1\\2&1&2\end{pmatrix}.
$$

直接计算三个向量两两的点积，不缩放，遮罩前每行正确各 1 分。

#### (b) · 2 marks

Suppress $S_{12}, S_{13}, S_{23}$ [1]. Each lies strictly above the diagonal and would expose a future token [1]. A raw score of zero still needs masking.

屏蔽第 1 行第 2、3 列以及第 2 行第 3 列 [1]，以免看到未来词 [1]。原始分数为零也需要屏蔽。

#### (c) · 3 marks

Position 1 returns $o_1=(0.00,2.00)^\top$ [1]. At position 2 the allowed scores are $(0,1)$, so the weights are $(1,e)/(1+e)\approx(0.26894,0.73106)$ [1]. Thus $o_2=0.26894x_1+0.73106x_2\approx(0.73,0.54)^\top$ [1].

第一个位置只能看到自己，输出 $(0.00,2.00)^\top$ [1]。第二行可见分数为 $(0,1)$，权重约为 $(0.26894,0.73106)$ [1]，加权结果为 $(0.73,0.54)^\top$ [1]。

#### (d) · 2 marks

The full score matrix contains $n^2$ query–key pairs, so cost is $\Theta(n^2)$ for fixed dimension [1]. Doubling the sequence length multiplies the score computation by four [1].

固定向量维数时共有 $n^2$ 个配对，计算量随长度平方增长 [1]。长度翻倍，计算量变成四倍 [1]。

### Q3 · Variational and sparse autoencoders · 10 marks

#### (a) · 3 marks

The expected log-likelihood rewards accurate reconstruction [1]. Subtracting KL penalises departures of the encoder distribution from the prior [1]. Without it the encoder can concentrate on regions unlike typical prior samples, so the decoder may receive unfamiliar codes during generation [1].

期望对数似然奖励准确重构 [1]。减去 KL 会惩罚编码分布偏离先验 [1]。去掉这项后，先验采样可能落到解码器训练时很少见过的区域，导致生成质量下降 [1]。

#### (b) · 2 marks

The variance is $0.5^2=0.25$. The divergence is $\tfrac12(2.25+0.25-1-\ln 0.25)=1.443147\ldots\approx1.44$ [1]. It vanishes exactly at $\mu=0,\ \sigma=1$ [1].

方差为 0.25，代入得 KL 约为 1.44 [1]。均值为 0 且标准差为 1 时两分布相同，KL 为零 [1]。

#### (c) · 3 marks

An opaque sampling operation supplies no differentiable path from the realised sample back to the encoder parameters [1]. Draw $\epsilon\sim\mathcal N(0,1)$ independently of those parameters and use $z=\mu+\sigma\epsilon$ [1]. With the noise fixed, $\partial z/\partial\mu=1$ and $\partial z/\partial\sigma=\epsilon$, so gradients can reach the encoder [1].

直接将随机采样当作黑箱时，样本到编码器参数之间缺少可求导路径 [1]。独立抽取标准正态噪声，再令 $z=\mu+\sigma\epsilon$ [1]。固定本次噪声后，对均值和标准差的导数分别为 1 和该噪声，梯度可以回传 [1]。

#### (d) · 2 marks

A feature is a learned pattern in the language model's hidden states. Its sparse activation measures how strongly the corresponding decoder direction contributes to reconstruction [1]. On held-out text, compare activations for place names and matched non-place tokens, controlling for capitalisation. Consistently stronger responses to place names would support the claim [1].

一个特征是隐藏状态中的可学习模式，其稀疏激活反映对应解码方向对重构的贡献 [1]。用留出文本比较地名与大小写等条件相近的非地名，若地名激活持续更强，就支持这一解释 [1]。

</details>

<details>
<summary>Mock E · 交卷后展开评分细则</summary>

**Model answers and marking guide · 交卷后使用**

Original practice paper and suggested marking guide by OpenAI Codex. Award equivalent correct reasoning. Credit valid later methods when an earlier numerical error carries forward.

本卷为自编练习。短题全部计分，长题取最高两题，满分 70。空白记 0 分。等价答案给分，前一步算错而后续方法正确时保留相应方法分。首次作答和订正分开记录。

## Section A · 25 × 2 = 50 marks

### Q1 · Least squares

With the intercept first, $X=\begin{pmatrix}1&0\\1&1\\1&2\end{pmatrix}$ and $\hat\theta=(1,2)^\top$. The line $y=1+2x$ fits all three points exactly.

第一列全是 1，第二列依次是 0、1、2。拟合直线截距为 1、斜率为 2。**设计矩阵 1 分，参数向量 1 分。**

### Q2 · Gradient descent

$L'(1)=2(1-3)=-4$. The update gives $w_{\rm new}=1-0.25(-4)=2$.

梯度为 −4，减去一个负数，权重从 1 变为 2。**梯度 1 分，更新 1 分。**

### Q3 · Sensitivity to an error

The absolute loss is multiplied by $6/2=3$. The squared loss is multiplied by $6^2/2^2=9$.

该样本的绝对误差损失变为原来的 3 倍，平方误差损失变为 9 倍。**各 1 分。**

### Q4 · Decision boundary

The boundary is $w^\top x+b=0$. The sigmoid is strictly increasing and $\sigma(0)=0.5$, so its output crosses the threshold at zero logit.

分界面满足 $w^\top x+b=0$。Sigmoid 单调递增，在输入为零时达到分类阈值 0.5。**方程 1 分，理由 1 分。**

### Q5 · Multiclass cross-entropy

The true class is the second one, so $L=-\ln p_2=-\ln(0.25)=1.386$.

取第二类的概率 0.25，求负自然对数得 1.386。**选对目标类并列式 1 分，数值 1 分。**

### Q6 · Shifting logits

The probabilities stay unchanged. For each class,
$\displaystyle \frac{e^{a_i+10}}{\sum_j e^{a_j+10}}=\frac{e^{10}e^{a_i}}{e^{10}\sum_j e^{a_j}}=\frac{e^{a_i}}{\sum_j e^{a_j}}$.

各类概率保持不变。分子和分母都多出因子 $e^{10}$，约掉即可。**结论 1 分，代数证明 1 分。**

### Q7 · Choosing a checkpoint

Keep epoch 12 because its validation loss is smallest. Using the test set to select a checkpoint would bias the final estimate of generalisation.

保留验证损失最低的第 12 轮。用测试集挑模型会让最终泛化评估产生选择偏差。**选轮次 1 分，说明独立测试的意义 1 分。**

### Q8 · Fully connected layers

The hidden layer has $5\times4+4=24$ parameters. The scalar output layer has $4\times1+1=5$.

隐藏层 20 个权重、4 个偏置，共 24 个参数。输出层 4 个权重、1 个偏置，共 5 个参数。**每层 1 分。**

### Q9 · ReLU sketch

Draw the line $g(x)=2-x$ up to the breakpoint $(2,0)$ and mark $g(0)=2$. From $x=2$ onwards the graph lies on the horizontal axis. The derivative is $-1$ for $x<2$ and $0$ for $x>2$. At the corner it is undefined.

```text
    g(x)
  \ |
   \|
  2 ●
    |\
    | \
    |  \
  0 +---●─────────── x
    0   2
```

左侧为经过 (0,2) 和 (2,0) 的下降直线，右侧沿横轴。折点左右斜率分别是 −1 和 0。**图形、折点及 x = 0 处的函数值合计 1 分，两侧导数 1 分。**

### Q10 · Minibatches

The update counts are $2400/40=60$ and $2400/120=20$. A larger random minibatch usually gives a less noisy gradient estimate because it averages more examples.

两种批量每轮分别更新 60 次和 20 次。较大的随机批次对更多样本求平均，梯度估计通常更稳定。**两项次数合计 1 分，噪声变化与原因 1 分。**

### Q11 · Momentum

Using the stated convention, $v_{\rm new}=0.5(2)-3=-2$ and $w_{\rm new}=1-0.1(-2)=1.2$.

先更新速度得到 −2，再用新速度更新权重得到 1.2。**速度 1 分，权重 1 分。**

### Q12 · Overfitting

Both losses initially decrease. Training loss continues to fall while validation loss starts rising. Keep the checkpoint at the validation minimum.

```text
loss
  | \                     /  validation
  |  \                 __/
  |   \______●________/
  |    \     |
  |     \____|_____________  training
  +----------|----------------> epoch
           stop
```

两条曲线先下降，随后训练损失继续下降而验证损失回升。在验证损失最低处标出停止点。**坐标、曲线标注与趋势 1 分，停止点 1 分。**

### Q13 · Recurrent state

$a_t=2(0.4)-0.2=0.600$. Then $h_t=\tanh(0.600)=0.537$ to three decimal places. The next step receives $h_t$.

激活前为 0.600，激活后约为 0.537，传给下一步的是隐藏状态 $h_t$。**激活前数值 1 分，激活后数值及传递对象 1 分。**

### Q14 · Backpropagation through time

After $k$ steps the gradient is scaled by $0.2^k$, so it vanishes. Gradient clipping limits large gradients and leaves small ones small.

梯度乘上 $0.2^k$ 后趋近于零，出现梯度消失。裁剪只能限制过大的梯度，无法放大小梯度。**识别梯度消失 1 分，解释裁剪的局限 1 分。**

### Q15 · Linear bottleneck

The retained subspace is spanned by the eigenvector with eigenvalue 6. Its share of variance is $6/(6+3+1)=0.60$.

保留最大特征值 6 对应的主方向，解释方差占 60%。**主方向 1 分，比例 1 分。**

### Q16 · Denoising

Feed the corrupted image into the encoder and use the clean image as the target. This trains the network to recover the original signal while removing corruption.

编码器接收受损图像，以干净原图作为重构目标，从而学会恢复原始信号。**受损输入 1 分，干净目标及去噪目的 1 分。**

### Q17 · Reconstruction and generation

No. Reconstruction loss constrains the decoder at encoded training points. It does not require the codes to follow a standard normal distribution, so a random draw may land in a poorly trained region.

不能保证。普通自编码器只要求在训练样本的编码处重构准确，没有要求编码服从标准正态分布，随机点可能落在解码器没学好的区域。**重构目标 1 分，解释随机采样的风险 1 分。**

### Q18 · Sparsity penalty

A large $\lambda$ pushes many hidden activations towards zero. Reconstruction error may increase as the code carries less information.

增大惩罚使更多隐藏激活接近或等于零，编码可传递的信息变少，重构误差可能上升。**稀疏性 1 分，重构代价 1 分。**

### Q19 · Convolution at one patch

The weighted sum is $(2+3+1)-(0+1+1)=4$. Adding the bias gives $4-1=3$. The filter measures left-to-right intensity contrast, responding positively before bias to a brighter left side. It detects vertical edges.

左列之和减右列之和为 4，加偏置 −1 后得到 3。它比较左右亮度，能检测竖直边缘。**含偏置的输出 1 分，局部对比方向 1 分。**

### Q20 · Convolutional layer

Each spatial side has $28-5+1=24$ positions. The output is $24\times24\times10$. There are $10(5\times5\times3+1)=760$ trainable parameters.

每边 24 个位置，共 10 个输出通道。750 个权重加 10 个偏置，共 760 个参数。**含通道的形状 1 分，总参数量 1 分。**

### Q21 · Receptive field

One second-layer output sees a $5\times5$ patch. The first layer sees three pixels along each axis. Three adjacent first-layer positions together span $3+2=5$ original pixels along that axis.

感受野为 $5\times5$。第一层每个位置覆盖 3 格，相邻三个位置的覆盖范围重叠，合起来每轴覆盖 5 格。**尺寸 1 分，重叠计数理由 1 分。**

### Q22 · Vision Transformer

There are $(128/16)^2=64$ patch tokens. Positional information identifies where each patch lies, enabling the model to distinguish spatial arrangements of the same patches.

每边 8 块，共 64 个图块词元。位置编码告诉模型每块在图中的位置，帮助区分内容相同但排列不同的图像。**数量 1 分，位置作用 1 分。**

### Q23 · Multiple heads

Concatenation gives $12\times(4\times8)=12\times32$. Right multiplication by a $32\times20$ projection matrix gives a $12\times20$ output.

沿特征维拼接，得到 $12\times32$。右乘的投影矩阵形状为 $32\times20$。**拼接形状 1 分，投影矩阵形状 1 分。**

### Q24 · Cross-attention

The score matrix is $7\times10$. For each target query, softmax is normalised over the ten source keys in that row.

7 个目标词元作查询，10 个源词元作键。分数矩阵为 $7\times10$，每行对 10 个源词元做归一化。**形状 1 分，归一化对象 1 分。**

### Q25 · Language models

GPT can use the current token and its prefix when predicting the next token. At a masked position, BERT uses context from both sides. GPT can extend a sequence using only the prefix already available at generation time.

GPT 预测下一词时只能看到当前位置及之前的内容。BERT 在掩码处可使用左右两侧语境。GPT 生成时只需已有前缀，因此能逐词续写。**上下文对比 1 分，生成理由 1 分。**

## Section B · Best two of three · 20 marks

### Q1 · Learning a hidden representation · 10 marks

#### (a) Forward pass · 3 marks

$xW=(1,-3)$, so $a=xW+b=(2,-2)$ and $h=(2,0)$. Hence $f=2(2)+0(-1)=4$ and $L=\tfrac12(4-3)^2=0.5$.

加偏置后得到 $(2,-2)$，ReLU 输出 $(2,0)$。预测值为 4，损失为 0.5。**预激活 1 分，隐藏激活 1 分，预测和损失合计 1 分。**

#### (b) Output gradient and update · 3 marks

$\partial L/\partial f=f-y=1$. The column gradient is $\nabla_v L=h^\top(f-y)=(2,0)^\top$. Thus $v_{\rm new}=(2,-1)^\top-0.1(2,0)^\top=(1.8,-1)^\top$.

损失前有二分之一，求导后得到 1。对输出权重的梯度是列向量 $(2,0)^\top$，更新后为 $(1.8,-1)^\top$。**输出导数、权重梯度、更新各 1 分。**

#### (c) Hidden gradient and bias · 2 marks

Using the original $v$, $\partial L/\partial h=(f-y)v^\top=(2,-1)$. The ReLU derivative is $(1,0)$, so $\partial L/\partial b=(2,-1)\odot(1,0)=(2,0)$.

使用原权重得到隐藏层梯度 $(2,-1)$，再乘 ReLU 的逐项导数得到偏置梯度 $(2,0)$。**两个梯度各 1 分。**

#### (d) Changing the second output weight · 2 marks

On this input, $h_2=0$, so changing $v_2$ has no effect. On another input the second unit may activate. For instance, at $x=(0,0)$, $h_2=1$ and changing $v_2$ changes $f$.

本次第二个隐藏单元输出为 0，改变对应权重不影响预测。其他输入可能激活它，例如零输入时偏置使该单元输出 1。**解释本次输入 1 分，解释另一输入的可能性 1 分。**

### Q2 · Attention between two sequences · 10 marks

#### (a) Scores · 3 marks

$QK^\top=\begin{pmatrix}1&0&-1\\0&0&0\end{pmatrix}$. The scaled matrix is $S=\begin{pmatrix}1/\sqrt{2}&0&-1/\sqrt{2}\\0&0&0\end{pmatrix}$, with shape $2\times3$.

原始分数第一行为 $(1,0,-1)$，第二行全零。逐项除以 $\sqrt2$ 后仍是两行三列。**原始矩阵、缩放、形状各 1 分。**

#### (b) Second query · 2 marks

The second component of every key is zero, giving equal scores and weights $(1/3,1/3,1/3)$. The mean of the three value vectors is $((2+0+1)/3,(0+1+2)/3)=(1,1)$.

所有键的第二分量都为零，第二个查询与它们的点积相同，权重均为三分之一。三个值向量的平均为 $(1,1)$。**等权理由 1 分，输出向量 1 分。**

#### (c) First query · 3 marks

Let $t=1/\sqrt2$. The weights are $(e^t,1,e^{-t})/(e^t+1+e^{-t})$, giving $(0.57597535,0.28399541,0.14002925)$ before final rounding. Report **$(0.58,0.28,0.14)$**. Using the unrounded weights, $o_1=(2w_1+w_3,w_2+2w_3)=(1.29,0.56)$.

对缩放后的第一行单独做 softmax，权重保留两位为 $(0.58,0.28,0.14)$。用未舍入权重对值向量求加权和，输出 $(1.29,0.56)$。**归一化方法 1 分，权重 1 分，输出 1 分。**

#### (d) Number of scores · 2 marks

There are $nm$ scores per head. Doubling only the source length gives $2nm$. Doubling both lengths gives $4nm$.

每个头产生 $nm$ 个分数。仅源长度翻倍时变为两倍，源和目标长度均翻倍时变为四倍。**原始数量 1 分，两种变化合计 1 分。**

### Q3 · Latent variables and reconstruction · 10 marks

#### (a) KL, ELBO and loss · 3 marks

$\mathrm{KL}=\tfrac12(2^2+1^2-1-\ln1)=2$. The ELBO is $-0.75-2=-2.75$. The negative-ELBO loss is $2.75$.

KL 散度是 2，证据下界为 −2.75，取负后最小化的损失为 2.75。**三项各 1 分。**

#### (b) Reparameterisation · 2 marks

With $\epsilon\sim\mathcal N(0,1)$, write $z=\mu+\sigma\epsilon$. For the given draw, $z=2+1(-0.5)=1.5$.

用标准正态噪声乘标准差再加均值。代入得到 1.5。**重参数化表达式 1 分，结果 1 分。**

#### (c) Generating a sample · 3 marks

Draw $z\sim\mathcal N(0,1)$, then sample $x\sim p_\theta(x\mid z)$ using the decoder. Low reconstruction error only tests latent regions visited by encoded data. The KL term encourages the approximate posterior to stay close to the prior, reducing the mismatch between training and generation.

从先验采样，再用解码器的条件分布生成样本。低重构误差只说明编码数据覆盖的区域重构良好。KL 项鼓励近似后验接近先验，减少训练和生成时潜在分布的差异。**生成步骤 1 分，重构局限 1 分，KL 的作用 1 分。**

#### (d) Sparse decoding · 2 marks

$\hat x=h_jD_{:,j}$. The $j$th decoder column is a learned dictionary atom, the output-space pattern contributed by one unit of activation of feature $j$.

重构结果是第 $j$ 列乘以激活值 $h_j$。该列是学到的特征方向，表示第 $j$ 个特征每激活一个单位对输出贡献的模式。**列向量表达式 1 分，特征含义 1 分。**

</details>
