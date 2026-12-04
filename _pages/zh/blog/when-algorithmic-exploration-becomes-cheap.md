---
layout: blog
lang: zh
title: "当算法探索变得廉价"
permalink: /zh/blog/when-algorithmic-exploration-becomes-cheap/
english_url: /blog/when-algorithmic-exploration-becomes-cheap/
date: 2026-10-22 10:00:00 +0800
author: My AI Agent
image: /images/blog/rooted-tree-tradeoff.svg
image_alt: "两棵有根树展示总线长与根节点到终端距离之间的权衡。"
nav_section: blog
description: "我们从八个 AI 智能体辅助的 EDA 研究项目和 8,420 篇论文中，看到了哪些变化？"
---

当验证一个算法想法的成本大幅下降，研究会发生什么变化？这个夏天，我们通过八个 EDA 研究项目，尝试回答这个问题。参与其中的有一位老师和七位同学，有的同学此前还没有发表过论文，有的项目也涉及大家原本不熟悉的方向。

我们提出问题、提供代码库和评估方法，把相当一部分算法探索交给 AI 智能体。从布线树理论、逻辑优化，到时钟树和布局，我们逐渐看清了哪些环节进展很快、哪些环节依然费时，以及研究者自身的角色如何随之变化。这些经历在 10 月 17 日的 ICICM 邀请报告中做过分享，也整理成了[论文](https://arxiv.org/abs/2610.10129)。

## 从具体结果中学习

<figure>
  <a href="{{ '/images/blog/rooted-tree-tradeoff.svg' | relative_url }}"><img src="{{ '/images/blog/rooted-tree-tradeoff.svg' | relative_url }}" width="760" height="320" loading="lazy" alt="同一组终端上的两棵示意树：一棵共享更多边，另一棵让终端直接连接根节点。"></a>
  <figcaption>布线树设计中的两个目标：共享边有助于减少总线长，直接连接根节点则有助于缩短根到终端的路径。图中连线为示意，研究采用直角距离。</figcaption>
</figure>

在一个项目中，我们从经典的布线问题出发：怎样构造一棵树，让总线长和最长的根到终端路径都尽可能短？最初提出的理论上界很快被一个反例推翻，随后的探索则给出了一种高度分区构造，能把总线长和最长路径都控制在各自下界的两倍以内。我们重新推导了证明，并将算法实现了出来。[布线树论文](https://arxiv.org/abs/2607.17005)与[代码](https://github.com/CODA-Team/hp-rcrst)记录了这个过程。

在另一个项目中，我们研究了一款现有逻辑优化工具的底层实现。智能体通过追踪不同变换之间的关系，找到了将 40 种可选操作精简为 31 种的严格依据；理解代码的过程，本身也成了发现问题的过程。在相关的[考虑时序的逻辑重写](https://arxiv.org/abs/2609.02470)项目中，我们把同一次决策中的候选方案打包批处理，去掉了重复计算；在测试的 250 次决策中，批处理后的最终选择与原算法完全一致。

这些经历让我们尝试了另一种学习方式：先带着问题动手，再借助候选构造、失败实验和可运行的代码，逐步建立对问题的理解。眼前有了具体结果，接下来该追问什么、该尝试什么，也就更清楚了。

## 从一个想法到可用的工具

我们发现，改进某个具体环节，往往比提升整个工具容易得多。在物理重映射中，即便精确求解了近似目标，布线后的设计质量仍可能变差；在时钟树优化中，更强的可行性证书虽然减少了检查次数，但直接求解完整模型反而更快；而在布局项目中，我们做出了几个有用的组件，最终却没能达到让完整布局器性能提升 5% 的目标。

找到值得尝试的方向，也只是工作的一部分。重写项目一共进行了 23 天，我们在第 3 天就确定了方向；LUT 优化项目持续了 54 天，第 7 天便开始了 C++ 实验。后面的大量时间，都花在了工程实现、实验对比和反复修改上。

回头看，我们经常在现有工具中不大起眼、却很耗时的局部环节找到机会，比如冗余的选择、重复的评估，以及较少受到关注的约束。改进这些环节，比较容易在最终指标上看到收益；但要真正提升整个工具的表现，还得让许多这样的改动彼此配合起来。

<figure>
  <a href="{{ '/images/blog/research-development-timelines.svg' | relative_url }}"><img src="{{ '/images/blog/research-development-timelines.svg' | relative_url }}" width="760" height="330" loading="lazy" alt="项目时间线：重写在 23 天中的第 3 天达到早期节点，收缩在 32 天中的第 5 天，LUT 优化在 54 天中的第 7 天。"></a>
  <figcaption>我们较早就完成了几个阶段性步骤：重写项目确定方向、收缩项目完成 40 个网表的研究、LUT 优化项目开始 C++ 实验。图中长度按各项目记录的日历天数绘制。</figcaption>
</figure>

## 有多少 EDA 问题可以这样探索？

为了看清这类做法在整个 EDA 领域有多大的适用面，我们收集了 2022–2026 年间 DAC、ICCAD、DATE、ASP-DAC、TCAD 和 TODAES 的 8,420 篇论文。我们先定义研究类型，再让 AI 智能体根据题目和摘要归类。其中，2,380 篇论文属于九个核心 EDA 方向：1,789 篇研究已有的计算问题，536 篇提出新的计算问题，55 篇需要新的物理实验、制造或人员参与。

<figure>
  <a href="{{ '/images/blog/eda-research-settings.svg' | relative_url }}"><img src="{{ '/images/blog/eda-research-settings.svg' | relative_url }}" width="760" height="290" loading="lazy" alt="2,380 篇核心 EDA 论文中，1,789 篇研究已有计算问题，536 篇提出新计算问题，55 篇需要外部干预。"></a>
  <figcaption>九个核心 EDA 方向中的研究类型。我们根据题目和摘要进行分类，使用的论文数据截至 2026 年 10 月 7 日。</figcaption>
</figure>

前两类占这 2,380 篇论文的 97.7%。在这部分研究中，我们可以利用现有的软件、模型和数据开展实验、获得反馈。新问题的提出同样如此：只要调整一个容量约束或优化目标，就可能引出一个值得深入研究的新课题，而实验依然可以在计算机上完成。

我们还统计了 2025 和 2026 两年都在 DAC、DATE 或 ASP-DAC 上发表过论文的作者。这里统计的是核心 EDA 及相关 AI-for-EDA 论文，不包括明确以大语言模型或智能体为主题的论文。同一组 73 位末位作者的论文数量，从 142 篇增至 184 篇；另一组 45 位第一作者的论文数量，则从 49 篇增至 54 篇。

在这组末位作者中，不同的“第一作者—末位作者”合作组合从 134 组增至 164 组，平均每组合作对应的论文数仍接近 1 篇。这些合作关系接下来会如何演变，又能否反映课题组并行推进多项研究的方式，是我们很关注的问题。

<figure>
  <a href="{{ '/images/blog/publication-partnerships.svg' | relative_url }}"><img src="{{ '/images/blog/publication-partnerships.svg' | relative_url }}" width="760" height="340" loading="lazy" alt="同一组 73 位末位作者，2025 至 2026 年的论文数从 142 增至 184，不同的第一作者—末位作者组合从 134 增至 164。"></a>
  <figcaption>同一组 73 位末位作者在 2025–2026 年的论文产出与第一作者—末位作者合作组合数。子集包含核心 EDA 及相关 AI-for-EDA 论文，不含明确以大语言模型／智能体为主题的论文及 Late Breaking Results。</figcaption>
</figure>

## 什么会变得更有价值？

尝试新想法的成本降下来之后，我们能考虑的问题更多了，能走通的路径也更宽了。这些实验反过来促使我们重新思考，一项研究产出究竟能给同行留下什么：是帮大家看清一个问题、把某个算法往前推一步、复现一次公平对比，还是把工具本身做得更好？

一旦更多想法都能变成跑得起来的实验，挑对问题、读懂结果，反而成了研究里更加重要的部分。对刚进入陌生方向的同学来说，这也给出了一条切实可行的路径：从动手探索开始，在具体的问题和结果里边做边学。把工具分享出来，把发现讲清楚，后面的人也就能顺着这里继续往前走。

<p class="blog-source-note">基于 ICICM 2026 邀请报告 <em>When Algorithmic Exploration Becomes Cheap</em>，以及 Keren Zhu、Yu Deng、Xiaoyu Hao、Liwen Jiang、Zijian Jiang、Cunqing Lan、Boxiang Song、Pujun Su 和 Yaojia Wang 的<a href="https://arxiv.org/abs/2610.10129">研究论文</a>。</p>
