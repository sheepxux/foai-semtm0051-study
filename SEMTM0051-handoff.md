# SEMTM0051 · 2026 年 12 月 12–15 日复习交接

> **复习计划与交接整理**　ChatGPT（OpenAI Codex）　·　2026 年 12 月 14 日 22:10 复测记录（伦敦时间）

## 续学位置

**12 月 14 日 22:10 · 注意力整题变式**　学生继续复习，按照片可见部分暂估 4/10。(a) 有点积示范，(d) 末尾被截断。先补 (c) 的逐行归一化和加权求和，再复测 (b)、(d) 的英文理由。随后换一题完整的反向传播。见[错题 29](error_bank_2026-12-14.md#29--注意力整题变式)。

**12 月 14 日 21:59 · 第二轮已完成**　注意力提示后 3/3，反向传播分步练习 3/4。按计划今晚收笔。明早建议用 15 分钟闭卷复测，先做一题注意力，再做一题反向传播，最后核对权重和输出、ReLU 值和导数、零梯度列的英文理由。换数据，一次一题，整题答完再订正。见[错题 28](error_bank_2026-12-14.md#28--第二轮滚动复习)。

**12 月 14 日 21:26 · Q1 反向传播**　自编题的 W₂ 梯度两项正确，(c) 提示后答对，(d) 误选第二列。已讲解第一列为何不更新。下一题换数据独立复测注意力加权和，稍后以完整变式复测反向传播。见[错题 27](error_bank_2026-12-14.md#27--反向传播与不更新的列)。

**12 月 14 日 21:00 · 第一轮首答 3/4**　卷积与池化 2/2，注意力 1/2。接续样卷 A 的 Q1(b)，做完后换数据复测注意力的加权和。Q2(d) 倍数题仍待测。见[错题 26](error_bank_2026-12-14.md#26--第一轮滚动复习)。

**滚动复习 · 12 月 14 日 20:52 的建议**　先独立作答，再给反馈，隔开几题换数或换问法。一次一题，首次作答前不给公式、步骤或答案。每做完两三道小问检查一次该回顾哪题，优先补错因，不固定新旧题比例。

- 做错、空白或靠提示才对，先纠正具体一步。中间做两道不同题，再闭卷试同一考点。刚看过答案的复述单记为补答。
- 独立做对但犹豫，约 20–30 分钟后换问法抽查。分开两次独立做对的，今晚先放下。若时间不足，挑仍不稳的三步留给明早。
- 穿插容易混淆的要求，如注意力权重和输出、卷积空间尺寸和参数量。每轮合并同步进度，不打断每个小步骤。研究支持[间隔提取](https://link.springer.com/article/10.1007/s10648-020-09572-8)和[混合题型](https://onlinelibrary.wiley.com/doi/10.1002/acp.1598)。这里的时间与题数是本次安排，可按实答调整。

**今晚建议 · 伦敦时间**　21:05 前完成第一轮。21:05–21:35 补 Q1(b–d)，穿插需重试的一题。21:35–21:40 休息。21:40–22:00 闭卷重做最不稳的步骤，优先注意力输出、反向传播、CNN 尺寸。若进度落后就减少题量。按[当日计划](SEMTM0051-2026-12-14.md)收笔，明早留 15 分钟短测。以下均按实际提交更新，未作答不预记成绩。

**12 月 14 日 20:50 · Q1(b) 反向传播**　A 卷 Section B Q1(a) 已得 3/3，Q1(b) 原卷已算对 ∂L/∂f = 2。接着将 W₂ 的两个分量写成 w₁ 和 w₂，从 f = 1·w₁ + 0·w₂ 理解梯度。见[原卷记录](error_bank_2026-12-14.md#15--样卷-a-首次交卷)。

**12 月 14 日 20:47 · Q2(d) 计算成本**　补答保守估 1/2。已讲解长度翻倍时得分数变为 4 倍。下一步换成 3 倍并解释时间与内存代价。见[错题 25](error_bank_2026-12-14.md#25--注意力得分的计算成本)。

**12 月 14 日 20:44 · Q2(c) 注意力输出**　给定权重后，学生算对位置 2 的输出。接续 Q2(d)，从原始得分矩阵的格数理解序列长度与计算成本的关系。见[错题 24](error_bank_2026-12-14.md#24--注意力权重与输出向量)。

**12 月 14 日 20:33 · Q2(b) 因果掩码**　提示后遮罩位置全对，结合原因估 2/2。接续 Q2(c)，逐行计算位置 1 和 2 的注意力权重与输出。见[错题 23](error_bank_2026-12-14.md#23--因果掩码的位置和原因)。

**12 月 14 日 20:29 · Q2(a) 注意力长题**　点积讲解后补对七格，完整矩阵 3/3。接续 A 卷 Section B Q2(b)，沿用这张矩阵，问 causal mask 遮住哪些位置及原因。见[错题 22](error_bank_2026-12-14.md#22--点积与原始注意力得分矩阵)。

**12 月 14 日 20:24 · Q25 多头注意力**　讲解后英文补答估 2/2。接续 A 卷 Section B Q2(a)，先算一个点积，再填完整的原始得分矩阵。见[错题 21](error_bank_2026-12-14.md#21--多头注意力)。

**12 月 14 日 20:20 · Q24 因果掩码**　提示后写清训练时不能照抄目标词，两句合计 2/2。接续 Q25，解释多头注意力及使用多个头的原因。见[错题 20](error_bank_2026-12-14.md#20--因果掩码)。

**12 月 14 日 20:15 · Q23 注意力**　提示后两种来源分组均正确，补答 2/2。接续 Q24，先用预测下一个词的例子讲 causal mask。见[错题 19](error_bank_2026-12-14.md#19--两种注意力中-qkv-的来源)。

**12 月 14 日 20:10 · Q22 注意力**　提示后补全 Value，合计 2/2。接续 Q23，区分 self-attention 与 cross-attention 中 Q、K、V 的来源。见[错题 18](error_bank_2026-12-14.md#18--注意力中的查词类比)。

**12 月 14 日 20:03 · Q21 卷积层与全连接层**　讲解后英文补答 2/2，原卷仍为 0/2。下一题为 A 卷 Q22，先用查词典的例子区分 Query、Key 和 Value。见[错题 17](error_bank_2026-12-14.md#17--卷积层与全连接层)。

**12 月 14 日 19:40 · Q19 卷积与池化**　自编变式先得 1/2，讲解后换数据得 2/2。见[错题 16](error_bank_2026-12-14.md#16--卷积输出边长与元素总数)。单通道池化次数换题得 2/2。稍后再测多通道总次数和池化层数。保留 A 卷原分。D、E 尚未交卷。

**12 月 14 日 17:15 · D、E 英文自编整卷已备好，尚未交卷**　[两套试卷与答题册](SEMTM0051-D-E-Print.pdf) · [两套试卷与草稿页](SEMTM0051-D-E-Papers.pdf)。D 复测样卷 A 的错题，E 换题检验独立作答。各卷 25 道短题、3 道长题取最佳 2 道，单独计分。每份第 5 页只含官方样卷 11 类公式，正式卷具体条目尚未确认。未确认计时，不以备卷时间推算成绩或作答时长。

- 批改时先确认卷别、交卷范围和留白，再查 SEMTM0051-D-E-Marking.md 中相应的自编细则。未交的卷子不展示答案。保留首答、信心和纠错后的独立复测记录。

**12 月 14 日 16:19 · 官方样卷 A 已交并核分**　学生确认三张照片是全部作答，空白全部按错题记录。按官方细则严格估分，短题 14/50，长题 4/20，总计 18/70。未报告计时和信心。Q2 学习率在交卷前讲过。详见[逐题记录与复测清单](error_bank_2026-12-14.md#15--样卷-a-首次交卷)。

下一步建议先练 CNN 输出尺寸与共享，再练注意力长题和 AE/VAE 简答。换数独立作答，保留首答，一次一题。B、C 尚无交卷记录。Week 7、10、11 的计划时段不能当作完成记录。

<details>
<summary>15:20 · 上一轮 Week 9 交接记录</summary>

**12 月 14 日 15:20 · Week 9 主线第一遍讲练结束**　笔记本上已完成 CNN 1.4–1.6、RNN 2.1–2.5 至 LSTM 的讲解和随堂练习。原四像素题已经答过。最后一道 LSTM 题已补答，不必重复出题。注意力、CNN 和 RNN 都还有独立复测项。

- [本次原答、提示及订正](SEMTM0051-2026-12-14-session.md) · [当日错题 09–14](error_bank_2026-12-14.md)。复测时换数字，分开写权重数、偏置数和总数。再查输出尺寸与感受野、激活前后的值、保留记忆与输出的区别。英文解释要写出原因。
- **当时建议**　若继续按[晚间建议](SEMTM0051-2026-12-14.md)学习，先用 Week 10 Workshop 的卷积或注意力变式复测，再补 Week 11 和 Week 7 的重点。教学一次一题，不复用正式模考题。
- **15:20 时未开考**　官方样卷 A 和自编 B、C 均无交卷记录。等学生确认开始再计时，按首答批改，保留熟题、留白和信心记录。以下早期时段仅供回查。

</details>

## 资料与历史进度

**跨设备续学**　[学习仓库](https://github.com/sheepxux/foai-semtm0051-study) · [知识来源与同步步骤](README.md) · [教学约定](AGENTS.md)。2026 年 12 月 14 日由 ChatGPT（OpenAI Codex）整理。续学先看顶部“续学位置”，再核对文末实答记录。

**课程依据**　以 [SEMTM0051 官方仓库 2026_27](https://github.com/semtm0051/2026_27) 各周 Notes、Slides、Workshop、Coursework 及根目录[数学 Notes](https://github.com/semtm0051/2026_27/tree/main/Notes) 为主。[官方样卷 A](https://github.com/semtm0051/2026_27/blob/main/exams/2026_sample_semtm0051.pdf) 第 6 页含该卷公式表。交卷后查[官方参考答案与评分细则](https://github.com/semtm0051/2026_27/blob/main/exams/2026_sample_semtm0051_ans.pdf)。练习 B、C 为自编，正式要求以最新学校公告为准。

**12 月 14 日晨读**　[EPUB 电子书](SEMTM0051-考前晨读.epub) · [互动版](SEMTM0051-考前晨读.html) · [打印版](SEMTM0051-考前晨读.pdf)。第 1 页速览，第 14 页中英口述。ChatGPT（OpenAI Codex）整理。Week 9 · 3.4 输出投影已讲解每列权重的意义，(a) 提示后正确，(b) 已澄清为输入笔误，原意 8 × 6，见[14 日错题本](error_bank_2026-12-14.md)。

**12 月 14 日上午安排 · 10:59 留档**　[先补课再模考的最新计划](SEMTM0051-2026-12-14.md) · ChatGPT（OpenAI Codex）。原晨间提醒已结束。优先按此计划和文末实答记录续学，旧版 PDF、凌晨时段仅供回查。当前 CNN 1.3 已澄清分子 3、边长 2，1.4 正在重讲权重共享，先用单通道 1 × 1 卷积核区分参数量和使用次数。先补课再进行两次模考，A 整卷及 B + C 短模考均未开考。

**上午进度留档**　Week 8 专项 6 题已交并批改。按最早首答 13.5/20，按手写卷 14.5/20。详见[12 月 13 日评分与复测](error_bank_2026-12-13.md)。Week 9 单 Query 无遮罩计算 9.5/10，Self/Cross 首答 1/2。重讲后 D10 首答 0/2，D10b 当场 2/2，3.2 遮罩结果正确，解释待复测，遮罩后 Softmax 2/2，信心 3，3.3 逐行 Softmax 首答 3/4，第二行遮罩变式解释正确，多行 AV 结果正确，未展示步骤。3.4 拼接首答 1/2，信心 2，变式 1/2，再测按向量维度计 3/3，已提醒行形状写全，输出投影 (b) 原意 8 × 6，输入笔误已澄清。3.5 首答 1.5/2，加入位置编码后仍答“一定相同”，已讲反例，追问跳过，待隔日验证。3.6.1 FFN 中文首答 2/2，3.6.2 梯度理由待测，3.8 (a) 2/2，(b) 提醒补全数值后 2/2，合计 4/4，信心未报。先学 CNN、RNN 与 LSTM，补 Week 7、10、11 和 Python，再做完整模考。[复习与考试安排](SEMTM0051-复习与考试安排.pdf) 已按 13 日 23:54 的进度更新。第 2 页为凌晨建议，第 3 页对照 14 日单日安排，第 5 页为打印计分表。

**14 日凌晨修订（原计划留档） · ChatGPT（OpenAI Codex）**　学生要求按正常节奏进行，撤回压缩课时建议。从 Week 9 · 3.4 输出投影继续，随后学位置编码、整体结构与复杂度并做综合题，CNN 分两轮，再学 RNN 与 LSTM。每轮先讲原理、互动练习，再留约 15 分钟独立英文手写，批改后换题验证。按实际进度顺延，02:00 左右为休息参考，未完成项保留。D1、D3 如未复测留到 20:50。详见[复习与考试安排](SEMTM0051-复习与考试安排.pdf)第 2 页。

## 12 月 13 日晚原计划 · 旧时段留档

今晚加学 RNN，14 日约 10:00 起床。下表为原计划，实际进度见上方凌晨修订。下列均为计划，进度看实际交卷。每轮尽量留 15 分钟独立英文手写，首答另报信心 1–3。

| 时间 | 任务 | 独立检查 |
|---|---|---|
| 13 日 21:50–22:30 | D10、因果遮罩、逐行 Softmax | 说明 Q 与 K/V 的来源，手算两行带遮罩的 Attention |
| 22:35–23:05 | 多头、位置编码、Transformer 结构与复杂度 | 用换序例子解释位置编码，说明序列长度翻倍的影响 |
| 23:15–23:55 | CNN 卷积、步幅、填充、池化 | 算卷积结果及输出尺寸 |
| 14 日 00:05–00:45 | CNN 参数量、权重共享、感受野 | 独立计算含偏置的参数量，英文解释共享 |
| 00:55–01:35 | RNN 隐状态、顺序瓶颈、梯度消失与爆炸、裁剪、LSTM 动机 | 用英文解释梯度问题及应对方法 |
| 01:35–01:50 | Week 8 D1、D3 闭卷复测 | 记录错因及未完成项，最晚 02:00 停止 |

若进度延后，保留 RNN 核心讲练和闭卷检查。先将 D1、D3 移至明晚的复测，余项明确标为待补，不以学习时长判定掌握。各轮间留休息时间。

**14 日白天以[最后一天计划](SEMTM0051-2026-12-14.md)为准。** 10:00 督学，10:45–13:45 官方整卷，下午按分数补短题与长题，Week 7、10、11 分开教学。19:15 三周专项 B 卷，20:10 综合复测 C 卷。两份自拟短卷单独评分。21:20 收尾。

## 12 月 12 日修订 · 笔试保 60%，冲 70%

以本版为准。60% 是笔试底线目标，按 70% 的标准出题、训练和复测。目标不等于成绩保证。

| 目标 | 短题 | 两道大题 | 卷面合计 |
| --- | --- | --- | --- |
| 60% 底线目标 | 30/50 | 6/10 + 6/10 | 42/70 |
| 70% 训练目标 | 35/50 | 7/10 + 7/10 | 49/70 |

分项为建议分配。模考达到 42 分后仍按 49 分的标准训练。不得放宽评分，不把提示或订正后的分数加回首答。各核心知识点都要无提示独立作答，再换题复测。每天按实际首答和错因调整次日重点。

[12 月 12 日晚测归档](work/SEMTM0051-20261211/before-13-final/SEMTM0051-复习与考试安排.pdf) 见旧版第 5 页。交卷后再打开 [晚测评分](SEMTM0051-12月12日晚测评分.md)。晚测按 20 分独立记录，不折算为整卷预测。

## 下一轮从这里起步

12 月 12 日晨测 kp04、06、07 已交，记录见文末，仍需隔日复测。12 月 13 日已完成 Week 8 五模块首轮讲解，Week 8 专项批改完成。重参数化梯度、采样与生成、TopK 计算正确。待复测训练目标、ELBO、两道未答概念题及 SAE 解释。学生明确可以晚上继续，按正常节奏教透，不为追赶时间跳过原理、互动或独立验证。1.1–1.4 已讲。两张图的直觉预测已收到，选择 C 正确。已用 z = −0.8 解释训练损失的计算范围，W8-1.5-Q1 英文首答 1/2，信心未报。学生能解释单独解码为何不计入损失。同为数字 7 但像素不同的中文检查已答对。W8-1.5-Q2 已独立解释，2/2，信心未报，隔日仍复测。2.1 坐标距离变式已正确回答，仍须复测 R5。2.2 中文理解检查三问均正确，W8-2.2-Q1 英文首答 2/2，信心 3/3，待隔日复测 R6。2.3 采样公式和代入正确，学生最终确认 −1.3，−0.7 为口误。当场变式 −1.15、向左均正确，信心 3/3。2.3 反向传播首答 (a) 数值正确、偏导方向写反，(b) 漏乘上游梯度。σ 变式首答 +3，信心 3/3。经提示后改成 −3，链式法则仍误经 μ。换符号练习按学生要求跳过，未计分。12 月 13 日优先复测 R8，检查能否独立写对求导路径。2.4 首答信心 2/3，知道 σ 小时采样集中，误推重构误差接近零。只换解码器的变式中说“只有 KL 是发生变化的”，信心未报。反向辨析结论正确，只有 μ 改变，σ 恒为 1，信心未报。一维 KL 手算首答 −1.068，未报信心，疑似漏掉 ln 前的负号。手算变式 0.495，信心 3/3，正确为 0.496，疑似中途舍入。综合题手写首答 0.466，方差重复平方且对数内漏写 0，信心未报。方差变式自行划掉重复平方后答对 0.891，信心未报。2.4 当场通过，隔日复测 R9–R11。3.1 ELBO 方向判断正确，信心未报。下界辨析能说出不等式，数值判断与规则冲突，信心未报。−0.600 变式判断正确，后验 KL = 0.15，信心 3/3。两处 KL 辨析首答 0.15，求的是后验差距，题目要求相对先验的 KL = 0.55。信心未报。当场变式识别 prior 并算对 0.70，信心未报。ELBO 公式题首答 0.1，正确算出重构损失 0.4，代回时漏掉负号。变式公式正确，末行 −0.6 − 0.2 写成 0.8，信心未报。总损失与 ELBO 配对题当场答对，信心未报，隔日复测 R12–R15。3.2 无条件生成中文流程正确，需明确从训练采用的先验 p(z) 采样。英文变式把可解码与符合先验混淆，信心未报。方差变式判断不匹配正确，未说明方差不同。给句首后已正确补出方差 4 与 1 的差别，信心未报。隔日复测 R16。4.1 稀疏性判断与原因正确，信心未报。4.2 英文辨析两问正确，信心未报。4.3 正确选 B，信心未报。5.1 手写 L0 与 L1 三问均正确，信心未报。λ = 0.20 时正确算出 C 为 1.1、D 为 0.8 并选 D，信心未报。5.2 TopK 选值正确，未写完整向量，信心未报。TopK 变式已正确保留位置并补零，信心未报，隔日复测 R17。5.3 英文首答正确，能按整列判断 F3 从未激活，信心未报。5.4 对照激活率判断正确。各模块的独立掌握度待闭卷及换题复测。今晚学生计划 01:00 前睡，按正常节奏教学，无需反复提醒进度。

中文讲解原理，英文术语和题目。**12 月 13 日学生确认：每次给满分参考答案，先写适合考场作答的英文，再紧跟对应的中文翻译。多小问逐题对照，闭卷作答前不提前展示答案。** 一次只问一题，先收原答与信心 1–3，再按得分点批改。逐项保留日期、题号及版本、首次答案、提示程度、首答分、错因、当场订正和隔天换题结果。只有隔天仍能独立应对变式、解释原理，才把该项视为稳固。学生要求直接辅导，不调用 Closebook 技能。

## 当日错题本（12 月 12 日确认）

[12 月 12 日错题与隔日复测](error_bank_2026-12-12.md) · [12 月 13 日原答、评分与复测](error_bank_2026-12-13.md)

- 每次批改或订正时，将本次实际出现的错误同步写入 T7 本目录当天的 `error_bank_YYYY-MM-DD.md`（伦敦日期）。当天首次记录时建文件，并在此处加日期链接。主记录保留原答和首答分，错题本写题号、知识点、原答关键片段、错因或待核实处、正确写法、信心及复测状态。
- 小处也记，包括正负号、括号、下标、有效数字、英文术语、表意不清、步骤或小问漏写。区分未交、留白、口误、自行更正和提示后订正。口误和自纠不重复扣分，未知信心或按键不可代填。相同错误复发时补日期与题号。
- 后续复习先从当日记录抽一道新题，遮住答案，无提示作答后按得分点批改。复测结果回写原条目，复发则同时记入复测当日的错题本。仅凭当场纠正不能认定稳固。

## 交互教学偏好（12 月 12 日）

遇到 AE 编解码流程、潜在空间、卷积、Attention 等适合动手观察的概念，优先在对话里提供可直接操作的交互示意图。让学生先操作和预测，再验证并解释原理，保持一次一题。客户端无法显示互动时，保留简短的文字提问。演示中的试用与正式闭卷作答分开记录。

12 月 14 日补充（ChatGPT 记录）　结构、分支、梯度流向优先用对话内交互图，无法交互时用清晰图片。避免用空格和字符画图，窄屏可能错位。CNN、RNN 同样执行。

## 督学约定（12 月 12 日确认）

学生要求由 ChatGPT（OpenAI Codex）负责日常教学、制定和调整计划，严格督促执行。按以下方式带练。

- 开始时直接说清这一轮的任务、作答时限和交卷要求。按原计划出题，先让学生独立做。遇到“懂了”“会了”，用一道新题验证。尚未交卷的题记为待交，不推测用时或成绩。
- 到时收下实际写出的步骤和信心 1–3，批改要指出具体丢分位置。不会就如实留白，提示后做对另记。讲清原理后换题再做，高信心错题和空白题优先隔日复测。
- 落后时核对剩余时间，明确下一步和压缩的内容，保留独立作答、模考、批改与休息。每日收尾汇总实做、首答得分、未完成项和下一次先测的题。根据证据调整计划，不因追赶进度虚报掌握度。

12 月 12–13 日晨间督学原定 09:00。14 日已改到 10:00，10:45 开练。已在学习时不重复催促。考试日不提醒。

## 已核对的考试依据

- 12 月 15 日周二 09:15 开始，时长 3 小时，预计 12:15 结束。TQ SLB Room 2.415 AL，座位 17。至少提前 30 分钟到，建议 08:30。勿戴手表，带 UCard、文具和不可编程科学计算器。11 月 23 日公告更正旧认证章要求。
- 正式 Rubric 规定共五页，卷末提供公式表，其他笔记禁用。内容是否逐条等同于样卷未确认。**全部答案写进答题册**。25 道短题全部作答，50 分。3 道长题各 10 分取最佳两题。共 70 分。笔试目标 42/70，挑战 49/70。作业占总评 30%，笔试占 70%。
- 12 月 5 日公告要求覆盖全课，12 月 6 日公告解释 Notes 中的额外技术细节属于课程，12 月 7 日公告说明尽量避免连带扣分，有可评分内容才给分。题型已确认，各周权重未公布。
- 以主要技能归类，样卷短题 W1–5 共 14 道，AE 系列 4 道、CNN 3 道、注意力 4 道。三道长题只计两道，旧图中的周占比不可相加。练习题使用新数字，保留样卷用于模考。若已熟悉题目，标明并用等难度新题单独验证。
- 课程资料核至 GitHub f7eb316（12 月 6 日）。原本机 6d7ad2f 缺根目录 Notes/2026_vectors.pdf。复习用线上补充版。重点核查了 11 份主讲义与数学补充、5 份习题解答、10 套课件、18 份 Notebook 的练习和讨论点、coursework、样卷和评分说明。没有重跑训练实验。
- 本次日程替代旧的推测性安排。原库保留作为历史，若其他 Agent 有更新，先核对日期、题号、尝试编号，再续写新的作答证据。此交接记录不执行后台同步。

[个人考表](https://exam-timetables.sls.bris.ac.uk/) · [考场定位](https://www.google.com/maps/search/?api=1&query=51.449114,-2.578563) · [正式 Rubric](https://www.ole.bris.ac.uk/ultra/courses/_271044_1/document/_10803724_1?view=content&state=view) · [课程目录](https://www.bris.ac.uk/unit-programme-catalogue/UnitDetails.jsa?ayrCode=26%2F27&unitCode=SEMTM0051) · [计算器](https://www.ole.bris.ac.uk/ultra/courses/_271044_1/announcements/announcement-detail?courseId=_271044_1&announcementId=_856724_1) · [复习范围](https://www.ole.bris.ac.uk/ultra/courses/_271044_1/announcements/announcement-detail?courseId=_271044_1&announcementId=_858521_1) · [数学说明](https://www.ole.bris.ac.uk/ultra/courses/_271044_1/announcements/announcement-detail?courseId=_271044_1&announcementId=_858526_1) · [给分说明](https://www.ole.bris.ac.uk/ultra/courses/_271044_1/announcements/announcement-detail?courseId=_271044_1&announcementId=_858536_1) · [携带物品](https://www.bristol.ac.uk/students/your-studies/exams-assessments/what-to-take/) · [到场规则](https://www.bristol.ac.uk/students/your-studies/exams-assessments/rules/) · [完整样卷](https://github.com/semtm0051/2026_27/blob/main/exams/2026_sample_semtm0051.pdf) · [评分细则](https://github.com/semtm0051/2026_27/blob/main/exams/2026_sample_semtm0051_ans.pdf) · [仓库](https://github.com/semtm0051/2026_27/tree/f7eb316138b10010fcd20640baddf4f796db6523)

## 成绩与证据

[原始进度库快照](history/2026-12-11/semtm0051.json) 取自 12 月 11 日，指纹为 a6bbdd689e1fca。[历史归档](history/2026-12-11/) 保留总图、分周图和四份早期错题本。数据库 sessions 最后到 12 月 9 日，但知识点内记录到 12 月 11 日。不能只看 sessions 或总进度图。

- 54 条记录，有的合并多题。19 项中稳固 3、波动 5、薄弱 3、未评估 8。已讲和有测验记录分开统计。
- 12 月 8 日 10/26 仅含 Unit Exam 1 第 1、2 部分，另有提示下 7/7 不并入。9 日累计练习 37/60，Q23 未答，不把粗心丢分加回。11 日自编练习卷共 50 分，其中 Q1–11 为 14/30（8/20 和 6/10），Q12、13 未作答。没有完整正式格式的有效基线。
- kp04 对参数线性反复高信心出错。kp06–07 从概率、交叉熵到有效数字与漏答都要换题。kp11 讲解时会，首次闭卷 0/2。kp10 当晚有订正，但 Q11 原题输入 (3,1) 和误差信号 (12,0) 给出 [[36,0],[12,0]]。订正记录 [[3,0],[12,0]] 没有注明输入，不据此判断已稳定。换失活位置与零输入做新题。
- 英文短答先让学生独立写，再请用中文解释。中文正确而英文失分时补表达，两种都解释不清时重讲原理。使用英文完整句练习属于备考策略。

## 12 月 12 日复核后的安排

12–14 日原计划合计 980 分钟（16 小时 20 分钟），不含休息。12 日晨测与补讲的实际净时长未核实。12 日原排 AE 系列 160 分钟、CNN 80 分钟。CNN 两轮顺延到 13 日。13 日上午把 Attention 和 Transformer 从 80 分钟增加到 120 分钟。14 日两轮模考错题共 80 分钟。所有时段均为伦敦时间。

- **为什么多给 Attention 一轮**　样卷 A 部分第 22–25 题共 8 分，B 部分第 2 题为 10 分可选大题。AE 系列也有 8 分短题和一道 10 分可选大题。正式笔试未承诺相同分布。kp18 还没测过，kp07 又曾在 Softmax 相关题中丢分，先练概念、再算两行、最后独立换题。不要提前展示样卷原题或答案。
- **怎样用好 40 分钟**　新课先用 20 分钟讲原理、示范和互动，再留整整 15 分钟无提示英文手写，最后 5 分钟按得分点批改。概念题写理由，计算题列公式、代入与中间步骤，需要解释时用英文。记录信心 1–3。旧题和纠错先独立写至少 15 分钟，再讲错因、换题和批改。短测、隔夜抽查、整卷和专门的评分时段按表单独计时。
- **哪些内容压缩**　RNN 移到 14 日下午，仍做 W10 Workshop P5。W10–11 选两组架构，用英文写区别和适用情境。W1 Python 入门 Notebook 明确可考且要求先预测输出，保留读代码题。PCA 保留按特征值选方向的小题。只讲过或只认得名词的项目继续标记为未测。后面的 19 项是全课索引，按实际作答更新。

## 12 月 12 日 · 晨测已交，以下时段可顺延

学生确认晚上可以继续，优先保证原理理解和独立练习。计划 17:40–18:40 晚餐，20:30 晚测，按实际进展灵活调整。时段是参考，遇到卡点先补基础，保留英文手写、批改和睡眠。只凭实际作答认定进展。

- **晨测已交　旧题先测**　已做设计矩阵、Sigmoid、交叉熵与 Softmax。明晨换题复查标签选择和有效数字。
- **14:30–15:10　AE → VAE**　从 1.5 空洞开始。先预测新位置的输出，再画出两种编码与解码过程，标注均值与方差。
- **15:20–16:00　重参数化与 KL**　给新数值算一次 z 和一维 KL。能说清随机性来自哪里，哪些量能求导。
- **16:10–16:50　ELBO 与生成**　用英文解释两项的作用、去掉其中一项的影响，分别画训练与生成流程。
- **17:00–17:40　SAE 实操**　比较 L1 与 TopK，解释宽而稀疏的用途，写出检验特征含义的方法。
- **18:40–19:20　CNN 空间尺寸**　手算一个局部卷积，再改变 stride 或 padding，算卷积和池化后的尺寸。
- **19:30–20:10　CNN 参数量**　算含偏置的参数量，比较 flatten 和全局平均池化，解释权重共享。用 P1–P4 的变式。
- **20:30–21:10　独立小测**　旧版第 5 页，25 分钟作答，15 分钟批改。旧题与新题各 10 分。错题只记首答，订正另列。

## 12 月 13 日下午调整 · 旧时段留档

**ChatGPT（OpenAI Codex）**　截至 15:57 没有整卷开考或交卷记录。原时段已过，以下为未开考时的建议安排，若已线下完成则直接核分，不重做同一套卷。下方早先的两日时段仅保留作原计划对照。

- 13 日 16:00–18:20　Attention 原理、手算、Transformer 各 40 分钟，轮间休息 10 分钟。每轮保留独立作答。
- 18:20–19:00　晚饭。19:00–20:30 分两轮学 CNN，手算尺寸、参数量，解释池化与共享。20:40–21:00 复测 Week 8 的 D1、D3 等失分点。
- 14 日 09:00　准备答题纸、计算器、公式表。如仍未做整卷，09:15–12:15 完整模考。若已做整卷，按原定上午错题重做和薄弱点复习。
- 14 日下午如刚完成模考，13:15–13:55 按细则核分，14:05–14:45 短题纠错，14:55–15:35 大题纠错，15:45–16:25 反传与 Coursework，16:35–17:15 RNN、W10–11，晚饭后 18:30–19:10 PCA、ICA 与 Python。按模考失分调整优先级，19:20–19:45 英文短测及收尾，留足休息。

## 12 月 13 日 · 伦敦时间 · 净学习上限 8 小时

09:00 晨间督学，09:15 开练。起床后先吃早餐，准备纸笔、公式表和科学计算器。Week 8 首轮讲解已完成，12 日综合晚测没有交卷，今早直接做 Week 8 专项。未交不计零分。每轮结束后休息 10 分钟，新课各保留 15 分钟独立英文手写。

| 时间 | 内容 | 当轮要完成的事 |
|---|---|---|
| 09:15–09:55 | Week 8 闭卷 | 接上次已发的 Q1，6 题 20 分。净答题 25 分钟，批改 15 分钟。逐题交首答和信心，先不提示。 |
| 10:05–10:45 | Attention 原理 | 从 token、embedding 到 Q、K、V，用英文区分 self-attention 和 cross-attention。 |
| 10:55–11:35 | Attention 手算 | 两个 token 的点积、缩放、因果遮罩、逐行 Softmax 和加权求和。 |
| 11:45–12:25 | Transformer | 多头、位置编码、复杂度。做 Workshop P6 新数据题，用 P7 换序检查位置编码。 |
| 12:35–13:15 | CNN 第一轮 | 手算卷积、池化、stride、padding 和含偏置参数量。至少独立做一题尺寸和一题参数量。 |
| 13:15–14:00 | 午饭和休息 | 放下讲义，准备模考答题纸。 |
| 14:00–17:00 | 完整闭卷模考 | 官方样卷，三小时，英文答题。只用卷末公式表和计算器。整卷交齐再批改，标记已见过的题。 |
| 17:00–19:00 | 晚饭和休息 | 留足时间恢复。 |
| 19:00–19:40 | 批改模考 | 按细则分别记短题、长题与总分，找出 3 个最值得补的失分点。 |
| 19:50–20:30 | CNN 第二轮或模考最弱项 | 优先补上午没完成的 CNN，练权重共享、感受野、全局平均池化。若 CNN 已独立答对，换练失分最多的题型。 |
| 20:40–21:00 | 短题复测和收尾 | 优先旧题 R1–R3 中的高信心错题、Week 8 漏项。未完成记录到 14 日错题重做，21:00 收工。 |

**调整原则**　Week 8 答题与批改合计先用 40 分钟。若卡住保留实际答卷，写下待补项。若起晚或进度延迟，上午 CNN 移到 19:50，优先保留午饭、三轮 Attention 和 14:00 模考。时间仍不够时记录未讲内容，按实际完成量评分，不挤占睡眠。14 日仍留两轮模考错题重做。

180 分钟分为审题 5、短题 95、两道长题 60、检查 20。完整卷一次交卷后才给反馈。短题 __/50，长题 __/10、__/10，总分 __/70，见过答案的题号 __，未答题 __，优先补的三项 __。

## 12 月 14 日 · 320 分钟
- **09:15–09:55　错题重做 ① 短题**　先合上答案，重做模考中高信心错题和留白题。对照得分点，标出漏写的步骤或理由。
- **10:05–10:45　反传与数学**　用偏导 Notes 核对下标。换失活位置，手算前向、误差信号与梯度，标出形状与零行或零列。
- **10:55–11:35　Coursework**　根据损失曲线解释早停与验证集的用途。比较 Momentum 和 Adam，带上一步的状态算一次更新。
- **11:45–12:25　PCA、ICA 与 Python**　验算一个特征对，按方差选主成分。用一句话区别不相关与独立。预测列表修改与重新绑定后的输出。
- **14:00–14:40　RNN 与 W10–11**　用 P5 解释梯度消失、爆炸与裁剪，说明 LSTM 的动机。各用两句比较 ResNet 与 ViT、GPT 与 BERT。
- **14:50–15:30　错题重做 ② 大题**　先重做模考失分最多的大题步骤，换数据再算。另选上午的一道错题，换情境复测。
- **15:40–16:40　新题检验**　7 道短题加 1 道大题，共 24 分。覆盖 Attention 变式、CNN、一道 Notes 题和一道 Workshop 或作业题。
- **16:50–17:10　批改收尾**　逐步核分。选出考前只需再看一次的 3 个错误。晚间确认考场路线、UCard、计算器和文具。

两个合并时段都先留 20 分钟讲练，再做 15 分钟英文手写，最后 5 分钟批改。11:45 这一轮，手写部分用 9 分钟做一题 PCA / ICA，6 分钟预测一段 Python 输出。14:00 这一轮，用 8 分钟回答 RNN 梯度问题，7 分钟比较两组架构。讲练中先看原理再看小例子，写不出时保留原答，按实际完成情况记录。

两轮纠错分开做。上午按首答挑出短题，优先处理有把握却做错的题和空白题。下午用 25 分钟重做并换数据检查一段大题，10 分钟换情境复测上午的短题，5 分钟核分。两道大题都满分时选最不熟的一题做变式。若同一错误在反传或 Coursework 时段已经解决，就换另一个失分步骤。原计划中 Week 9 的单独复测并入 15:40 新题卷，确保 Attention 与 CNN 都有独立作答，整份交卷后再批改。

若低于 42 分，优先修复留白和可得过程分。42–48 分先稳两道大题，再针对性补短题。49 分以上用新情境排除熟题效应。落后先缩短拓展、历史和重复练习。12 月 15 日清晨不加新课。

## 19 项复测索引

- kp01 矩阵与求逆（稳固）　行列形状、转置、逆矩阵乘回验证。[W1](https://github.com/semtm0051/2026_27/blob/main/Week_01/Notes/Week_01%20-%20Mathematical%20preliminaries.pdf) 3–7，习题 9–11
- kp02 偏导与链式法则（稳固）　从下标定位元素，再算一个权重的导数。[偏导](https://github.com/semtm0051/2026_27/blob/main/Notes/2026_partial.pdf) 1–6，W1 题 12、14
- kp03 最小二乘（波动）　常数与直线模型，换损失后解释异常值影响。[W2](https://github.com/semtm0051/2026_27/blob/main/Week_02/Notes/Week_02%20-%20Linear%20Regression.pdf) 5–11，题 2、5
- kp04 非线性特征（薄弱）　换基函数，写设计矩阵并说明参数的作用。[W2](https://github.com/semtm0051/2026_27/blob/main/Week_02/Notes/Week_02%20-%20Linear%20Regression.pdf) 12–19，题 3
- kp05 梯度下降（稳固）　一次同步更新，并解释步长过大或过小。[W2](https://github.com/semtm0051/2026_27/blob/main/Week_02/Notes/Week_02%20-%20Linear%20Regression.pdf) 20–25，题 6
- kp06 二分类（薄弱）　画 Sigmoid，解释概率，算两种标签的损失。[W3](https://github.com/semtm0051/2026_27/blob/main/Week_03/Notes/Week_03%20-%20Linear%20Classification.pdf) 3–18，题 1、3
- kp07 多分类（波动）　Softmax、交叉熵、平局、上界与有效数字。[W3](https://github.com/semtm0051/2026_27/blob/main/Week_03/Notes/Week_03%20-%20Linear%20Classification.pdf) 20–24，题 2、4
- kp08 网络与参数（波动）　逐层计算参数，画 ReLU，解释非线性。[W4](https://github.com/semtm0051/2026_27/blob/main/Week_04/Notes/Week_04%20-%20Neural%20Networks.pdf) 3–17，题 1–4
- kp09 泛化与验证（波动）　读训练曲线，区分早停、正则化和测试用途。[CW](https://github.com/semtm0051/2026_27/blob/main/coursework/coursework.pdf) 4–6，练习 2–6
- kp10 反向传播（波动）　三种损失起点、导数、外积、零行与零列。[W5](https://github.com/semtm0051/2026_27/blob/main/Week_05/Notes/Week_05%20-%20Backpropagation.pdf) 13–23，题 1–3
- kp11 优化器（薄弱）　带旧状态做一步更新，比较 Adam 与 SGD。[CW](https://github.com/semtm0051/2026_27/blob/main/coursework/coursework.pdf) 3、7，练习 7
- kp12 PCA 与 ICA（未测）　特征值、投影、解释方差与独立性。[PCA](https://github.com/semtm0051/2026_27/blob/main/Week_07/Notes/2026_SEMTM0051_Con01_PCA.pdf) 10–12，配合 ICA
- kp13 Python 基础（未测）　预测循环、可变对象与重新绑定后的输出。[Python](https://github.com/semtm0051/2026_27/blob/main/Week_01/Lab/Week_01_intro_to_python.ipynb) Questions 1–2
- kp14 AE 与 VAE（在学）　空洞、采样、重参数化、KL、ELBO 与生成。[AE](https://github.com/semtm0051/2026_27/blob/main/Week_08/Notes/2026_SEMTM0051_Con03_AE.pdf) 7–17，21–22
- kp15 稀疏自编码器（在学）　宽度、特征方向、L1、TopK、死特征。[SAE](https://github.com/semtm0051/2026_27/blob/main/Week_09/Workshop/sae_workshop.ipynb) 第 2–6 节
- kp16 CNN（单窗口补答正确，英文符号解释待复测，输出边长提示后正确，池化新题 3.5/4，尺寸正确，完整列式待复测）　卷积、池化、共享、感受野、尺寸与参数量。[架构](https://github.com/semtm0051/2026_27/blob/main/Week_09/Notes/2026_SEMTM0051_Con04_arch.pdf) 6–12，P1–P4
- kp17 RNN 与 LSTM（未测）　梯度消失与爆炸、裁剪、瓶颈与顺序计算。[架构](https://github.com/semtm0051/2026_27/blob/main/Week_09/Notes/2026_SEMTM0051_Con04_arch.pdf) 17–21，P5
- kp18 Transformer（在学，单 Query 无遮罩计算首答 9.5/10，Self/Cross 首答 1/2，D10 0/2，D10b 当场 2/2，3.2 遮罩后 Softmax 2/2，3.3 逐行 Softmax 首答 3/4，多行 AV 结果全对，3.4 拼接首答 1/2，变式 1/2，再测 3/3，3.5 首答 1.5/2，3.6.1 FFN 中文 2/2，整体待复测）　Q/K/V、遮罩、分行归一化、多头与复杂度。[架构](https://github.com/semtm0051/2026_27/blob/main/Week_09/Notes/2026_SEMTM0051_Con04_arch.pdf) 21–31，P6–P7
- kp19 视觉与语言模型（未测）　视觉架构、分词、预测任务、编码器与解码器。[LLM](https://github.com/semtm0051/2026_27/blob/main/Week_11/SEMTM0051.Week11.LLMs.pdf) 5–10、25–42

## 新记录

### 12 月 12 日晨测 · Q1（kp04，首次作答）

自编题。给定 y = a + b x² + c/(1+x)，x = 0, 1, 2，要求写设计矩阵并用英文解释能否使用线性回归。限时 4 分钟。学生以文字提交，实际用时未核实。反馈前补报信心 **3/3**。

```text
design matrix x
1 0
1 1
1 2

yes, it is linear regression model, because the model is linear in parameters, and the x2 and 1/1+x are linear
```

- **首答 1/2，高信心错误**。参照官方样卷评分说明 Section A Q3 的两个独立得分点。此题为自编，具体分数为训练判分。
- (a) 0/1。套用 [1, x]，漏掉第三列，也未对第二列作平方变换。按参数 a、b、c 的顺序，行向量为 [1, x², 1/(1+x)]。
- (b) 1/1。正确指出模型对参数线性。附加陈述错误，x² 和 1/(1+x) 对 x 均非线性。理由里能说出关键词，仍需核实能否理解和应用。
- 已做当场变式，详见下方 Q1-Retry，原题分数保持不变。12 月 13 日优先无提示换题复测。不得仅凭本次讲解上调掌握度。
- kp06、kp07 晨测尚无本次首答记录。Week 8 最近已讲至 1.4。13:10–14:00 午休，下午和晚测暂按原表。

### 12 月 12 日晨测 · Q1-Retry（kp04，当场变式）

自编题。y = a√x + b + c(x−1)²，x = 0, 1, 4，参数按 (a,b,c) 排列。限时 3 分钟，实际用时未核实。批改后补报，自行修正版本提交时的信心为 **3/3**。第一版信心未报。

第一版（随后中断，未收到批改）

```text
matrix x
1 0
1 1
1 4

yes because the model is linear in parameters，even though the features are nonlinear functions of x
```

反馈前自行修正的版本

```text
matrix x
0 1 1
1 1 0
2 1 9

yes because the model is linear in parameters，even though the features are nonlinear functions of x
```

- 第一版按分点为 1/2，仍写成 [1, x]。同一变式在反馈前自行修正后 2/2。两版不重复计入测验总分。原题 Q1 首答仍为 1/2。
- (a) 1/1。每行按 [√x, 1, (x−1)²] 排列，三行均正确。(b) 1/1。明确指出对参数线性。可用 X 的一行乘参数列，自查能否还原原式。
- 本次为当场订正，kp04 仍待 12 月 13 日无提示换题复测。下一项为 kp06。

### 12 月 12 日晨测 · Q2（kp06，首答留白，转入引导）

自编题，限时 4 分钟，2 分。二分类模型的 logit z = 1.2，真实标签 y = 0。用 Sigmoid 算出类别 1 的预测概率，再求该样本的二元交叉熵。两项各 1 分，写步骤，两个结果各保留三位有效数字。

- 原话「说实话，这个我还真不会，是因为这个地方是空白的吗」。未提交步骤或结果，按无提示首答留白记 0/2。未报信心，不推定等级或实际用时。引导作答另列，不回填首答。
- 核查原库 kp06。12 月 7 日曾算对 σ(1.2) 的小数值和另一道二元交叉熵题。12 月 8 日有整题留白，12 月 9 日 Q7 得 2/2、Q8 公式正确但有效数字失分，12 月 11 日仍有相关留白。独立提取不稳，不能断定具体卡点。此次 (a) 与 12 月 7 日数值相同，后续无提示复测要换 logit 和标签。
- 下一步先引导区分原始分数 z、类别 1 的概率 p 和真实标签 y。先收 Q2(a) 的代入和结果，再做 (b)。kp07 与 Week 8 第 1.5 节尚无本轮完成记录。

- Q2(a) 引导中的概念检查。学生先问为什么不能将 logit 除以 10，又追问指数负号的作用。听过解释后回答「nb，如果变成了1+ez，那么就会出现一个事情，z越大，分母越大，所以就需要变成-z，就会出现e-z，此时分母就会越小」。能正确判断两种写法的分母变化，尚需补全概率变化并规范指数写法。概念检查不计分。待收 σ(1.2) 的计算与信心，再做 (b)。
- Q2(a) 引导后第一次计算提交「1.43」，未附过程和信心。结果超过概率上限。1/(1−exp(−1.2)) 的三位有效数字也为 1.43，符号误按为待核实的可能原因。请学生核对分母加号与指数负号，写明代入并重算，以 0.5 < p < 1 自检。首答记录不变。
- Q2(a) 核对公式后先发「0.767」，在收到本轮数值批改前自行更正为「0.769，说错了」。按本人说明记为口误，最终数值 0.769 正确（三位有效数字），不另算一次计算错误。未报信心、未展示步骤。记为引导后答对，原题无提示首答分不变。下一步用未舍入的 p = 0.7685247835… 引导辨认 y = 0 时真实类别的概率，再算交叉熵。
- Q2(b) 引导中的直觉检查（不计分）。真实标签 y = 1，A、B、C 给 Class 1 的概率分别为 99%、60%、1%。学生回答「Loss最大的肯定是C，最小的是A，因为他们的概率在这摆着呢」。最大、最小判断正确。还需检验能否根据 y = 0 选择真实类别概率并用自然对数计算。
- Q2(b) 引导后提交「1-p这个公式，-ln(1-p)

然后代入计算的话吗就是1.46」。公式与三位有效数字均正确。未报信心。Q2 两问引导后都算对，保留无提示首答 0/2，不据此上调掌握度。

### 12 月 12 日 · Q2-Retry（kp06，当场变式，首答 1/2）

自编题。z = −1.5，y = 1，求类别 1 概率和二元交叉熵，各保留三位有效数字。共 2 分，限时 3 分钟。
- 原答「可以算出来0.182，然后loss是0.201」。未展示计算过程，信心未报，实际用时未核实。
- (a) 1/1。p = 0.1824255…，三位有效数字 0.182 正确。(b) 0/1。y = 1，L = −ln(p) = 1.701413…，三位有效数字 1.70。0.201 恰好是同一预测在 y = 0 时的 Loss。可能把预测概率较大的类别当成了真实类别，或沿用了上一题的公式，尚不能确定具体原因。
- 下一步用短题单独检查能否从标签选择真实类别的概率。12 月 13 日再换 logit 和标签，收无提示公式、代入、结果与信心。
- kp06 选择题订正。给定 p = 0.9、y = 0，学生回答「B，因为这里是y=0，所以是-ln（1-p）」。选项和理由正确。原变式首答仍为 1/2。已能在有选项时选对 y = 0 对应的公式，仍需检查 y = 1 的独立判断。
- kp06 无选项检查。Class 0、1 概率分别为 0.15、0.85，y = 1。首条原答「because y=1, so the computing is -ln(0.85)」。提醒补齐数值后提交「0.163, 信心3」。公式和结果都正确，−ln(0.85) = 0.1625189… ≈ 0.163，信心 3/3。记为当场无选项检查通过，Q2-Retry 首答仍为 1/2，12 月 13 日仍要独立换题复测。

### 12 月 12 日 · Q3（kp07，首答 0.5/2，训练计分）

Softmax 闭卷复测。类别 A、B、C 的 logits 依次为 (1, 2, −1)，真实类别为 C。求三个概率和该样本的交叉熵，写出过程，最终结果保留三位有效数字。限时 4 分钟，共 2 分。未报信心，实际用时未核实。

- Q3(a) 首次提交「a能算出来，三个分别是0.259/0.704/0.035，相加差不多等于1」。学生做了概率和自检。
- 后续原答「softmax=eai/Ej eaj」「b的话，应该是-ln0.074 -ln0.704 -ln0.965」。
- (a) 0.5/1。将 Ej 理解为求和符号，方法正确。按官方样卷 A 部分 Q5 方法与数值各半的思路折算本次自编小题。三位有效数字依次为 0.259、0.705、0.0351。B 数值有偏差，C 只写了两位有效数字，原因待核实。
- (b) 0/1。把三项负对数相加，且用到了 1−p_C。单标签 Softmax 的交叉熵仅取真实类概率，C 为真时 L = −ln(p_C) ≈ 3.35。需区分归一化时对所有类别的求和与损失中用真实标签选取概率。
- 下一步用已知三个概率的题单独检验能否选择真实类别。隔天换 logits 复测完整步骤。

### 12 月 12 日 · Q3(b) 当场变式（kp07）

给定 A、B、C 的预测概率 (0.60, 0.15, 0.25)，真实类别为 B。学生原答如下，信心未报。
```text
-ln(0.15)=1.9001, so the class A and C is False
L=[0*ln(0.60)+ 1*ln(0.15)+0\*(0.25)]
```

- 选对真实类概率和简式 −ln(0.15)，标签系数 (0,1,0) 正确。展开式漏掉括号外的负号和 C 项的 ln。原始值为 1.897119984…，三位有效数字 1.90。未核实具体数值误差原因。
- 英文表达应区分模型预测 A 与真实标签 B。订正与原题首答分开记。下次复测同时检查负号、有效数字和类别选择。

### 12 月 12 日 · Week 8 第 1.5 节（kp14，开始讲解）

依据 [Week 8 AE Notes](https://github.com/semtm0051/2026_27/blob/main/Week_08/Notes/2026_SEMTM0051_Con03_AE.pdf) 第 6–10 页，尤其第 9 页 Figure 7。课堂简化例子：仅两张训练图 1、7，编码为 −2、+2。两个解码器在这两个点均完美重构，z = 0 时一个输出像手写数字，另一个输出模糊墨团。提问哪个解码器的训练重构损失更小，或两者相同，说明理由。已收到回答，直觉题不计分。后续区分重构与生成，强调低覆盖不保证解码合理，也不代表一定解码失败。

本节已准备对话内交互示例（work/visualizations/ae-latent-space.html）。滑动 z 查看两个解码器的输出，再选择并验证训练损失判断。两个解码函数为教学构造。演示测试结果不算学生作答。

- 学生在对话中回答「C，because他俩的还原度是一样的」。选择正确。还原程度相同限于训练图。两端都完美重构，因此训练重构损失均为 0，z = 0 处的输出没有对应训练样本直接约束。英文变式另见下方，未上调掌握度。
- 初次外置盘路径的内联读取报错。源文件保留在 T7，重新通过本线程的 Codex 可视化缓存引用。已收到交互状态，z = −0.8，预测两者相同，已验证。

### 12 月 12 日 · W8-1.5-Q1（kp14，英文首答 1/2）

以训练点 −2、+2 和探索点 −0.8 为例讲解重构误差，联系讲义 Figure 7，区分重构与随机生成。交互判断与英文首答分开记录。

自编题，2 分。A standard autoencoder reconstructs every training image of a shoe perfectly. When a student decodes a randomly chosen latent vector, the output looks nothing like a shoe. Does this contradict the zero training reconstruction loss? Explain why.

原答（未报信心）

> I think it's not true. When it's reconstruction, even though it has the clear picture or figures, you can't ensure the subspace has every subset to generate the very good pictures.

- 自编练习首答 1/2。结合后句理解为认为不矛盾，意识到完美重构无法保证任意潜在向量生成合理图像（1 分）。未说明训练损失仅对训练样本的编码计算，随机向量可能落到缺乏训练样本覆盖的区域（0 分）。英文措辞不另扣分。建议用 latent space、latent code 和 gap。
- 当前实验位置 z = −0.5，训练点 −2、+2。学生反馈「这个我还真不知道，你好像没讲」。记录为待补讲，保留原分，不额外扣分。

- 以固定模型比较两张与三张训练图。滑块探索只调用 Decoder。加入一张编码为 −0.5 的训练图，才有原图与该位置的输出逐像素比较。示意图 work/visualizations/ae-training-pairs.html，黑白像素的每图平方误差和等于错格数。先收中文理解检查，再独立英文换题复测。
- z = 1.3 的中文追问中，学生已正确解释“训练集里没有对应这个坐标的原始图片”，因此单独解码没有直接的重构损失项。接着追问输出不是 1 或 7 是否一律算错。用 ae-pixel-check.html 区分类别判断与输入图逐像素重构。先验证同一输出在不同起点下为何会有不同损失，再用英文复述。属于概念澄清，不另扣分。
- 口头追问「训练图 7 → 输出 1」。学生判断没有损失，理由中转为“输出一张数字 7”，同时正确指出仅给 Decoder 一个 z 且没有目标原图时不计算该项。题设切换还是概念混淆尚待确认。用同一输出 1 对照原图 7、完全相同的原图 1、仅给 z 三种情况。检查有目标时误差正值与零值的区别。信心未报，本次不另计分。

- 中文理解检查（不另计分）。学生回答「输出的数字是 7，但是比原图稍微歪了那么一点」「结果为 3，所以选 C」。正确识别了有原图且有 3 个黑白像素不同时，按每个差异格记 1 的总误差为 3。同一类别仍可有重构误差。信心未报，保留原英文首答及隔日复测。

### 12 月 12 日 · W8-1.5-Q2（kp14，英文变式首答 2/2）

Two autoencoders share the same encoder and reconstruct every training image perfectly. Their decoders produce different images for the same latent vector z. How is this possible?（自编 2 分，1–2 句英文，信心 1–3。）

> I think the two decoders only have to agree at the latent points the encoder actually produces from the training images. Anywhere else, nothing forces them to agree.

- 自编训练题 2/2，信心未报。能指出两个 Decoder 在训练图对应的编码处必须一致（1 分），训练重构损失不直接要求其他位置输出一致（1 分）。第二句可加 “the reconstruction loss does not directly require …” 以限定结论。保留 Q1 的 1/2。1.5 当场验证通过，12 月 13 日换题复测。

### 12 月 12 日 · Week 8 第 2.1 节（kp14，VAE 入门）

参考 AE Notes 第 10 页。交互示例 work/visualizations/vae-same-image.html 固定参数，普通 AE 编码为 2，VAE 用同一张 7 在均值 2、标准差 0.3 的高斯分布中重复采样，解码输入变化但目标图相同。只演示采样。下一步问训练时由 7 采样到 z = 1.8 却重构出 1，为什么与无原图时直接输入同一坐标的情况不同。已收到回答，见下。

> 我认为肯定还是会有 Reconstruction Loss 的。因为无论你怎么做，只要 Encoder 和 Decoder 阶段存在，就一定会存在 Reconstruction Loss。
>
> 至于为什么随机采样，比如我们上一节手动输入一个没有对应原图的坐标，情况会有所不同？这是因为原图上的坐标和当时那个随机坐标（或者说固定坐标）之间是有差距的

- 2.1 直觉检查，不另计分，信心未报。7 重构为 1 的结论正确。待辨析两点：仅运行编解码不等于已计算损失，重构误差比较原图与重构图，不直接比较两个潜在坐标。同一个 z = 1.8 可以用于有目标的训练，也可单独解码。
- 下一步：固定原图 7，比较两次重构，z = 2.0 输出 1，z = 1.5 完美还原 7。学生已用中文回答，见下。

> 这里的话应该是第1次采样的 Reconstruction Loss 比较大，因为它的输出并没有对应，与分布中心的距离比较大无关RL，尽管它完美还原了数字

- 当场判断正确，未报信心。第一次输出与原图不符，第二次完美重构。重构损失不直接按与中心的距离计算。用完整术语 Reconstruction Loss 避免与强化学习 RL 混淆。口头检查不另计分。

### 12 月 12 日 · Week 8 第 2.2 节（kp14）

同一张 7 的一维高斯分布示意，μ 表示中心，σ 是标准差，σ² 是方差。work/visualizations/vae-mean-spread.html。固定 μ = 2、将 σ 从 0.5 提高到 1，判断分布中心、分散程度和约 68% 的中心区间。

> 首先，中心肯定不会变化，因为中心都是 μ，而 μ 一直都等于 2。
>
> 采样得到的坐标会更加集中还是更加分散？这里我们可以看到 σ 是从 0.5 变成了 1，所以此时其实是更加分散，因为它把这个正态分布向两边扩展了。
>
> 大约 68% 的采样结果会落到哪个区间？我们可以这样算一下，大概就是（2 - 1, 2 + 1）这个区间，也就是左侧 2 - 1、右侧 2 + 1

- 三问均正确，区间写成等价表达式，端点为 1 和 3。建议考试时写出最终数值。连续分布在端点的概率为零。未报信心，互动检查不作为独立闭卷成绩。无新增错题。

### 12 月 12 日 · W8-2.2-Q1（kp14，首答 2/2）

自编英文题 2 分。A VAE encoder produces a Gaussian distribution with mean −1 and variance 0.36. Find the standard deviation and the central interval containing approximately 68% of the probability. 先收步骤、最终数值和信心 1–3。通过后衔接 2.3 重参数化。

> First, we can see the question: the mean is -1 and the variance is 0.36, so we can calculate the standard deviation as 0.6.
>
> To find the central interval, the left side is -1 - 0.6, and the right side is -1 + 0.6.
>
> 信心3

- ChatGPT（OpenAI Codex）评阅。英文首答 2/2，信心 3/3。标准差 0.6 正确，1 分。两端均写出正确等价算式，1 分。化简后为 [−1.6, −0.4]，数值端点由教师补出。卷面提醒见当日错题本 06，隔日复测 R6 后再评掌握度。

### 12 月 12 日 · Week 8 第 2.3 节（kp14）

重参数化，Con03_AE 第 11 页式 (8)–(10)。讲义 ζ 与演示 ε 均为标准正态噪声。work/visualizations/vae-sampling-step.html。先用 z = μ + σε 解释移动几个标准差，随后固定 ε 理解梯度。

课堂检查，已答，未计分。For μ = −1, σ = 0.6 and ε = −0.5, calculate z. Show your working. 收信心 1–3，讲透原理后另出英文闭卷变式。

> 首先，Z = μ + σ × ε。
>
> 已知：
> • μ = -1
> • 标准差 σ = 0.6
> • ε = -0.5
>
> 代入可得：
> -1 + 0.6 × (-0.5) = -1 - 0.3 = -1.3
> -1 减去 0.3，得出 -0.7

- ChatGPT（OpenAI Codex）记录。信心未报。公式、代入、第一行结果 −1.3 均正确，末句写成 −0.7。学生一度说“不是，我的意思是-0.7，你不是看到了吗”，后澄清“不是，我口误，答案就是-1.3，说错了”。最终答案 −1.3 与原算式一致。按口误记录，撤回数值错误判定。见当日错题本 07。
- 当场变式已答。保持 μ = −1、σ = 0.6，令 ε = −0.25。判断方向并算 z。

> -1+(0.6*-0.25)=-1-0.15=-1.15，向左，3

- ChatGPT（OpenAI Codex）评阅。代入、数值和方向均正确，信心 3/3。已讲方向检查后的即时变式，不另计闭卷分，隔日保留 R7。
- 2.3 反向传播。固定本次 ε = −0.25，说明 ∂z/∂μ = 1、∂z/∂σ = ε。已答课堂练习，L_rec 只经由 z 依赖 μ 和 σ。Given ∂L_rec/∂z = 4 and ε = −0.25, calculate ∂L_rec/∂μ and ∂L_rec/∂σ. Show your working. 收信心 1–3。

> 因为du/dz=1, so the dLree/du=dLree/dz=4
> 又因为dLree/dsigmoid=e, so it is -0.25

- ChatGPT（OpenAI Codex）记录。课堂练习，信心未报，未另计闭卷分。(a) 4 正确，但链式法则需要 ∂z/∂μ。(b) −0.25 对应 ∂z/∂σ，漏乘 ∂L_rec/∂z = 4。符号 σ、ε 和 L_rec 见当日错题本 08。隔日复测 R8。
- 当场变式已答。Given ∂L_rec/∂z = −6 and ε = 0.5, calculate ∂L_rec/∂σ. Show the full chain rule before substituting the numbers. 收信心 1–3。

- ChatGPT（OpenAI Codex）按两张照片分开记录。首答信心 3/3。∂z/∂μ = 1 和 ∂z/∂σ = ε = 0.5 正确。将上游梯度 −6 写成 6，末行写 (∂L_rec/∂μ)(∂z/∂σ) = (∂L_rec/∂μ)(∂μ/∂σ) = 6 × 0.5 = 3。
- 指出负号和路径问题后，第二张照片改为 −6 × 0.5 = −3，数值正确。未另报订正信心。仍写了 ∂μ/∂σ。求 σ 偏导时固定 μ 和 ε，路径为 σ → z → L_rec。见当日错题本 08，暂不判稳固。
- 已跳过的课堂检查，换符号区分两条路径。Let z = 2a + bε and L = L(z). Given ε = 0.5 and ∂L/∂z = −6, find ∂L/∂b. Write the chain rule before substituting. 收信心 1–3。

- 学生自述理解，选择跳过此题，未作答、不计分，不补填信心。首答及订正保留，隔日换题复测 R8。

### 12 月 12 日 · Week 8 第 2.4 节（kp14）

ChatGPT（OpenAI Codex）根据 Con03_AE 第 10–11 页式 (6)–(7) 引入 KL divergence。固定 μ = 2，σ = 0.01 时采样集中在 2 附近。区分图片重构误差与编码分布相对标准正态先验的 KL 项。课堂检查已答，原图被完美还原、像素误差为零，μ = 2、σ = 0.01。Can the total VAE loss be zero? Explain why. 收信心 1–3，再讲一维 KL 手算。

> 说实话，此时的 Reconstruction Loss 不一定会等于 0，但是能确定的是它一定会无限接近于 0，或者说会很小。
>
> 因为这个 σ 是 0.01，基本上做到了很小很小，就会导致它每次的正态分布都会控制在这个区域，相当于是作弊。
>
> 信心等级是 2

- ChatGPT（OpenAI Codex）评阅。直觉检查未另计闭卷分，信心 2/3。识别出小 σ 令采样集中。忽略题设逐像素完美重构，未直接回答总损失，未判断 KL。见当日错题本 09。
- 当场变式已答。固定原图 7、编码分布、先验及采样坐标 z = 2，只换 Decoder，A 完美还原 7，B 输出 1。Which loss term changes, and why? 收信心 1–3，之后进入 KL 手算。

> 首先，这里使用相同的 Encoder、相同的采样坐标和相同的标准正态先验，所以此时一个一个看，看一下 A，这里只有 KL 是发生变化的

- ChatGPT（OpenAI Codex）记录。原题模型名与选项均用了 A、B，无法确定“A”所指，不推定选项。信心未报，课堂辨析未另计分。明确说出的结论有误，两模型 KL 相等且均为正，变化的是重构损失。见当日错题本 09。
- 反向辨析已答。两次均逐像素完美还原同一张 7，先验均为标准正态。第一次 μ = 0、σ = 1，第二次 μ = 2、σ = 1。哪一项损失发生变化，为什么？收信心 1–3。

> 这次是两个输出图片都完美地还原了信息，所以 Reconstruction Loss 是没有变化的。
>
> 然后我们可以看一下它的 mu 和 sigma 是变化的，所以 KL 是变化的

- ChatGPT（OpenAI Codex）评阅。结论正确，两次逐像素完美重构，重构误差均为 0。只有 μ 从 0 变成 2，σ 始终为 1。课堂辨析，信心未报。见当日错题本 09。
- 2.4 一维 KL 手算。以标准正态为先验，KL = (μ² + σ² − ln(σ²) − 1)/2。上题两模型分别为 0 和 2。已答题。A one-dimensional VAE encoder outputs a Gaussian with mean 0 and standard deviation 0.5. The prior is standard normal. Calculate the KL divergence from the encoder distribution to the prior to three significant figures. Show your working. 收信心 1–3。

- ChatGPT（OpenAI Codex）核对官方样卷第 6 页 Formulae。倒数第二条是本节一维高斯 KL，最后一条为 ELBO。正式卷有公式表，具体条目未确认一致。KL 课堂手算与晚测中 q = N(0, 0.25) 的数值相同。课堂题已答，若随后独立晚测，换新数据检验，避免重复计作独立验证。

> 上面那个题我算的是-1.068

- ChatGPT（OpenAI Codex）记录。首答数值错误，未提交步骤和信心。改用 +ln(0.25) 会复现 −1.068，具体操作未确认。正确值 0.318（三位有效数字），核对 ln 前的负号和 KL 非负性。见错题本 10。
- 已答变式。For μ = 0 and σ = 0.4, calculate the KL divergence to a standard normal prior. Show the logarithm term and give your answer to three significant figures. 收信心 1–3。

> 这题是0.495，信心3

- ChatGPT（OpenAI Codex）记录。变式首答 0.495，信心 3/3，无步骤。若将 ln(0.16) 先舍入为 −1.83 会得到该值，实际按键未确认。保留精度得到 0.496290731874…，三位有效数字为 0.496。隔日优先检查 R10。
- 2.4 综合题已答。A VAE encoder outputs a Gaussian with mean 1 and variance 0.25. The prior is standard normal and the reconstruction loss is 0.2. Calculate the total VAE loss to three significant figures. Show the KL term and the final sum. 收信心 1–3。

- ChatGPT（OpenAI Codex）按手写照片记录。综合题首答，信心未报。正确写出 μ = 1、σ² = 0.25、重构损失 0.2、KL 与总损失公式。代入写 ½(1 + 0.25² − 1 − ln(0.25²))，随后写 ½(1 + 0.0625 − 1 − ln(0.625))，得到 KL = 0.26625，末行 0.2 + 0.266 = 0.466。
- 方差应整体代入两处 σ²。另有 0.0625 抄成 0.625 及提前舍入。正确 KL ≈ 0.81814718，总损失约 1.02（三位有效数字）。见错题本 11，隔日复测 R11。
- 2.4 变式已答。A VAE encoder outputs a Gaussian with mean 1 and variance 0.36. The prior is standard normal and the reconstruction loss is 0.2. Calculate the total loss to three significant figures. Show your substitution. 收信心 1–3。

- ChatGPT（OpenAI Codex）按手写照片记录。给出公式和检查提示后的变式。μ = 1，σ² = 0.36，L_rec = 0.2。学生自行划掉含 0.1296 的行，改为 KL = ½(1 + 0.36 − 1 − ln(0.36))，中间写 1.022，KL ≈ 0.691，L_total ≈ 0.891。代入和三位有效数字正确，信心未报。已提醒中间保留精度。保留原题首答，隔日换题确认。

### 12 月 12 日 · Week 8 第 3.1 节（kp14）

依据 Con02_AEs 第 35 页。以负期望对数似然为重构项时，标准 VAE 损失为 −ELBO。沿用上题数值说明最小化损失和最大化 ELBO 的关系。已答课堂检查。Model A has an ELBO of −0.891. Model B has an ELBO of −0.750 on the same input. Which model has the lower VAE loss, and why? 收信心 1–3，随后讲下界的由来。

> The Model B has lower ， because minimizing the VAE loss is equivalent to maximizing the ELBO.

- ChatGPT（OpenAI Codex）评阅。选择 B 和理由正确，未报信心。已讲后的直觉检查，不另计闭卷分。建议写明比较对象和数值，见当日错题本 12。
- 下界辨析，依据 Con02_AEs 第 35 页。log p(x) = ELBO + KL(q(z|x) ‖ p(z|x))，差距非负。区分真后验 p(z|x) 和先验 p(z)。已答题。Model B has an ELBO of −0.750. Could its log evidence for the same input be −0.900? Explain why. 收信心 1–3。

> We can see the ELBO is -0.75, so I think ln p(x) can be -0.9, because ln p(x) 是可以大于等于 ELBO 的，也就是说不能小于 ELBO。

- ChatGPT（OpenAI Codex）记录。规则说对，结论与数值比较矛盾。−0.900 < −0.750，差值 −0.150 不可能是非负 KL。课堂练习未计分，信心未报，见当日错题本 13。
- 当场变式已答。If the ELBO is −0.750, could ln p(x) be −0.600? Explain using the gap. 收信心 1–3。

> 这次是可能的。前面的全部撤回，这是可能的，因为 ln p(x) 大于 ELBO。
>
> KL 等于 ln p(x) 减去 ELBO，所以等于 -0.6 - (-0.75) = 0.15。
>
> 信心等级：3

- ChatGPT（OpenAI Codex）评阅。按最新回答，−0.600 > −0.750，差距 0.15 正确，信心 3/3。已讲解后的变式通过，原题数值不同，隔日复测 R13。
- 3.1 两处 KL 的比较对象。课堂检查已答。For the same example, ELBO = −0.750 and the reconstruction loss is 0.200. What is KL(q(z|x) ‖ p(z))? Show your working. 收信心 1–3。

> We can calculate the KL divergence: it's ln p(x) minus ELBO, so we get 0.15.

- ChatGPT（OpenAI Codex）记录。课堂检查，信心未报。给定 ln p(x) = −0.600。算出的 0.15 对应 KL(q(z|x) ‖ p(z|x))，题目要求 KL(q(z|x) ‖ p(z)) = −ELBO − L_rec = 0.750 − 0.200 = 0.550。公式选择错误，算术正确。见错题本 14。
- 当场变式已答。ELBO = −1.20, ln p(x) = −1.00, reconstruction loss = 0.50. Calculate the KL divergence between the approximate posterior and the prior. 先写公式再代入，收信心 1–3。

> Okay, we can say the question has the prior, so we will calculate the KL as total loss minus reconstruction loss. The total loss is 1.2, so we get 1.2 minus 0.5 equals 0.7.

- ChatGPT（OpenAI Codex）评阅。正确识别 prior，得到总损失 1.20，减去重构损失 0.50 得 0.70。课堂变式答对，未报信心，原题首答保留。英文表达可简写为 “The question asks for the KL divergence to the prior.” 隔日复测 R14。
- 3.1 公式表。解释期望对数似然等于负的重构损失。已答题。The expected log-likelihood is −0.40 and the KL divergence to the prior is 0.30. Calculate the ELBO. 收信心 1–3。

> We can see the expected log-likelihood is -0.4, so we can get the reconstruction loss is 0.4. We also can get  ELBO is 0.4 - 0.3, so ELBO equals 0.1.

- ChatGPT（OpenAI Codex）评阅。首答 0.1，信心未报。正确算出 L_rec = 0.4，代入 ELBO 时把期望对数似然换成了正的重构损失。ELBO = −0.4 − 0.3 = −0.7，亦可用 −(0.4 + 0.3) 验算。见错题本 15。
- 当场变式已答。The expected log-likelihood is −0.60 and the KL divergence to the prior is 0.20. Calculate the ELBO. 写一行算式并报信心 1–3。

> E=-0.60, so the Lrec=0.6, and the ELBO=-Lrec-KL=-0.6-0.2=0.8

- ChatGPT（OpenAI Codex）评阅。信心未报。重构损失、公式及代入正确，最后一步算式的结果缺负号。ELBO = −(0.6 + 0.2) = −0.8，总损失为 0.8。与上一题代入错误分开记录，见当日错题本 15。
- 当场检查已答。The expected log-likelihood is −0.35 and the KL divergence to the prior is 0.15. Calculate the total VAE loss and the ELBO. 收算式和信心 1–3。

> 哦哦，Ltotal=Lrec+KL=0.35+0.15=0.5
> ELBO=-Ltotal=-0.5

- ChatGPT（OpenAI Codex）评阅。算式、数值与符号均正确。讲解后的配对题当场通过，信心未报，保留之前两题的首答。隔日以 R15 复测。

### 12 月 12 日 · Week 8 第 3.2 节（kp14）

依据 Con02_AEs 第 29 和 43 页。重构时从 q(z|x) 采样，无条件生成时直接从先验 p(z) 采样，再用训练好的 Decoder。课堂检查已答。A trained VAE has a working decoder, but its encoder is unavailable. Can it still generate a new digit? Explain where z comes from. 收信心 1–3。

> 如果 encoder 坏掉了，只剩下 decoder 其实是可以直接生成的。因为 generation 这部分不需要 encoder 和原始图片，它只需要去生成。
>
> 它的生成过程首先就是直接从正态分布里进行随机抽样，所以可以直接把随机抽取出来的采样交给 decoder，就能直接生成了

- ChatGPT（OpenAI Codex）评阅。中文课堂检查，信心未报。判断正确，能说明无需原图或 Encoder，先采样再解码。表述可补充为从训练采用的先验 p(z) 采样，本课为标准正态。见当日错题本 16。
- 英文变式已答。A VAE was trained with a standard normal prior. A student samples z from N(5, 1) and passes it to the decoder. Does this follow the model’s prior sampling procedure? Explain in one or two sentences. 收信心 1–3，再进入 SAE。

> Yes, it is true, and it is passes it thorough the decoder.

- ChatGPT（OpenAI Codex）评阅。英文首答 Yes，信心未报。知道将 z 传给 Decoder，但未比较抽样分布与先验。N(5,1) 均值为 5，先验 N(0,1) 均值为 0，故答案为 No。见当日错题本 16。
- 当场变式已答。The prior is N(0,1). A student samples z from N(0,4), where the second parameter is the variance. Does this match the prior? Explain in one sentence. 收信心 1–3。

> Okay, but the value is false because it can't be distributed much to prior

- ChatGPT（OpenAI Codex）评阅。理解为不匹配，判断正确。没有说出均值相同、方差分别为 4 和 1，原因不完整。信心未报。已提示 “match the prior” 的用法。请学生用一句英文补出方差比较和信心，再进入 SAE。

> variance is not same，is 4 instead of 1.

- ChatGPT（OpenAI Codex）评阅。给出句首后已正确指出方差为 4，先验方差为 1。建议补全为 “because its variance is 4 instead of 1.” 未报信心，保留隔日复测 R16。

### 12 月 12 日 · Week 8 第 4.1 节（kp15）

按复习路线衔接 Week 9 SAE Workshop 第 0 和第 2 节。用二维隐藏层激活作为输入，十个特征的激活作为中间表示。区分可用特征总数与单个输入下实际激活的数量。课堂检查已答。A = [0,0,3,0,0,0,0,2,0,0]，B = [0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1]。Which representation is sparser, and why? 收信心 1–3。

> 我认为是 A 更稀疏，因为 A 里面只有两个被激活了，而 B 里面是每一个都被激活了

- ChatGPT（OpenAI Codex）评阅。判断及依据均正确，A 有 2 个非零激活，B 有 10 个。课堂理解检查，未报信心，无新增错题。

### 12 月 12 日 · Week 8 第 4.2 节（kp15）

以平面八个方向为例。二维输入可以有八个候选特征方向，过完备看特征数与输入维数，稀疏看单个输入激活了多少特征。课堂检查已答。An autoencoder has 2 input dimensions and 8 hidden units. For one input, all 8 hidden units are active. Is the hidden layer overcomplete? Is this activation vector sparse? Explain why. 收信心 1–3。

> That's a great question.
>
> Yes, this hidden layer is overcomplete because the hidden dimension is larger than the input dimension (more than the input dimension). So it's overcomplete, and we can say that.
>
> We can see it has eight hidden units that are active, so it has an activation vector. But so, I don't think it is sparse, even I think it is dense.

- ChatGPT（OpenAI Codex）评阅。课堂两问均正确，信心未报。8 > 2 表示过完备，8 个单元全部激活说明本次向量稠密。英文精简建议见当日错题本 17，未计作概念错误。

### 12 月 12 日 · Week 8 第 4.3 节（kp15）

依照 SAE Workshop 第 0、2 节介绍特征叠加。二维空间中三个候选特征方向 (1,0)、(0,1)、(1,1)，偏置为 0。两种激活 A = (2,2,0)、B = (0,0,2) 都能重构 (2,2)。已答题。If both representations reconstruct the input perfectly, which one uses fewer active features, and why? 收信心 1–3。

> If you want representation to be sparse, I think representation B is better, because we can see that feature 1 has 0 and feature 2 has 0, while feature 3 has 2.
>
> So non-activation is more than activation, meaning representation B is adapted to be sparse.

- ChatGPT（OpenAI Codex）评阅。正确指出 B 只有第 3 个特征激活。可直接对比 B 的 1 个非零值和 A 的 2 个。零值占多数并非通用判断标准。未报信心，见当日错题本 18。

### 12 月 12 日 · Week 8 第 5.1 节（kp15）

按 SAE Workshop 第 3 节区分 L0 非零个数和 L1 绝对值之和。固定上一题的表示和解码器，重构误差同为 0，λ = 0.1 时两者损失分别为 0.4、0.2。课堂检查已答。For C = (5,0,0) and D = (1,1,0), which vector is sparser and which has the smaller L1 norm? 收算式与信心 1–3。

- ChatGPT（OpenAI Codex）按手写照片记录。课堂练习三问均正确，信心未报。(a) 选 C，写出 C 有更多未激活项、D 有两项激活。(b) C 的 L1 = 5，D 的 L1 = 1 + 1 = 2，选 D。(c) C 的 L0 = 1，D 的 L0 = 2，L1 均正确。英文用词提醒见当日错题本 19。
- 5.1 λ 与重构质量的取舍。自编例子，固定 C 和 D，假设同一输入的重构误差分别为 0.10、0.40。λ = 0.05 时总损失为 0.35、0.50。已答题。If λ increases to 0.20, which representation has the lower total SAE loss? Show both calculations. 收信心 1–3。

- ChatGPT（OpenAI Codex）按手写照片记录。L_SAE(C) = 0.1 + 5 × 0.2 = 1.1，L_SAE(D) = 0.4 + 2 × 0.2 = 0.8。选 D 正确，信心未报。公式补明 L1 下标，解释可比较惩罚节省 0.60 与重构损失增加 0.30，见当日错题本 20。

### 12 月 12 日 · Week 8 第 5.2 节（kp15）

依据 SAE Workshop 第 4 节与 Exercise 4.1。演示 k = 1 时 C 不变，D 的两个 1 并列，只保留其中一个。课堂检查已答。Apply TopK with k = 2 to [0.4, 3, 0.2, 1.5, 0.7]. Write the full output vector in the original order. 收信心 1–3。

> If we apply TopK sparsity with k equal to 2, we can see that f equals... we need to choose the two largest numbers, which are 3 and 1.5. So f equals 3 and 1.5.

- ChatGPT（OpenAI Codex）评阅。正确选出 3 和 1.5，未写出完整的五维激活向量。第 2、4 个特征保留，其他位置清零，得到 [0,3,0,1.5,0]。信心未报，见当日错题本 21。
- 变式已答。Apply TopK with k = 2 to [0.6,1.2,0.1,0.8,4]. Write the full output vector. 收信心 1–3，通过后接死特征。

> [0, 1.2, 0, 0, 4]

- ChatGPT（OpenAI Codex）评阅。第 2、5 个位置保留，其他项置零，完整向量正确。讲解后的变式通过，信心未报，隔日复测 R17。

### 12 月 12 日 · Week 8 第 5.3 节（kp15）

按 SAE Workshop 第 2 节的评价指标，区分单样本未激活和整个评估集上从未激活。假设评估集只有三行，A = [0,1.2,0,0,4]，B = [2,0,0,0,1]，C = [0,0.8,0,3,0]。已答题。Which feature is dead on this evaluation set, and why? 收信心 1–3。

> F3 is a dead feature because in Figure A, B, or C, it is not active.

- ChatGPT（OpenAI Codex）评阅。判断与依据均正确，F3 在整个评估集的激活为 (0,0,0)。信心未报。英文精简建议见当日错题本 22。

### 12 月 12 日 · Week 8 第 5.4 节（kp15）

依据 SAE Workshop 第 5.2 节。F2 在 A 和 C 激活，单凭原表不能判断具体含义。可在带标签的测试集中比较不同数字的激活率。课堂假设数据，F2 在 100 张 7 中激活 92 次，在 100 张 1 中激活 90 次。已答题。Does this evidence support the claim that F2 is specific to the digit 7? Explain why. 收信心 1–3。

### 12 月 13 日 · Week 8 第 5.4 节作答（伦敦时间）

> 不能，因为 F2 在数字 7（92/100）和数字 1（90/100）上的激活率几乎一样，缺乏特异性，说明它捕捉的更可能是两者共有的笔画特征（如竖线或斜线），而不是专门识别数字 7

- ChatGPT（OpenAI Codex）评阅。中文课堂检查正确。指出两组激活率仅相差 2 个百分点，不能据此认定 F2 对 7 有特异性。共同笔画属于待检验假设。无新增错误，信心未报，未计入闭卷成绩。

### 12 月 13 日 · Week 8 综合闭卷测试（自编，非官方样卷）

6 题 20 分，建议净作答 25 分钟，英文手写，一次一题，交卷附信心 1–3。可用样卷公式表和科学计算器，不翻笔记和聊天。记录首答，讲解及订正另记。Q1 AE 潜在空间 2 分，Q2 VAE 采样与生成 3 分，Q3 重参数化和梯度 4 分，Q4 KL 和 ELBO 4 分，Q5 SAE 稀疏性和损失 4 分，Q6 死特征与可解释性 3 分。

- W8-Test-Q1 已答，2 分。A standard autoencoder reconstructs every training image perfectly. A student picks two encoded training images, takes the midpoint of their latent vectors and decodes it. Must the output look like a realistic image? Explain your answer in terms of the training objective.

- 12 月 13 日凌晨收尾。按学生睡醒后再答的要求，保留已发 Q1，不另换题，不提示也不提前计时。12 日晚测与 Week 8 专项是不同试卷，不外推成绩。ChatGPT（OpenAI Codex）已调整 13 日时间表。

### 12 月 13 日上午 · Week 8 专项闭卷作答

**ChatGPT（OpenAI Codex）记录。** 本轮一次一题。保留每题首答和信心，六题交齐后统一反馈、核分并记入当日错题本。未报告实际净用时。

#### W8-Test-Q1 首答 · 2 分

> Yes, I think it must. The output must look like a realistic image, because this judgment is how it looks like the original training image.

文字首答信心未报。学生在未获提示或批改前主动要求重答，手写版已交。文字首答 0/2，手写 1/2，不累加。

#### W8-Test-Q2 · 3 分 · 已交

A VAE with a one-dimensional latent space and a standard normal prior has been trained on handwritten digits.

(a) For a given image, the encoder returns a mean of −2 and a standard deviation of 0.5. The sampled noise is ε = 1.2. Calculate the latent value z. Show your working. [1 mark]

(b) How would you generate a new digit without an input image? State the distribution you would sample from and what you would do with the sample. [2 marks]

### 12 月 13 日 · Week 8 专项统一批改

ChatGPT（OpenAI Codex）按两张手写照片批改，自编卷。原答按可见内容转录，划掉的笔迹不计。首答 13.5/20（67.5%），手写提交版 14.5/20（72.5%）。Q1 右侧圈 2 可能为信心或分值，未确认。其余未报信心，净用时未知。本次允许样卷公式表和计算器，Q4 给 KL 公式，Q5 在作答期间按学生提问补发 SAE 损失公式，未给 TopK 规则或概念答案。未单独验证这些公式的默写。不得将专项分数外推整卷。

- Q1（2 分）文字版见上。手写 “Not. because the gap ... between latent space and other latent space maybe is empty, which result in the output maybe is a unclear figure.” 能指出空洞，缺少训练目标的约束范围。
- Q2（3 分）z = −2 + 1.2 × 0.5 = −1.4。手写 “First, we get a point from the standard normal distribution, then let value z input the decoder that has trained, which output a new figure.” 得 1 + 2。
- Q3（4 分）解释重参数化，已知 ∂L_rec/∂z = −8、ε = −0.25 求 μ、σ 两个梯度。手写 z = μ + σε，ε ∈ N(0,1)，未写原因。写出 ∂z/∂μ = 1、∂z/∂σ = ε，得到 −8 和 2，σ 路径正确。得 1 + 2。
- Q4（4 分）μ = 0.5、方差 0.64、重构损失 0.30。代入正确，KL = 0.168。ELBO = −L_rec − KL = −0.3 − 0.168 = 0.132。移除 KL 的影响写 “I can't.” 得 2 + 0.5 + 0。
- Q5（4 分）f = [0.2,1.5,0,0.8,0.5]，L_rec = 0.3，λ = 0.2。L0 = 4，L1 = 3，L_SAE = 0.9，TopK(2) = [0,1.5,0,0.8,0]。“L1 is All number add together, and calculate. But TopK is just choose some number that to activates.” 得 1 + 1 + 1 + 0.5。
- Q6（3 分）A–E 四列特征依次为 [0.8,0,0,0.2]、[0,0,0.7,0.5]、[0.6,0,0.3,0]、[0,0,0,0.9]、[0.4,0,0.5,0]。判断 Feature 2 每行均为零。“Because dead feature means it is unuseful ... the L1 is too heavy.” 解释性检验写 “I cant.” 得 1 + 0.5 + 0。

[分项判分依据、英文修正和复测题](error_bank_2026-12-13.md)。12 日错题本末尾已标记相应考点的换题表现。下一轮按 13 日计划的延迟预案，保护午餐和 14:00–17:00 完整模考。未学完的内容及见过的题另注，不提前讲解模考原题。

### 12 月 13 日下午 · Week 9 Attention（kp18）

学生要求跳过 Q1 补讲后的两个中文问题，保留 D1 复测，不记零分。按 Week 10 Workshop 第 3.3 节，用词典查询类比说明 Q、K、V 和加权求和。课堂检查已答。If the queries and keys stay the same but the values change, will the attention weights change? Why? 收信心 1–3。

**16 点后确认**　保留原教学顺序、讲解和独立练习，各轮起止时间可随进度顺延。

> 刚刚你说的 query, key and value，假设这些现在全都不变，但是这个 value 发生了改变，是吗？
>
> 如果 value 发生改变的话，那就是提供的信息发生改变了，那么它会影响到 attention 的 attention weight Because query, key and value, all of this is the attention weight

- ChatGPT（OpenAI Codex）记录。能指出值向量改变了传递的信息，但把注意力权重和输出混淆，信心未报。已用 work/visualizations/attention-value.html 比较这一层固定 Q、K、掩码和缩放时的权重和输出。见 13 日错题本 07。
- 当场变式已答。固定原有 75%、25% 权重所对应的 Q、K 和其他条件，仅将词 A 的值从 4 调到 8，词 B 的值保持为 8。What are the new attention weights and the output? 收算式和信心 1–3。

> 我们可以看到它的两个 attention weights 是 75% and 25%，and the last attention output is 8 × 0.75 + 8 × 0.25

- ChatGPT（OpenAI Codex）评阅。原话乘号已规范排版。两项权重和加权和均正确，未报信心。老师补出最终数值 8。两个值相同且权重和为 1 时可用此性质自查。保留 D6 独立复测。
- 下一步为未缩放点积。先示范 q = (1,2) 与 k = (3,1) 得 5。已答题。Given q = (1,2), k_A = (2,0) and k_B = (0,2), calculate the two raw dot-product scores. Which key receives the higher score? 收算式和信心 1–3，再接缩放和 Softmax。

> (a) 2+0=2
> (b) 0+4=4
> (c) Kb

- ChatGPT（OpenAI Codex）评阅。2.1 点积三问均正确，分数为 2、4，K_B 较高。信心未报。无新增错题。
- 2.2 Scaling。用上述两个二维 Key 示范原始分数除以 √d_k，解释保持排序、缓解 Softmax 饱和。课堂检查已答。A query attends to three keys. Each key has four components. The raw scores are [2, 4, 6]. What are the scaled scores before softmax? 收算式与信心 1–3。

> 1. dk=3
> 2. 根号下3=1.73 scaled scores=[2/1.73, 4/1.73, 6/1.73]=[1,15, 2.31, 3.47]

- ChatGPT（OpenAI Codex）评阅。会除以 √d_k，但把 Key 数量 3 当成每个 Key 的维度 4。三个分数由同一错误带出，信心未报。见当日错题本 08。
- 当场变式已追问。A query attends to two keys, each with nine components. The raw scores are [3, 6]. Find d_k and the scaled scores. 收信心 1–3，随后进入 Softmax。

> 你说这个dk是多少，是不是2

- ChatGPT（OpenAI Codex）记录。学生试探性提出 2，未提交缩放结果，信心未报，不另计分。两行各九个分量，d_k = 9，分母 3。已示范 [3,6] / 3 = [1,2]。继续辨析只增加 Key 数量时 d_k 是否改变，再接 Softmax。

#### 12 月 13 日 · W9-2.2 独立变式（2 分）

Four keys, each with 16 components. Raw scores [8, 12, 4, 16]. Find d_k, explain why and calculate the scaled scores.

> dk=16，因为这个raw attention scores只是K值算出来之后的结果，一共有4行，但是每行是16列，所以是dk=16
>
> [2, 3, 1, 4]

- ChatGPT（OpenAI Codex）评阅。自编变式首答 2/2，信心未报。正确辨认 K 的形状为 4 × 16 并据此选 16（1 分），缩放结果全部正确（1 分）。补充术语，原始分数来自 q 与各 Key 的点积。卷面可写明除以 √16 = 4。保留 D7 隔日复测。
- 2.3 Softmax。沿用上述缩放分数，示范第一项权重。已答题。Calculate the attention weight of the fourth key to three significant figures. Show your working. 收信心 1–3。

> 0.0871
> 0.237
> 0.0321
> 0.644

- ChatGPT（OpenAI Codex）评阅。第四项和额外给出的三项均正确，三位有效数字正确。舍入后合计 1.0002，属正常舍入误差。未展示过程，信心未报。无新增计算错误。
- 2.4 Weighted Sum。沿用学生提交的四个近似权重，Value 向量依次为 [1,0]、[0,1]、[2,1]、[0,2]。示范第一分量 0.1513。已答题。Calculate the second component of the attention output. Show your working. 收信心 1–3。

> 1 0
> 0 0.237
> 2 0.0321
> 0 1.288

- ChatGPT（OpenAI Codex）评阅。所问第二列的四项乘积全对，未给出总和。左列与原始 Value 第一列一致，可能仅为对照，未就此扣分。沿用题中已舍入的权重，第二分量为 1.5571，完整输出 [0.1513,1.5571]。信心未报，见当日错题本 09。
- 变式已答。Given attention weights [0.25,0.75] and value vectors [4,2] and [2,6], calculate the full attention output. 收两列算式和信心 1–3。

> ok
> W*V=
> 1 0.5
> 1.5 1.5
>
> Output=[2.5, 2]

- ChatGPT（OpenAI Codex）评阅。信心未报。已自行按列相加，第一分量正确。第二行右侧 0.75 × 6 应为 4.5，导致第二分量错误，加法不重复扣分。逐行加权表为 2×2，WV 为 1×2 的 [2.5,5]。见当日错题本 09。
- 即时检查已答。Given W = [0.4, 0.6] and value vectors [5, 2] and [1, 4], calculate WV. Show both component calculations. 收信心 1–3。通过后做从 Q、K、V 开始的完整计算。D8 留作延迟复测。

> 2 0.8
> 0.6 2.4
>
> Output=[2.6, 3.2]

- ChatGPT（OpenAI Codex）评阅。四项乘积和两列求和均正确，信心未报。2.4 即时检查通过，D8 保留。
- 完整计算已答（自拟 10 分）。Q = [1,2,0,1]，K = [[2,0,1,0],[0,1,1,2],[1,0,2,-1]]，V = [[2,1],[1,3],[4,2]]。依次求 d_k 和原始分数（3）、缩放分数（2）、Softmax 权重（2）、最终输出（3）。权重与输出保留三位小数，中间保留精度。收信心 1–3。

> (a)dk=4, because the K's column is 4.
> K1=[2 0 1 0]
> K2=[0 1 1 2]
> K3=[1 0 2 -1]
> So the QKt=[2 4 0]
> (b)根号下dk=2, so the scaled attention scores= [1 2 0]
> (c)2.72+7.39+1=11.11, so the a1=2.72/11.11= 0.245, a2=7.39/11.11=0.665, a3=1/11.11=0.09
> (d) a=[0.245 0.665 0.09]
> the final attention output vector=
> 1: [0.4895 + 0.6652 + 0.3601]=1.515
> 2:[0.2447 + 1.9957 + 0.1801]=2.421
>
> the final attention output vector=[1.52, 2.42]

- ChatGPT（OpenAI Codex）评阅。2.5 给公式后独立首答，信心未报。自拟练习 9.5/10，分项 3、2、2、2.5。已正确区分 3 个 Key 和每个 Key 的维度 4。方法和分量都正确，末行精度与题意不符，详见错题本 10。D7、D8 保留。
- 3.1 Self-attention 与 Cross-attention。检查题已答。A translation model uses the English words generated so far as queries and the original Chinese sentence as keys and values. Is this self-attention or cross-attention? Explain why in one sentence. 收英文理由和信心 1–3。

> I think it is Cross-Attention because this model uses English and original Chinese, so these are two languages, and the key and the value need cross-attention.

- ChatGPT（OpenAI Codex）评阅。自拟题 1/2，信心未报。判断正确，理由只提语言数量，缺少 Q 与 K、V 分别来自哪个序列。已讲解同语言摘要反例。见错题本 11。学生说这是最后一题，本轮在此暂停。下次先用 D10 复测来源判断，再进入 3.2 Causal Masking。

- Week 9 · 3.1 按学生要求重讲后，D10 当场变式。输入为同一条混合语言序列 “I really 喜欢 eating 苹果.”，题干明确 Q、K、V 都由该序列计算。

> I think this is a cross-attention because the query is from the one language, and the key and the value are from the other language.

- ChatGPT（OpenAI Codex）评阅。0/2，信心未报。已尝试看来源，却自行按语言拆分单条序列。用 eating 查询 苹果 说明可以跨词、跨语言而仍属于同序列。见当天错题本 11。
- D10b 已答。A model encodes an English headline as X and an English article as Y. Q = XW_Q, K = YW_K, V = YW_V. Which type of attention is this, and why? 先标 Q、K、V 的来源，再用一句英文作答，信心 1–3。

> 首先 Q 是来自 X，然后 K 和 V 是来自 Y，so this is Cross-Attention, not self-attention, because it has X and Y (this is a different area).

- ChatGPT（OpenAI Codex）评阅。D10b 重讲后即时变式 2/2，信心未报。判断与来源各 1 分。中文已明确 Q 来自 X，K、V 来自 Y。英文 “different area” 不准确，改用 “different input sequences”。保留 D10 的 0/2，待隔日无提示复测。
- 3.2 Causal Masking 入门。用 I / like / apples 说明并行训练时如何避免提前看到答案。遮罩在 Softmax 前把未来位置的分数设为负无穷。已答题：For a query at position 2, the scaled scores for positions 1–4 are [1, 2, 4, 3]. Apply the causal mask. Write the scores before softmax and explain why. 收信心 1–3。

> If for the query at position 2 we need to apply causal masking, so the 1 2 4 3 will be 1 2 负无穷 负无穷

- ChatGPT（OpenAI Codex）评阅。3.2 首答 [1, 2, −∞, −∞] 正确，保留当前位置，未说明 3、4 属于未来位置以及遮挡目的。按漏写解释记录，信心未报。
- 3.2 第二题已答。Apply softmax to [1, 2, −∞, −∞]. Show the denominator and give all four attention weights to three decimal places. 收信心 1–3。

> 1. 分母=2.718+7.389+0+0=10.107
> 2. 2.718/10.107=0.269，7.389/10.107=0.731，0，0
> 3. 3

- ChatGPT（OpenAI Codex）评阅。遮罩后 Softmax 2/2，信心 3/3。给出公式后独立算对分母、四个权重，无新增概念或计算错误。近似值可用 ≈。D11 英文解释仍待复测。
- 3.3 逐行 Softmax。示范两行 [[3, −∞], [1, 2]]。已答题：The scaled attention scores are [[0,3,5],[2,0,4],[0,1,0]]. Apply a causal mask, then compute the row-wise softmax. Show both matrices and round the weights to three decimal places. 自拟 4 分，收信心 1–3。

> (a)
> 0 - -
> 2 0 -
> 0 1 0
> (b)
> 1 0 0
> 0.117 0.016 0.867
> 0.212 0.576 0.212

- ChatGPT（OpenAI Codex）评阅。3.3 自拟题首答 3/4，信心未报。按短横线表示 −∞ 计 (a) 1/1，考试需写全。(b) 2/3，第一、三行正确，第二行恰好是未遮罩 [2,0,4] 的 Softmax。见当日错题本 13。
- 即时变式已答。If the third score in row 2 changes from 4 to 100 before masking, will the attention weights in row 2 change? Explain why in one sentence. 收信心 1–3。

> 这里先不管该是多少，它最后都是一个 2、0、负无穷。所以到时候算的时候，依旧是 e 的二次方加上 e 的零次方，加上 e 的负无穷次方

- ChatGPT（OpenAI Codex）评阅。讲解后即时变式原理正确，能指出遮罩后整行和 Softmax 分母不变。英文答卷开头可直接写 No。信心未报，保留原题 3/4，D12 待独立复测。
- 3.3 多个 Query 的加权求和。使用已舍入的 A = [[1,0,0],[0.881,0.119,0],[0.212,0.576,0.212]]，V = [[2,0],[0,2],[1,1]]。示范首行。已答：Calculate the second and third rows of the attention output AV. Show your working. 收信心 1–3。

> 1.762  0.238
> 0.636 1.364

- ChatGPT（OpenAI Codex）评阅。示范第一行后，学生独立给出第二、三行，按题中已舍入权重，四项结果全部正确。未展示题目要求的步骤，信心未报。见错题本 14。
- 3.4 Multi-Head Attention。各头独立投影 Q/K/V，同一位置按特征维拼接，再乘输出投影矩阵。已答：Two heads each produce a 3 × 2 matrix. For token 2, their outputs are [1.762, 0.238] and [0.4, 1.6]. Before the output projection, write the concatenated vector for token 2 and state the shape of the full concatenated matrix. 收信心 1–3。

> concat = [1.762 0.238 0.4 1.6]
> 就是一行的这样的matrix
> 信心2

- ChatGPT（OpenAI Codex）评阅。3.4 自拟题首答 1/2，信心 2/3。(a) 第二个 token 的拼接向量正确，1/1。(b) 未给出完整矩阵形状，0/1。“一行”可以准确描述 (a)，不推断学生明确把整张矩阵判为一行。见当日错题本 15。
- 3.4 即时变式已答。Three heads each produce a 5 × 2 matrix. Before the output projection, what are the shapes of (a) one token’s concatenated row and (b) the full concatenated matrix? 收信心 1–3。

> 30
> 5*6

ChatGPT（OpenAI Codex）评阅。3.4 即时变式 1/2，信心未报。按答题顺序，(a) 30 是整张矩阵的元素总数，单个 token 的行形状应为 1 × 6。三个头各提供两个分量。(b) 完整矩阵 5 × 6 正确。

**3.4 再测 · 4 个头各输出 8 × 3，求单个 token 的形状、完整矩阵形状和元素总数。**

> (a) 12
> (b) 8*12
> (c) 96

ChatGPT（OpenAI Codex）评阅。按单个向量维度计，课堂概念 3/3，信心未报。12 表示 12 维，答矩阵行形状建议明确写 1 × 12。完整形状和元素数均正确。保留之前两次 1/2 和 D13 隔日复测。
- 3.4 Output Projection 两问已答。The concatenated matrix has shape 8 × 12. We want 6 output features per token. If Y = Concat · Wᴼ, what are the shapes of Wᴼ and Y? 收信心 1–3。

### 12 月 14 日 · Week 9 · 3.4 输出投影
> 我知道了，所以那题是12*6的这样的排布

ChatGPT（OpenAI Codex）评阅。提示后答对 (a)，输出投影矩阵为 12 × 6。未报信心。(b) 作答记录如下。已将晨读册转为 EPUB，增加中文口述索引及自测答案的双向链接。

> 8*16对吗

> 不是，就是8*6，我输错了

ChatGPT（OpenAI Codex）记录。学生在讲评后澄清原意为 8 × 6，原消息 8 × 16 归为输入笔误，不计为概念错误。保留原文与澄清顺序。未报信心。每个 Token 对应一行，每列权重生成一个特征，故 (8 × 12)(12 × 6) = 8 × 6。此项不作为独立复测证据。
- 原即时变式留作日后抽查，未计分。If Concat has shape 5 × 12 and Wᴼ has shape 12 × 4, what is the shape of Y? 收信心 1–3。

### 12 月 14 日 · Week 9 · 3.5 Positional Encoding
课堂题。The cat chased the mouse / The mouse chased the cat. 无位置编码、无掩码，问 chased 的输出是否改变，及位置编码的作用。

> 它不会不同，因为它是中间的这个词，它的位置加的这个权重是一样的，也就是加的 positional encoding 是一样的。
>
> The big question: why is positional encoding necessary?
>
> 因为句子通过不同的顺序能表达不同的意思，包括主语、谓语、宾语这些，顺序不同表达的意思也不同。而把 positional encoding 的权重加进来，就可以确定这个单词的位置

ChatGPT（OpenAI Codex）评阅。自拟概念练习 1.5/2，信心未报。(a) 结论正确，所给理由与无位置编码的条件冲突，0.5/1。(b) 说明词序改变语义、编码提供位置信息，1/1。加法式位置编码用 position vector，注意区分 attention weight。见当日错题本 02。
- 即时变式已答。Now add positional encodings to the two original sentences. Is the output for “chased” guaranteed to stay the same just because its position is unchanged? Why? 收英文理由与信心 1–3。

> 一定相同，因为chased 这个位置的positional encoding的权重是一样的

ChatGPT（OpenAI Codex）记录。即时变式判断错误，信心未报。已注意到 chased 的位置向量相同，但把第一层 Query 相同推成输出必然相同。加入位置编码后，换位的词与不同位置配对，K、V 可能改变，注意力输出可能不同。前一题 1.5/2 独立保留。
- 3.5 追问按学生要求跳过，未作答，不扣分，不作为掌握证据。假设第 2、5 位权重都为 0.4，cat 和 mouse 对应标量值为 10 和 2，其他词贡献为 0。交换两词后两个输出各是多少？收信心 1–3。

- ChatGPT（OpenAI Codex）记录。学生说“这题过，我会了已经”。3.5 原答保留。3.6 参照 W09 Notes 第 22–25 页，区分 Self-Attention 跨位置整合与共享 MLP 逐位置处理。已答。A Transformer block processes five tokens. Does the feed-forward network use five different sets of weights? Explain how it processes the tokens. 收信心 1–3。

> 并不是哦，FFN是让同一层共享同一个FFN的权重参数，输入输出不同，但是不会直接读取其他token向量

ChatGPT（OpenAI Codex）评阅。3.6.1 FFN 中文概念首答 2/2，信心未报。正确指出同一层各位置共享参数、逐位置独立运算。措辞提醒：输入不同，输出可以不同，也可以相同。先前注意力层带来的上下文已包含在当前向量里。英文独立表述待验证。
- 3.6.2 Residual Connection · W09 Notes 第 25–26 页。忽略归一化，讲解 y = x + F(x)，恒等路径和梯度。待答：A residual block receives x = [4, −2, 1] and its FFN returns [0, 0, 0]. Ignoring layer normalisation, what is the block output? Explain one benefit of the shortcut during backpropagation. 收英文理由及信心 1–3。

### 12 月 14 日 02:06 后 · 睡前收尾与续学

学生希望睡前收尾 Transformer，睡醒后再学 CNN、RNN，并征询 08:30 起床的建议。指 14 日复习日，15 日 09:15 正式考试。ChatGPT（OpenAI Codex）建议优先休息，约 09:30 起床，若 08:30 自然醒可提前。起床时段仍为建议，原 10:00 提醒暂未改动。若 08:30 起，建议 09:00 CNN、09:50 RNN，10:45 按原计划模考，CNN 第二轮放在纠错时段。若 09:30 起且两门都先学，建议 10:00 CNN、10:50 RNN、午餐后 12:00–15:00 完整模考。按实际起床和开练时间衔接，保留完整三小时及批改。未确认新模考时间。

3.6.2 用交互图（work/visualizations/residual-connection.html）演示 F(x) = ax 的前向与反向，可开关捷径。原题未交，换题验证。3.6.3 LayerNorm 对单个词元的特征归一化。3.7 固定每头维度，完整注意力分数矩阵有 n² 项。3.8 闭卷综合检查待做，不以讲解代替独立作答。睡醒后先从 CNN 卷积开始，保留参数量和感受野第二轮，RNN 含梯度问题与 LSTM。

### 12 月 14 日凌晨 · 3.6.3 与 3.7 交互讲解

ChatGPT（OpenAI Codex）记录。用 I love cats 的单行特征变化展示 LayerNorm 的归一化范围，再将整句从 3 个 token 扩到 6 个，观察单头完整自注意力的配对数。示例保存在 work/visualizations/token-layernorm.html 和 attention-pairs.html。3.8 待答变式，输入 5 × 4 扩到 10 × 4，保持原五行数值和 LayerNorm 参数不变，判断原行的 LayerNorm 输出是否变化并计算完整注意力分数数量。未交、未计分、信心未报。3.6.2 梯度理由也待独立验证。

### 12 月 14 日凌晨 · 3.8 首答

> 第一个 token 的 LayerNorm 输出不会变，LayerNorm 是对每个 token 单独做的，只在它自己的特征维度上算，不会跨 token 去算。full self-attention 里，每个 token 都要和所有 token（包括它自己）算一次相似度。

ChatGPT（OpenAI Codex）评阅。3.8 中文首答 (a) 2/2，直接输入与参数固定，逐 token 沿特征维归一化，理由正确。(b) 理解每个 Query 都与全部 Key 配对，含自身。原题要求的前后分数个数、倍数均未写，待补，暂不结算总分。信心未报。

### 12 月 14 日凌晨 · 3.8 补答

> Before: 5² = 25. After: 10² = 100. The number increases by a factor of 4, because attention cost scales quadratically with sequence length.

ChatGPT（OpenAI Codex）评阅。提醒补齐三项数值后，(b) 英文补答 2/2。固定每头维度，单头完整自注意力分数个数为 25 和 100，倍数为 4。3.8 分两次完成，共 4/4，信心未报。保留首次漏写记录，隔日换题复测。 睡醒后按约先学 CNN、RNN。

### 12 月 14 日 10:55 · 先学再考

> 先不考试了，把没学的先学了在考试吧

ChatGPT（OpenAI Codex）记录。A 卷未开始，无成绩。先学未覆盖的主题。暂估 16:40–19:40 完整闭卷，按实际学习情况调整，开考前再确认。B、C 保留备用。当前 Week 9 CNN 1.1，依据 Notes 第 6–8 页、Slides 第 24、32 页和 Week 10 Workshop 第一部分。用 work/visualizations/cnn-sliding-kernel.html 讲局部窗口、同一组权重滑动、对应相乘求和。自编练习让学生用每行 [−1, 1] 的核处理两行均为 [4, 1] 的图块，写出激活前的结果与理由。待答，未计分，信心未报。后续步幅、填充、池化、参数和感受野。

### 12 月 14 日 10:59 · 两次模考

> 最好可以有两次模考之类的

ChatGPT（OpenAI Codex）安排。保留先学后考，暂定 16:40–19:40 做 A 卷（180 分钟，70 分），20:20–20:55 核分和讲解重点错因，20:55–22:00 做自编短模考（B + C 连续 65 分钟，10 道短题和 1 道指定长题，共 30 分）。按第一场作答选择变式，交卷前不反馈。22:00–22:20 批改复测。详见[当天计划](SEMTM0051-2026-12-14.md)。两场分开记录，均未开始，不推断成绩。CNN 1.1 仍待首答。

### 12 月 14 日 · CNN 1.1 首答

> -4+1+-4+1=-6

ChatGPT（OpenAI Codex）记录。对应位置乘积和求和均正确，激活前为 −6。尚未解释负号，信心未报。追问左右两列的像素值和权重如何决定符号，先听理由再评阅。未判定为概念错误。

> 因为用对应的位置\*Kernel的对应位置

ChatGPT（OpenAI Codex）评阅。首答 −6 正确。追问时说出了对应位置相乘，尚未解释符号。该核每行权重为 [−1, +1]，左列贡献 −8，右列贡献 +2，负项绝对值更大。信心未报。下一步换亮度和方向让学生先判断正负，再说明理由。

### 12 月 14 日 · CNN 1.1 单像素追问

> 奥 我懂了这个结果就是-100

ChatGPT（OpenAI Codex）记录。补讲后答对单个像素的贡献，100 × (−1) = −100，未报信心。回到两行均为 [2, 8]，核每行 [−1, +1] 的变式，判断整个窗口激活前的符号并用英文解释。错题本 06 整体复测仍待完成。

### CNN 1.1 · 整块符号变式首答

> I think it's positive because 2 is negative and occupies a smaller weight, while 8 is positive and occupies a larger weight.

ChatGPT（OpenAI Codex）评阅。正号判断正确，理由需修正。两行均为 [2, 8]，两列像素均为正。权重 −1 和 +1 的绝对值相同，每行加权贡献为 −2 和 +8。不能将负贡献说成负像素，也不能把贡献大小归因于权重幅度。信心未报。下一步只反转核的符号，检查能否独立区分像素、权重与贡献。

### CNN 1.1 · 反转卷积核后的解释

> This is negative because the weight is the same, but the pixel values are 2 and 8. Since 8 is larger than 2, the contribution of 8 is larger than 2, so it is negative.

ChatGPT（OpenAI Codex）评阅。正确判断负号，已意识到 8 对总和影响更大。“the weight is the same” 需要明确是绝对值相同，两列分别为 +1 和 −1。每行贡献 +2、−8，后者绝对值更大，需说清 8 乘的是负权重。信心未报。下一步用不同权重幅度做一次简短迁移检查，再进入步幅、填充。

### CNN 1.1 · 权重绝对值不同的变式

> 不可以了，因为绝对值是5更大

ChatGPT（OpenAI Codex）记录。每行输入 [2, 8]、权重 [+5, −1]，共两行。正确指出不能仅凭较大像素对应负权重判负，注意到 |+5| > |−1|。尚未写出加权贡献与总和，未报信心。下一步补算原题，保留首答与列式提示后的答案。

### CNN 1.1 · 分列提示后的补答

> 具体结果是左侧20 右侧-16，一共4

ChatGPT（OpenAI Codex）评阅。两列贡献与激活前输出全部正确。左列 2 × 5 × 2 = 20，右列 8 × (−1) × 2 = −16，合计 4。信心未报。保留首答记录，隔时复测英文解释。

### CNN 1.2 · Stride 与 Padding

ChatGPT（OpenAI Codex）教学。Week 9 Notes 第 8 页。work/visualizations/cnn-stride-padding.html 沿用两行均为 [5, −1] 的核，从 4 × 4 输入左上角的 4 开始，改变步幅和补零，数每边合法起点。待答自编题，单通道 6 × 6 输入、一个 3 × 3 核、步幅 2、每边补 1，求输出空间尺寸并写步骤。未计分，信心未报。

### CNN 1.2 · 输出尺寸首答未完成

> 可以得到：6+2-3/2+1=
>
> 感觉不太对吧，这怎么是分数

ChatGPT（OpenAI Codex）记录。CNN 1.2 首答未完成，信心未报。数字代入齐全，横写缺分子括号与向下取整符号，未确认实际按键。已说明 (6+2−3)/2 = 2.5 是可移动距离除以步幅，只能移动 2 个完整步长，另计起始位置。保留首答与提示后结果的区别。

### CNN 1.2 · 提示后补答

> 3
> 3

ChatGPT（OpenAI Codex）评阅。提示后边长 3 正确，输出 3 × 3。第二个 3 可能是宽度或信心，保留原答，不代填信心。完整列式与取整仍待换题独立验证。

### CNN 1.3 · 池化

ChatGPT（OpenAI Codex）教学。Week 9 Notes 第 8–9 页与 Slides 第 33 页。用 work/visualizations/cnn-pooling.html 比较最大与平均池化、同一区域内移动峰值、逐通道处理与无可学习参数。自编题单通道 [2,5,1,3,9]、[4,1,8,2,9]、[6,2,3,1,9]、[0,4,7,5,9]、[9,9,9,9,9]，窗口 2 × 2，步幅 2，无填充，求最大池化的输出尺寸及矩阵。未答，未计分。

### CNN 1.3 · 最大池化首答

> 那就是每次锁定9宫格，然后得到
>
> 8 9
> 9 9

ChatGPT（OpenAI Codex）评阅。首答矩阵形状 2 × 2 正确，未展示尺寸列式。学生使用 3 × 3 窗口，四个数完全符合该窗口在步幅 2、无填充时的结果。题设要求窗口 2 × 2，正确输出为 [[5, 8], [6, 7]]。两种设置输出形状恰好相同。已演示每个方向的起点为第 1 和第 3 格，2 × 2 窗口不会覆盖第 5 行和第 5 列。信心未报。

用 work/visualizations/cnn-pooling-window.html 切换窗口。下一问保持输入、2 × 2 窗口和零填充量不变，步幅改成 1，求右上角输出及覆盖列号。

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

用 work/visualizations/cnn-pooling-stride.html 对比两种步幅。下一问改为 7 列，窗口 2 × 2、步幅 2、无填充，独立说出最右侧窗口的覆盖列号。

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

### CNN 1.4 · 单通道卷积参数量

ChatGPT（OpenAI Codex）教学。Week 9 Notes 第 6–8 页。交互演示 work/visualizations/cnn-shared-weights.html 比较同一卷积核在 4 × 4 和 6 × 6 输入上的使用次数，增加第二个独立卷积核。待答自编题，单通道、3 个 3 × 3 卷积核，每核含一个偏置，求总参数量并解释增大输入尺寸的影响。未交，未计分。后续多通道与感受野。

### CNN 1.4 · 从一个权重和一个偏置重讲

> 没太懂这节内容

ChatGPT（OpenAI Codex）记录。学生请求重讲，未作答，未记错。原题保留。用 work/visualizations/cnn-one-weight.html 演示一个 1 × 1 卷积核共享一组 w、b，输入像素为 2、4、6。先检查增加第 4 个像素后，参数量与使用次数各是多少。听完理由再回到 2 × 2、3 × 3 和多个卷积核。

### 12 月 14 日 12:34 · 切换到笔记本

ChatGPT（OpenAI Codex）交接。学生准备换设备，未提交新答案。当时的下一步是四像素小题，后续已答。先听中文理由，继续一次一题。保留两场闭卷的安排，尚无模考成绩。

### 12 月 14 日 15:20 · 笔记本完成 Week 9 主线讲练

ChatGPT（OpenAI Codex）记录。[完整作答](SEMTM0051-2026-12-14-session.md)按题保存，错题 09–14 已加入[当日错题本](error_bank_2026-12-14.md)。最后的 LSTM 变式中，旧细胞状态为 0.8，遗忘门、输入门、输出门依次接近 1、0、1。

> 这一次旧记忆还在，因为forget gate无限趋近于1

> 最终输出不会接近于0，因为有过往的记忆，即使不写入新信息也会有过往的记忆

第一问正确，第二问补答正确。完整理由还应提及输出门接近 1，故 hₜ ≈ tanh(0.8) ≈ 0.664。未设分值，信心未报。仍需换题用英文独立说明。后续安排见[续学位置](#续学位置)。

### 12 月 14 日 16:19 · 官方样卷 A 交卷

ChatGPT（OpenAI Codex）按官方参考答案核对三张照片，学生确认空白全记错。短题 3 道满分、8 道得 1 分、14 道得 0 分，共 14/50。长题 Q1 得 4/10，另两题空白，取两道合计 4/20。[详见当日错题 15](error_bank_2026-12-14.md#15--样卷-a-首次交卷)。第一轮 18/70，复测另计。下次从[顶部交接](#续学位置)继续。

### 12 月 14 日 17:15 · 自编卷准备完成

ChatGPT（OpenAI Codex）记录。已复习卷积窗口与输出边长的关系，学生回答「5+0-3/1+1=9」，已反馈 3 × 3 及 9 个元素的区别。随后学生要求准备两份仿照官方结构的英文卷并分别附公式表。D、E 原卷和空白答题册见[续学位置](#续学位置)，未收到作答，暂不评分。

### 12 月 14 日 19:40 · Q19 池化复测

ChatGPT（OpenAI Codex）记录。学生答对 26 × 26 和 13 × 13，随后追问如何数池化次数。换用单通道 16 × 16 输入，学生答出 8 × 8 和 64 次，2/2。原答和提示见[错题 16](error_bank_2026-12-14.md#16--卷积输出边长与元素总数)。

### 12 月 14 日 20:03 · Q21 讲评

ChatGPT（OpenAI Codex）记录。讲解后换数，学生正确区分单个卷积核的 25 个权重、1 个偏置和单个全连接输出神经元的 400 个权重、1 个偏置。看过范句后用英语答出局部连接与权重共享，补答 2/2。待独立复测，信心未报。原答和提示见[错题 17](error_bank_2026-12-14.md#17--卷积层与全连接层)。

### 12 月 14 日 20:07 · Q22 讲评

ChatGPT（OpenAI Codex）记录。查词典类比和题意翻译后，学生答出查询和匹配的作用。Value 写成了「the final result word」。保留原卷 0/2，讲解后补答估 1/2。见[错题 18](error_bank_2026-12-14.md#18--注意力中的查词类比)。

20:10 · 学生在提示后答「the information you get」，结合先前的 Q、K 可得 2/2。未做独立复测。

### 12 月 14 日 20:12 · Q23 讲评

ChatGPT（OpenAI Codex）记录。能识别跨序列注意力，提示后写出了 same sequence 和 different sequences。首次补答未写清 Q 与 K、V 的来源分组。原卷 0/2 不变。原答见[错题 19](error_bank_2026-12-14.md#19--两种注意力中-qkv-的来源)。

20:15 · 看过范句后重新作答，能区分 Q、K、V 同源和 Q 与 K、V 分属两个序列。补答 2/2，待无提示复测。

### 12 月 14 日 20:19 · Q24 讲评

ChatGPT（OpenAI Codex）记录。中文回答指出了偷看答案的问题。首次英文补答只写了掩码的作用。原卷 0/2 不变。见[错题 20](error_bank_2026-12-14.md#20--因果掩码)。

20:20 · 提示后英文补充了训练时不能照抄下一个词的原因，两句合计 2/2。尚未无提示复测。

### 12 月 14 日 20:24 · Q25 讲评

ChatGPT（OpenAI Codex）记录。学生能区分单头与多头的权重分布。看过范句后写出并行计算、各头独立投影和捕捉不同关系，补答估 2/2。Q22–25 均已讲评，待无提示复测。保留原卷成绩。见[错题 21](error_bank_2026-12-14.md#21--多头注意力)。

### 12 月 14 日 20:29 · Section B Q2(a)

ChatGPT（OpenAI Codex）记录。首答点积漏求和。示范后算对一个自点积，在给出两格的表上补对其余七格。讲解后完整答案 3/3，保留原卷 0/3，待独立复测。见[错题 22](error_bank_2026-12-14.md#22--点积与原始注意力得分矩阵)。

### 12 月 14 日 20:32 · Section B Q2(b)

ChatGPT（OpenAI Codex）记录。补答提到了信息泄露，已提示要说明不能提前看到未来词。首句未给出遮罩位置。见[错题 23](error_bank_2026-12-14.md#23--因果掩码的位置和原因)。

20:33 · 逐行提示后学生准确标出三个遮罩位置，结合原因估 2/2。原卷分数不变，待无提示复测。下一步为 Q2(c)。

### 12 月 14 日 20:44 · Section B Q2(c)

ChatGPT（OpenAI Codex）记录。学生答对位置 1 的权重，能按位置取行，在给定位置 2 权重后算对加权和。位置 1 的输出与位置 2 的权重由助教示范，待独立复测。保留原卷分数。见[错题 24](error_bank_2026-12-14.md#24--注意力权重与输出向量)。

### 12 月 14 日 20:45 · Section B Q2(d)

ChatGPT（OpenAI Codex）记录。举例后学生答出完整得分矩阵的元素个数 n²。讲解后第一部分得 1 分，长序列的影响待答。原卷分数不变。

20:47 · 学生提到长序列需要更多计算，未明确倍数与资源代价。已讲解，待换数复测。见[错题 25](error_bank_2026-12-14.md#25--注意力得分的计算成本)。

### 12 月 14 日 20:50 · 续学 Q1(b)

ChatGPT（OpenAI Codex）记录。Q2(d) 已讨论计算复杂度与长序列的时间、内存开销，三倍长度的练习尚未作答。学生提出每隔几题滚动复习。先做一轮混合复测，再转入 Q1(b) 从已算对的损失梯度接着做。保留原卷分数。

### 12 月 14 日 20:52 · 滚动复习安排

ChatGPT（OpenAI Codex）根据学生的复习请求调整建议。根据独立作答和错因安排下一次复测，替代固定的三新两旧。仍从未答的注意力和卷积两题开始，进度与成绩无变化。

### 12 月 14 日 21:00 · 第一轮滚动复习

ChatGPT（OpenAI Codex）记录。CNN 两步尺寸独立正确。注意力权重正确，首答把权重求和当成输出，提示后能算出各个加权向量。原答和下一步见[错题 26](error_bank_2026-12-14.md#26--第一轮滚动复习)。

### 12 月 14 日 21:26 · Q1(b–d) 辅导

ChatGPT（OpenAI Codex）记录。学生希望直接练完整题。已对照原卷和自编题，按负预激活所在位置说明 ReLU 导数与零梯度的关系。变式未交全题，不计整题总分。

### 12 月 14 日 21:59 · 第二轮滚动复习

ChatGPT（OpenAI Codex）记录。注意力需提醒最后将加权向量相加。反向传播把 ReLU 的值和导数混淆，订正后能解释第二列不更新。两题均有提示，不计作独立整题成绩。原答见[错题 28](error_bank_2026-12-14.md#28--第二轮滚动复习)。

### 12 月 14 日 22:10 · 注意力整题变式

ChatGPT（OpenAI Codex）记录。九格点积和因果遮罩位置都正确，位置 2 的两个指数值也算对了。需继续完成归一化与 Value 加权，并补充解释题的得分点。详见[错题 29](error_bank_2026-12-14.md#29--注意力整题变式)。
