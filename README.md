# FOAI · SEMTM0051 学习记录

University of Bristol · Foundations of Artificial Intelligence · 2026–27

**换设备继续学习**　先打开[续学位置与待答题](SEMTM0051-handoff.md#续学位置)，核对交接末尾的实际作答和当日错题本。计划中的时段不代表已经完成。使用新对话时，可以直接说「读这个仓库的交接和最新错题，从上次停下的地方继续，一次一题」。

## 知识来源

课程主线来自 [SEMTM0051 官方课程仓库 2026_27](https://github.com/semtm0051/2026_27)。2026 年 12 月 14 日核对的版本为 [f7eb316](https://github.com/semtm0051/2026_27/tree/f7eb316138b10010fcd20640baddf4f796db6523)。下方课程链接跟随官方主分支，复查当时版本可从该提交进入。

| 要解决的问题 | 优先查阅 |
| --- | --- |
| 这周讲了什么，公式为什么成立 | 各周的 Notes、Slides 和 Workshop。例见 [Week 8 自编码器讲义](https://github.com/semtm0051/2026_27/blob/main/Week_08/Notes/2026_SEMTM0051_Con03_AE.pdf)、[Week 9 网络架构讲义](https://github.com/semtm0051/2026_27/blob/main/Week_09/Notes/2026_SEMTM0051_Con04_arch.pdf)、[Week 9 课件](https://github.com/semtm0051/2026_27/blob/main/Week_09/Slides/2026.pdf)和 [Workshop](https://github.com/semtm0051/2026_27/tree/main/Week_09/Workshop) |
| 数学符号与推导 | 根目录 Notes 中的[向量、矩阵和特征值](https://github.com/semtm0051/2026_27/blob/main/Notes/2026_vectors.pdf)与[偏导和链式法则](https://github.com/semtm0051/2026_27/blob/main/Notes/2026_partial.pdf) |
| 如何把概念用于实际问题 | 各周练习、Notebook 和 [Coursework 题目](https://github.com/semtm0051/2026_27/blob/main/coursework/coursework.pdf) |
| 如何闭卷模考 | [官方样卷 A](https://github.com/semtm0051/2026_27/blob/main/exams/2026_sample_semtm0051.pdf)的第 6 页是样卷公式表。25 道短题每题 2 分，3 道长题每题 10 分，计最佳两题，共 70 分 |
| 如何批改 | 交卷后再打开[官方参考答案与评分细则](https://github.com/semtm0051/2026_27/blob/main/exams/2026_sample_semtm0051_ans.pdf)，逐项核对得分步骤 |
| 正式考试范围与考场规则 | [Blackboard 正式 Rubric](https://www.ole.bris.ac.uk/ultra/courses/_271044_1/document/_10803724_1?view=content&state=view)及[课程公告](https://www.ole.bris.ac.uk/ultra/courses/_271044_1/announcements)，可能需要学校登录。个人安排查[考试时间表](https://exam-timetables.sls.bris.ac.uk/) |

正式卷以最新学校通知为准。样卷的各周题量不能推算正式卷权重，正式卷公式表与样卷逐条相同也尚未确认。计算器要求见[后续公告](https://www.ole.bris.ac.uk/ultra/courses/_271044_1/announcements/announcement-detail?courseId=_856724_1)，样卷封面的旧盖章说明已被更新。

## 个人复习资料

- [考前错题速查](SEMTM0051-Last-Sheet.pdf) · A4 双面 1 张，正面计算与读题，背面英文简答。只供考前复习，模拟和正式闭卷时收起。
- 12 月 14 日自编英文模拟卷 · [D、E 试卷与空白答题册](SEMTM0051-D-E-Print.pdf)（28 页，双面 14 张） · [仅试卷与草稿页](SEMTM0051-D-E-Papers.pdf)（12 页，双面 6 张）。每套 3 小时、满分 70，每卷第 5 页附样卷范围的公式表。D 卷复测错题，E 卷独立命题。两份 PDF 均不含答案。
- [12 月 14 日下午 · Week 9 作答与订正](SEMTM0051-2026-12-14-session.md) · CNN 权重共享至 LSTM。已完成主线讲练，独立复测待做。
- [当日计划](SEMTM0051-2026-12-14.md) · [复习与考试安排](SEMTM0051-复习与考试安排.pdf) · [晨读 EPUB](SEMTM0051-考前晨读.epub) · [晨读 PDF](SEMTM0051-考前晨读.pdf)
- 错题本按伦敦日期记录，见 [12 日](error_bank_2026-12-12.md)、[13 日](error_bank_2026-12-13.md)、[14 日](error_bank_2026-12-14.md)、[15 日](error_bank_2026-12-15.md)。[12 月 11 日历史归档](history/2026-12-11/)含最早一批错题、19 个知识点的数据库快照和旧进度图，后续成绩以交接和新错题本为准。
- [练习 B](FOAI-2026-12-14-B.md)、[练习 C](FOAI-2026-12-14-C.md)、晨读、[交互示例源文件](work/visualizations/)和个性化讲解均为复习辅助材料。B、C 是自编题。交互示例需要支持相应组件的客户端，GitHub 文件预览只展示源文件。

## 跨设备同步

同步前先核对仓库可见性，只提交经核对的本课程学习资料。第一次在新设备上克隆，之后每次开学前在仓库中运行 `git pull --ff-only`，结束后提交本次学习记录并 `git push`。在 Mac mini 上沿用 T7 Shield 的现有学习目录。不要在两台设备同时修改同一份记录。

```sh
gh repo clone sheepxux/foai-semtm0051-study
cd foai-semtm0051-study
```

使用 Codex 时可让它按照 [AGENTS.md](AGENTS.md) 完成同步。GitHub 保存已推送的文件和版本。对话、设备提醒、学校登录状态和组件操作状态不会随之迁移。遇到冲突时先保留两边的作答，按日期和题号核对，禁止强制覆盖。

整理与维护 · ChatGPT（OpenAI Codex）
