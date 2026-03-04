# S.H.I.T期刊 latex模板&一站式写作Skill

很喜欢这个网站的理念，为了方便更多人投稿，上传一份latex模板和大模型skill供各位使用。

[![SHIT Journal](https://img.shields.io/badge/S.H.I.T-Journal-purple?style=for-the-badge)](https://shitjournal.org/)

这是一个专为 **S.H.I.T. Journal** (Sciences, Humanities, Information, Technology) 设计的自动化投稿辅助工具。它能够帮助你在几分钟内将一个荒谬的脑洞或者一份简单的 PPT 转化为一篇格式严谨、数据详实、图表精美的学术论文。

## 关于 S.H.I.T. Journal

> **[S.H.I.T. Journal](https://shitjournal.org/)** 是一场社会实验。我们试图回答一个问题：如果把编辑部的权力交还给社区，学术评价会变得更好还是更糟？在这里，没有大佬，没有学阀。每一篇稿件从旱厕（Latrine）开始盲评，评分达标后晋升化粪池（Septic Tank），最终凝结为构石。

S.H.I.T. Journal 致力于打破学术圈的刻板印象，鼓励“一本正经地胡说八道”。这里的文章看起来像顶会论文，读起来像相声剧本，旨在通过荒诞的形式揭示科学研究中的某种真相，或者仅仅是为了博君一笑。

## 这个 Skill 能做什么？

本工具旨在让每个人都能轻松成为 S.H.I.T. Journal 的 contributor。它集成了 Python 数据生成、Matplotlib 科研绘图和 LaTeX 自动化排版技术，提供一站式的“伪学术”生成服务。

### 核心功能

1.  **从 PPT 到论文 (PPT to Paper)**
    -   不仅是简单的格式转换，更是逻辑的升华。它可以读取你那份“稍显稚嫩”的 PPT，提取核心观点，自动补充背景介绍、相关工作和讨论，将其扩展为一篇 5 页以上的双栏学术论文。

2.  **自动化虚假实验 (Fake Experiment Generation)**
    -   **没有数据？没关系！** 本工具内置了基于 `numpy` 和 `matplotlib` 的数据伪造引擎。
    -   它能根据你的论文主题（Topic），自动设计看起来极度专业的实验图表（如折线图、柱状图、热力图），并配上煞有介事的统计学分析（p < 0.05 是必须的）。
    -   *特色*：图表风格严格遵循 Seaborn Whitegrid 标准，配色高级，拒绝廉价感。

3.  **一本正经的胡说八道 (Serious Nonsense)**
    -   **Anti-Cringe Protocol (防尴尬协议)**：智能识别 Topic 的荒诞程度。
        -   如果你的 Topic 很有趣（如“猫是液体”），它会用严谨的物理公式去论证。
        -   如果你的 Topic 很无聊（如“大模型评测”），它会开启“发疯模式”，用夸张的隐喻（如“人类是复读机”）来解构主题。

4.  **标准 LaTeX 排版**
    -   自动生成符合 IEEE/ACM 会议标准的双栏 PDF。
    -   包含摘要、关键词、双栏大图、表格、公式、参考文献等所有学术要素。
    -   自动插入 S.H.I.T. Journal 的 Logo 和水印，仪式感拉满。

## 快速开始

### 前置要求
确保你的环境中安装了以下依赖：
-   Python 3.8+ (`python-pptx`, `matplotlib`, `numpy`)
-   LaTeX 发行版 (如 TeX Live, MiKTeX) 并支持 `xelatex` 编译

### 使用方法

1.  **准备素材**：
    -   想一个 Topic（如：“论熬夜对代码质量的熵减效应”）。
    -   或者准备一个 PPT 文件。

2.  **调用 Skill**：
    -   告诉 AI：“帮我生成一篇关于 [Topic] 的 SHIT 论文”。
    -   或者：“把这个 PPT 转换成 SHIT 投稿”。

3.  **自动执行**：
    -   AI 会自动修改 `gen_assets.py` 生成实验数据和图表。
    -   AI 会自动撰写 `shit_template.tex` 填充论文内容。
    -   AI 会自动编译生成 PDF。

4.  **投稿**：
    -   拿着生成的 PDF，访问 [S.H.I.T. Journal 旱厕 (Preprint)](https://shitjournal.org/) 进行提交，接受社区的盲评。

---
*Disclaimer: 本工具生成的论文仅供娱乐和 S.H.I.T. Journal 投稿使用，请勿用于真实的学术欺诈（虽然大概率也过不了审...吗？hhhhhhh）。*
