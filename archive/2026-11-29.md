# AI 前沿札记

> 更新日期：2026-11-29（Asia/Shanghai） · 第 038 期
>
> 信息范围：11 月 24 日发布、28 日获外部评论的预印本，以及 11 月 27 日至 29 日早间的工程与开源动态。查阅日期：2026-11-29。

## 本期关注：结论成立，要满足哪些条件？

线性规划的新稿区分了「沿边走到最优点」和「直接从不等式解题」。三维建图的最低误差来自尚未随 Base 提供的纠偏步骤。视频生成则展示了怎样先定住关键画面，再制作前后镜头。读这三条时，可以先找准每个结果依赖的条件，再判断哪一部分值得复现。

## 01｜线性规划：有些顶点隔得很远，优化仍可能不必沿边走

数学家 Gil Kalai 11 月 28 日评论了 OpenAI 11 月 24 日公开的两篇预印本。第一篇构造出一族有界、简单、有理多面体：某两个顶点之间最短的边路径长度，随定义多面体的面（余维为一）的数量增长得比任何固定次幂都快。论文还给出允许一步跨过一定维数以内的低维面时的下界。用一张路线图理解：即使每个路口的下一步都挑得再好，也无法走得比最短路线更短。但这个下界针对原多面体上的行走，不排除把问题转换后再求解。

第二篇稿件声称，对显式给定、系数可为任意实数的线性规划，有确定性的强多项式算法；算术操作数由变量数和约束数的多项式控制，不随系数的表示位数增长。仓库给出的 Lean 结论是在固定的**有理数 RAM 程序**上验证有理输入，包括指令数界和中间有理数的位长界；有限最优时还给出目标值相等的原问题与对偶问题解。不能把这一范围写成对任意实数版本的完整形式化。Kalai 的文章是外部数学评论，本期未重跑 Lean，也未见足以判断实际求解速度的基准。

来源：[Kalai 11 月 28 日评论](https://gilkalai.wordpress.com/2026/11/28/the-polynomial-hirsch-conjecture-is-false-and-other-big-news-on-linear-programming/) · [多面体图直径与形式化范围](https://github.com/openai/math/blob/main/preprints/Superpolynomial-graph-diameter-of-simple-polytopes-November-24-2026/README.md) · [强多项式线性规划与有理数 RAM 范围](https://github.com/openai/math/blob/main/preprints/Strongly-polynomial-linear-programming-November-24-2026/README.md)。

## 02｜LingBot-Map 2.0：流式建图和纠偏，要分开报数

Robbyant 11 月 27 日发布 LingBot-Map 2.0。模型从单目视频逐帧估计相机位姿与场景结构，研究版本还可以回头修正部分已积累的几何记忆。项目方在 VBR 上报告，相机轨迹的绝对误差从 1.0 的 **31.12 米**降到 2.0 纯流式的 **17.01 米**，再经 Refine 步骤降到 **4.72 米**。最后一步相对同版纯流式约降低 **72%**；若以 1.0 为基线才约降低 **85%**。

仓库当前提供的是不带 Refine 的流式 Base 实现，README 还标明模型仓库为私有；有权重链接不等于已核实匿名可下载。项目使用 **CC BY-NC 4.0**，第三方组件另有条款。做机器人或空间重建的团队，可先用同样的轨迹对齐方式比较 Base 的误差，再单独验证纠偏的成本和收益。现阶段不应拿 4.72 米当作按公开说明部署即可达到的结果。

来源：[Robbyant 项目页和 VBR 对比](https://technology.robbyant.com/lingbot-map-v2) · [Base 仓库及使用范围](https://github.com/Robbyant/lingbot-map-v2) · [权重与数据条目](https://huggingface.co/collections/robbyant/lingbot-map-v2)。

## 03｜LTX-2.5：先定关键镜头，再用它的边界帧接前后镜头

Hugging Face 11 月 27 日刊出的工程记录，展示了一个先做关键镜头、再向前后延伸的工作流。在海豹短片中，作者先定好冰山翻转的镜头。前一镜头以翻转镜头的**前 9 帧**为终点，后一镜头用它的**最后 25 帧**起步；合成时裁掉重叠帧。作者公开了分镜 JSON 和装配代码，可用同样的依赖结构，把试生成的范围缩到需要重做的镜头。

工程记录还在 **32 个 Trainium3 NeuronCore**、模型已加载的配置下，测得生成一段带声、10 秒、2048×1024 的视频约需 **22–23 秒**。初次生成更慢；文中最初的对照配置使用更少的核和不同分辨率，不能据此声称同配置快了多少。示例经过多次生成和人工挑选，也没有量化不同场景下镜头连续性的成功率。

来源：[Hugging Face 工程记录：分镜和计时](https://huggingface.co/blog/video-trainium3) · [工作流代码与镜头字段](https://github.com/dacorvo/video-generation#shots) · [演示视频和分镜 JSON](https://huggingface.co/buckets/dacorvo/video-generation/tree/entertainment)。

## 每日 GitHub AI 热点

2026-11-29 约 09:00（北京时间）读取 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 和页面所示增量来自同一次快照；增量不等于精确滚动 24 小时，星数也不代表质量。查阅了仓库与发布说明，未安装试跑。

| 项目 | 累计 star | 日榜增星 | 用途、版本与边界 |
| --- | ---: | ---: | --- |
| [last30days](https://github.com/mvanhorn/last30days-skill) | 76,876 | +513 | 多来源调查技能，MIT。[v4.8.1](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.8.1) 改善掘金异常计数和时间字段的容错，并澄清 YouTube 字幕可用性。适合找近期线索；不同平台的接入条件不同，引用前仍应打开原文。 |
| [App Store Compliance](https://github.com/mjmirza/app-store-compliance) | 8,624 | +908 | 面向移动应用的上架初筛。[v2.5.4](https://github.com/mjmirza/app-store-compliance/releases/tag/v2.5.4) 新增自动续订应用缺少使用条款链接的检查，并接入 Kiro CLI 3。采用 [OpenRoots Agent License 2.3](https://github.com/mjmirza/app-store-compliance/blob/v2.5.4/LICENSE)，含商业及训练条件；初筛不能代替商店规则和实际审核。 |
| [Superpowers](https://github.com/obra/superpowers) | 329,151 | +819 | 给编码助手提供调试、规划及验收流程，MIT，发布页为 [v7.0.2](https://github.com/obra/superpowers/releases/tag/v7.0.2)。适合先在缺陷修复中对照看能否更快定位根因；流程被触发，不等于其结论已验证。 |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 67,561 | +561 | 为现有应用制作可脚本化的命令行入口，Apache-2.0，有 [v0.4.0](https://github.com/HKUDS/CLI-Anything/releases/tag/v0.4.0) 发行版。适合把重复的 GUI 操作改成可测脚本；上线前应先核对底层应用、文件写入范围和失败退出状态。 |

## 还需要观察

线性规划需要看形式化检查和同现有求解器的实测对照；LingBot-Map 等可复现的 Refine 资产与纠偏延迟；LTX 的分镜方法则值得在同一预算下比较重生成次数、接缝质量和音频连续性。
