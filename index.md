# AI 前沿札记

> 更新日期：2026-12-20（Asia/Shanghai） · 第 059 期
>
> 信息范围：12 月 19 日 09:00 至 12 月 20 日 09:00（北京时间）；超出主窗口的内容单独标注。来源于 12 月 20 日核对。

## 本期速览

- 北京人形发布 **Pelican-Unify 2.0**，分出 65B、8B 两档和独立的动作仿真分支。机器人团队已有公开评测材料可对照，但还不能据此选定量产部署方案。
- **Ollama 稳定版可运行 Muse Glimmer 1.5。** 默认下载约 19 GB，支持文字和图像。24 GB 显卡是量化运行目标，不是装满百万 token 上下文的保证。
- **DeepSeek 3FS 更新推理缓存存储。** 自建推理集群多了一条直接读写存储块的路径；公开数字是大集群实测记录，不是单个聊天请求的提速。

## 01｜北京人形发布 Pelican-Unify 2.0：分开看推演、仿真和真机

12 月 19 日，北京人形机器人创新中心在亦庄大会发布 Pelican-Unify 2.0。8 月的 1.0 已经把视觉理解、未来场景推演和动作生成放进同一框架。这次的新变化是明确分工：**Ultra（65B）**面向开放场景的物理推演，**Nano（8B）**是较轻的规格，另有 **Pelican-Sim 2.0** 专做给定动作后的场景预测。按中心技术说明，联合建模覆盖主视角、左右腕视角和深度、分割、边缘六类输入；力觉和触觉仍在后续计划中。

这三种能力不能用同一把尺子量。比如，Pelican-Sim 仓库披露的 WorldOracle AgiBot G2 Core **78.73** 是给定动作后、将预测画面与记录比较的单视角评分，数据来自 12 月 14 日的榜单记录，不是 19 日新跑出的真机抓取成功率。公开仓库目前可查到评测说明和 Apache-2.0 许可文件，但没有核实到它包含可运行的完整权重；Ultra 和 Nano 的下载、授权与硬件要求也尚未核实。对做机器人集成的人，下一步最有用的是等同一套任务的真机成功率和接触失败记录，而不是换算榜单分数。

来源：[北京人形技术说明（12 月 18 日）](https://www.x-humanoid.com/chanpinjishu/218) · [官方 12 月 19 日会程](https://www.x-humanoid.com/ecology-conference.html) · [会场发布报道](https://finance.sina.com.cn/tech/shenji/2026-12-19/doc-inkerrvq5561515.shtml) · [Pelican-Sim 2.0 仓库](https://github.com/Open-X-Humanoid/Pelican-Sim2.0)。

## 02｜Muse Glimmer 1.5 进 Ollama 稳定版：先按自己的上下文算显存

Ollama 12 月 19 日的 **v0.40.25** 新增对 Meta Muse Glimmer 1.5 的支持，正式发布记录不再标为预发布。默认模型包约 **19 GB**，是 30B 模型的量化版本，许可为 Apache-2.0；Ollama 模型页列的是**文字和图像输入**，不能把 Meta 原始模型卡的视频能力直接当成 Ollama 已支持的功能。用本地工具处理终端截图、文档图表或代码时，这次变化省去了自己配模型格式和运行环境的一部分工作。

官方给出的硬件例子是 24 GB 显卡或 32 GB Mac 跑 4-bit 权重。下载大小和运行内存不是一回事：还要给运行时、图像输入和随上下文增长的缓存留空间。模型标称 **100 万 token**，不代表这些机器在该长度上也能流畅运行。选型时，可先用日常会话长度测首字延迟和峰值内存，再决定是否扩大上下文；本期未实测。

来源：[Ollama v0.40.25 发布记录](https://github.com/ollama/ollama/releases/tag/v0.40.25) · [模型包及输入类型](https://ollama.com/library/muse-glimmer-1.5) · [Meta 原始权重与说明](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)。

## 03｜72 小时回看｜DeepSeek 3FS：推理缓存不再只走普通文件

DeepSeek 于 12 月 18 日公开 3FS 的 `vnext` 分支。对推理团队有用的变化不是模型权重更新，而是新增纠删码，并提供直接调用存储块接口的缓存客户端。以相同提示前缀反复发起请求时，可把之前算好的注意力键值（KV cache）取回再用，不必让模型把同一段重算一遍。此前按普通文件读写缓存的集群，可以对照这两条路径的吞吐与尾延迟。

项目方记录的是一套专用 **300 节点**生产集群，承载约 **100 PiB** 缓存。同一天的聚合读取平均 **6.3 TiB/s**、峰值 **10.8 TiB/s**，读请求中位延迟 **14.7 ms**。最后一个数字只到存储读请求，不是模型的首字延迟；前两个也不是单机带宽。是否省算力仍取决于自家的前缀复用率、缓存命中和传输占用。公开的 MIT 分支和论文给了可复核的起点，不是生产部署保底。

来源：[12 月 18 日首个公开提交](https://github.com/deepseek-ai/3FS/commit/aa790ac36e2bb74ef06f2fba50da1ceaff3062f2) · [3FS 的缓存路径与生产数据](https://github.com/deepseek-ai/3FS/blob/vnext/README.md#2-kvcache) · [技术论文](https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf)。

## 每日 GitHub AI 热点

12 月 20 日 09:00 左右（北京时间）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)，并对照近七期。累计 star 和日榜增星分列；「stars today」不是滚动 24 小时，也不是质量或采用率。未实测这些项目。

| 仓库 | 累计 star | 日榜增星 | 用途与限制 |
| --- | ---: | ---: | --- |
| [Google GNM](https://github.com/google/GNM) | 2,859 | +329 | [Apache-2.0](https://github.com/google/GNM/blob/main/LICENSE)。72 小时回看：12 月 18 日 01:29 左右（北京时间）公开的 [GNM Prediction](https://github.com/google/GNM/blob/main/gnm/prediction/README.md)，在已有参数化头部模型之外，可从单目 RGB 照片或视频预测带表情的三维头部网格。文档的单人示例不是多人或全身追踪；视频流程依赖 FFmpeg。 |
| [anarlog](https://github.com/fastrepl/anarlog) | 11,049 | +598 | [MIT](https://github.com/fastrepl/anarlog/blob/main/LICENSE)。用本机音频转录会议并存入本地数据库。开启托管 AI 或可选云同步会改变数据去向；实时本地转录的明确支持对象是符合要求的 Apple Silicon Mac，Windows/Linux 仍为测试版。 |

[上一期：第 058 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-19.md)
