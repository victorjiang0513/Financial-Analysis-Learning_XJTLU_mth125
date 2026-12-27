# MTH125 · 数学分析学习记录

**2026 秋 · VJ × ChatGPT / Codex**　｜　[打开学习索引](MTH125_STUDY_INDEX.md) · [期末三轮复习](MTH125_STUDY_INDEX.md#期末复习记录) · [助教工具](.agents/skills/mth125-analysis-tutor/SKILL.md)

这是我第一次和 AI 这样深入地合作，学完一门课。

九月，我还在追问：证明极限时，为什么要把一半的 $\varepsilon$ 留给另一项？到了十二月，我们约好，出题以后先别给提示。等我自己把证明写完，再沿着我的思路一行行检查。

最后一回，轮到我改 AI 的评语。T3 P5 的周期平均问题，我用的是老师课上讲过的积分中值定理。我们保留了我的原解，也把「平均值落在什么范围」和「有没有一点取到这个值」的区别记在了[最后一次勘误](MTH125_STUDY_INDEX.md#最后一次勘误--t3-p5)里。

## 从哪里开始

| 我想找什么 | 从这里开始 |
| --- | --- |
| 当时学到哪里，哪些题讲过、暂缓过 | [Study Index](MTH125_STUDY_INDEX.md) · [逐题记录](MTH125_STUDY_INDEX.md#已处理内容) · [选题依据](MTH125_STUDY_INDEX.md#exercise-选题记录) |
| 同一种证明方法后来在哪里又用到了 | [知识锚点](MTH125_STUDY_INDEX.md#知识锚点) · [Cauchy 判据中文笔记](output/pdf/Cauchy_Criteria_Across_Analysis_ZH.pdf) · [English notes](output/pdf/Cauchy_Criteria_Across_Analysis_EN.pdf) |
| 漏了哪条假设，为什么那一步不成立 | [逻辑错误清单](MTH125_STUDY_INDEX.md#topic-逻辑错误清单) · [期末复现与订正](MTH125_STUDY_INDEX.md#期末复习记录) |

### 从一道题看我们怎么学

[Example 5.35 · 分部求和](notes/Example5.35_Proof_Roadmap.md) 里，最初卡住的是四个字母：$n$ 从哪里起算，$p$ 管多长，$j$ 走到哪里，$A_j$ 又累加了哪几项？10 月 12 日写下第一版，第二天又把 $p=3$ 的三项拆开，逐个对回一般公式。英文证明留在最后，前面保留的是找到这条路的过程。

### 章节笔记

按练习册章节编号，和课程的五个 Topic 不完全对应。每篇保留整理当天的学习状态，后续进度以索引为准。

| 章节 | 笔记 | 回看时可以先问 |
| --- | --- | --- |
| 1 · §§1.1–1.7 | [单变量极限](notes/Chapter1_1.1-1.7_Study_Summary.md) | 是在证明极限存在，还是已经知道候选值？ |
| 2 | [连续性](notes/Chapter2_Study_Summary.md) | 这个 $\delta$ 能不能对所有点共用？ |
| 3 | [微分](notes/Chapter3_Study_Summary.md) | 该把哪两个点放进中值定理？ |
| 4 | [积分](notes/Chapter4_Study_Summary.md) | 积分区间、分割和取极限的顺序分别是什么？ |
| 5 · §5.1 | [数项级数](notes/Chapter5_5.1_Study_Summary.md) | 怎样用同一个 $N$ 控制任意长度的尾和？ |
| 6–7 | [Topic 5 选题与讲评进度](Topic5_Training_Selection.md) | 哪些已经讲评，哪些只列进了计划？ |

## 18/18，和一个遗憾

五个 Topic 的 18 道 Schedule 题，第一轮对着笔记找卡点，第二轮自己写完再订正，第三轮只看原题独立复现。12 月 27 日，第三轮 **18/18** 都写完、讲评完了。

**Chapter 7 没能一起系统学完。** 12 月 10 日讲到 6.64，我们已经排好了下一章的九道补题。我们做过 Schedule 里的换元和反常二重积分，但没来得及按这个题序往下学。把[原题序](MTH125_STUDY_INDEX.md#遗憾--chapter-7)留在这里，以后想接着学，就翻到 **7.63**。

## 我们一起做的 AI 助教

九月的仓库留下了[同一节课在使用助教前后的对照](<MTH125_1.2_teaching_path_before_after_tutor_skill.pdf>)。此后，我们把遇到的具体问题写进规则：一道题看起来很熟，仍要验算选出的 $N$ 是否足够；两道题都很难，如果练的是同一种方法，也不必都选。

- [助教规则](.agents/skills/mth125-analysis-tutor/SKILL.md)：先看课程安排与已确认的笔记，中文倒推构造，英文写正式证明。
- [迭代记录](.agents/skills/mth125-analysis-tutor/evals)：[没有助教规则时](.agents/skills/mth125-analysis-tutor/evals/baseline.md) → [证明漏洞](.agents/skills/mth125-analysis-tutor/evals/iteration-1.md) → [精简反馈](.agents/skills/mth125-analysis-tutor/evals/iteration-2.md) → [小节覆盖](.agents/skills/mth125-analysis-tutor/evals/iteration-3.md) → [考点优先](.agents/skills/mth125-analysis-tutor/evals/iteration-4.md) → [限定例外](.agents/skills/mth125-analysis-tutor/evals/iteration-5.md)。
- [12 个测试场景](.agents/skills/mth125-analysis-tutor/evals/evals.json)：既有证明的反例，也有选题时容易漏掉的边界情形。

---

本次整理保留共同写下的笔记、工具与复习记录。文中的讲义页码和题号用于定位，未附手写原图、私人对话或额外教材。仓库名沿用创建时的写法，课程内容是 **Mathematical Analysis**。
