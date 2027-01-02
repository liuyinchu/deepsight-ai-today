# AI 前沿札记

> 更新日期：2027-01-02（Asia/Shanghai） · 第 072 期
>
> 信息范围：1 月 1 日 09:00 至 1 月 2 日 09:00（北京时间），并回看此前 72 小时内尚未收录的重要进展；出处注明原始日期。来源于 1 月 2 日核对，GitHub 日榜于 09:04 采样。

## 本期速览

- **Grok 5 开启测试版，独立评测显示较 4.7 明显进步。** 可申请测试，API 暂限特定企业团队；长上下文请求单价翻倍，推理档位并非越高越划算。
- **Code Vision 把视频测量任务交给编程代理。** 303 个样本中，九种视觉任务有五种取得更好的汇总分数；机器人积木跟踪表现最可靠，却仍不适合直接替代实时视觉与通用跟踪系统。
- **River-1-Base 发布 2.66 万亿参数的基础权重。** 每 token 激活约 528 亿参数，仍需 TB 级存储与分布式部署；公布的 750 万美元是按示例单价计算的预训练 GPU 成本，并非完整研发支出。

## 01｜72 小时回看：Grok 5 Beta，从模型能力到每项任务的真实成本

SpaceX Super Intelligence 在 12 月 31 日发布 Grok 5 Beta 正式介绍及开发文档。项目称新模型采用约 1.8 万亿参数的循环 Transformer，在部分层上重复计算，从而扩大有效计算深度；训练使用 100 万亿 token。它不是 Grok 4.7 的简单加长上下文版本，也不是已经普遍开放的 API。

**公开使用规格（12 月 31 日版 API 文档）：**

| 项目 | 当前条件 |
| --- | --- |
| 可用范围 | 可申请测试；API 仅向选定企业团队开放，未获资格的团队看不到模型 |
| 模型标识 | `grok-5-beta`；文本与图片输入、文本输出 |
| 上下文与输出 | 输入和输出合计 576,000 token；默认最多 128,000 输出 token，含推理及工具调用 |
| 常规价格（输入 / 缓存输入 / 输出） | 每百万 token 2 / 0.20 / 6 美元；Beta 期间折半为 1 / 0.10 / 3 美元 |
| 长输入价格 | 提示达到 256,000 token 后，整个请求适用两倍费率；Beta 为 2 / 0.20 / 6 美元 |

独立评测机构 Artificial Analysis 于 12 月 31 日发布测评：Grok 5 的 high 与 max 在 Intelligence Index 均为 60 分，前者每项综合评测任务的模型成本约 2.98 美元，后者 6.97 美元，相差约 57%。在终端操作基准 Terminal-Bench 4.1 上，Grok 5 max 约 68%，Grok 4.7 xhigh 约 25%。同一机构的知识工作 AA-Briefcase 则从 1,628 升至 1,822 Elo。该机构文章所列上下文为 500K，与开发文档的 576K 不同；实际集成应以官方 API 限制为准，不能推断测试已覆盖全部长度。

对需要处理论文、代码或长报告的用户，更有价值的问题是相同任务质量下，总 token、反复工具调用、耗时及总费用是否下降。综合分相同并不代表所有单项任务都相同；上述数字也不保证任意工作负载的成功率、实际账单或测试期结束后仍享有折扣。目前未开通或调用该模型，厂商内部工程测试不作独立性能结论。

来源：[正式发布](https://spacexsi.com/news/grok-5) · [Grok 5 Beta API 文档](https://docs.grok.com/developers/grok-5-beta) · [Artificial Analysis 独立测评](https://artificialanalysis.ai/articles/grok-5)。

## 02｜72 小时回看：Code Vision：用程序分析实验视频，哪些结果真的可靠？

12 月 31 日 16:35 UTC（1 月 1 日 00:35 北京时间），作者的公开仓库加入论文链接，后续讨论集中在普通编程代理能否取代专用视觉模型。来自 CMU、UCL 等机构的团队提出 Code Vision：输入一段视频、测量要求和输出格式，让 GPT-6.3 Astra 在 Codex CLI 0.177.4 中为单个样本编写程序、运行、查看结果并修订。程序可以读取全部视频帧并使用 NumPy、SciPy、OpenCV 等传统工具，但不训练新模型、不调用其他已训练预测器，也看不到标注答案。

论文由 500 个候选筛成 303 个样本，其中 229 个为没有已知项目开发使用记录的留出样本，另 74 个为比较样本；是否在模型预训练中见过这些公开数据仍未知。每次首次尝试最多 64 次模型请求、一小时，本地程序使用两核 CPU、5 GiB 内存；模型推理仍在远端。

| 任务（首次尝试口径） | 编程代理 / 专用模型 |
| --- | --- |
| 指代分割，30 段视频 | J&F 0.765 / 0.731，越大越好 |
| 点跟踪，75 段视频 | AJ 0.749 / 0.707（同时衡量位置与可见性） |
| 多目标跟踪，13 段视频 | HOTA 0.369 / 0.516 |
| 光流，12 段视频 | 平均端点误差 5.303 / 1.690 像素，越小越好 |

作者报告首次尝试有五种任务的汇总分数优于对应专用模型，但全样本中没有一种同时满足作者预设的统计显著性和基准有效输出覆盖条件。最强证据来自 47 段留出的机器人搬积木视频，首次点跟踪优势通过这两项条件；自然场景的跟踪仍由 CoTracker3 略占优势。深度、相机轨迹的独立来源数量很少，不能从少量场景外推。

另一个重要限制是时间：50 个样本的迭代编程对照中，允许模型观察并修改程序后，六项汇总分数改善，但均未通过九任务的多重比较校正；模型请求跨度中位数从 6.11 分钟变为 13.64 分钟。它为离线实验测量提供了一种可审查的实现思路，例如从视频中提取位移或事件时间，再人工核对标定、遮挡、像素误差及失败样本。专用模型则仍适合对速度、跨场景泛化或连续跟踪有严格要求的任务。这是论文作者的实验结果，未在本期独立复现；公开代码与数据中的原始视频授权需分别遵守。

来源：[论文 PDF（第 4–5、7 节与表 2）](https://hokindeng.com/code-vision.pdf) · [项目演示及结果](https://code-vision-model.com/) · [公开测试代码（Apache-2.0）](https://github.com/hokindeng/code-vision-bench) · [数据集](https://huggingface.co/datasets/Omni-Reason/code-vision)。

## 03｜72 小时回看：River-1-Base 的稀疏训练与 TB 级部署

River AI 于 12 月 31 日发布基础模型，权重仓库已可下载。其思路是将参数容量和每个 token 的计算量分开：每层 1,536 个路由专家仅选 16 个，并采用条件记忆及局部、全局混合注意力。总参数 2.66T、每 token 活跃参数 52.8B（非嵌入矩阵乘法口径），约 50.4 倍稀疏。原生上下文为 1,048,576 token；这仍是用于文本及代码续写的预训练 checkpoint，并非已做指令微调的聊天模型。

项目方称使用 2,304 块 GB300 GPU、15.42 万亿 token，持续模型算力利用率约 57.3%。预训练总计约 138 万 GPU 小时，按每小时 5.45 美元的示例租价计算约 752 万美元；报价不是实际支出凭证，也未涵盖完整研发、试验、数据与后训练成本。

**与 DeepSeek-V4-Pro-Base 的同一作者评测（贪心解码）：**

| 评测 | River-1-Base | DeepSeek-V4-Pro-Base |
| --- | ---: | ---: |
| SWE-bench Verified Func（232 项函数执行子集） | 59.91% | 44.40% |
| GPQA Diamond Base（198 项） | 57.07% | 51.52% |
| LongBench-v2（503 项、256K 上下文） | 50.50% | 47.71% |

上述函数执行子集不是标准 SWE-bench Verified 全榜成绩；长文测试统一在 256K，不是百万 token 端到端评测。模型偏向 STEM、代码与长文，作者亦报告部分常识回忆及多语言指标较弱。

相比活跃参数，部署者更应核对真实权重和条件记忆占用。Hugging Face 元数据显示 254 个权重分片、约 5.32 TB；模型卡所述 NVFP4/MXFP8 打包部署仍需约 1.71 TiB GPU 权重空间（EP16 分布）以及 437.1 GiB 主机内存存放 Engram 表，尚未计入缓存及运行开销。不能把它当成一台普通工作站可运行的 52.8B 模型。

许可也影响后续使用：1 月 2 日读取的 River Open Model License 第 10 条规定，利用此模型或衍生作品训练、微调或改进并对外发布的 AI 模型，名称须包含 “River”；第 11 条包含可接受用途约束。开放权重并非 Apache-2.0 式无限制开源。对有集群条件的研究者，值得观察的是独立训练复现与下游指令微调结果，而非仅比估算的 GPU 租赁成本。本期仅核对模型元数据、模型卡、许可与官方评测，未下载全量权重或运行模型。

来源：[River 技术说明](https://river.ai/river-1-base) · [权重及部署规格](https://huggingface.co/riverai-org/River-1-Base) · [HF 模型元数据](https://huggingface.co/api/models/riverai-org/River-1-Base) · [现行许可全文](https://huggingface.co/riverai-org/River-1-Base/raw/main/LICENSE)。

## 04｜中国人工智能法草案公开征求意见：智能体的授权范围成为具体议题

第 068 期已记录 12 月 28 日初次审议。新增进展是 12 月 31 日公布草案全文及说明，征求意见至 2027 年 1 月 29 日。全文共六章 81 条。与此前概述相比，开发者现在可以直接核对拟议条文，而不只是理解政策方向：

| 草案条文 | 对应用的含义 |
| --- | --- |
| 第 25、26 条 | 数据取得须合规；生成合成物的权益依法律及合同确定，无法确定时拟归使用者 |
| 第 27、47 条 | 民事活动中经智能体表达的意思原则上归于行为人，但允许相反证据推翻；提供者须显著提示授权范围、风险，对较高自主度的物理智能体另有场景义务 |
| 第 55–58 条 | 拟按重要性、自主化程度与潜在危害认定关键人工智能，区分通用性与行业性；提供者须设安全负责人、人工监督干预、重要升级安全测试与影响评估等 |

这对能代用户发消息、交易或操作设备的智能体尤其有实际意义：授权颗粒度、行为日志、权限撤销和实际操作者身份，都需要在系统设计阶段考虑。这些是**草案拟议规定**，认定细则和最终法律内容尚待后续程序，不是已经生效的新义务。

同一时段，美国纽约州 RAISE Act 已于当地 1 月 1 日正式生效。纽约州《一般商法》§1422 对受覆盖的前沿模型开发者要求：确定发生关键安全事件或获知足以合理相信该事件发生的事实起 72 小时内报告；若出现迫在眉睫的死亡或严重身体伤害风险，须在 24 小时内通知适当机关。两者阶段、覆盖对象及报告机制不同，不能把纽约州规则误解为对所有中国或美国 AI 应用的统一要求。

来源：[司法部平台转新华社初审说明](https://legalinfo.moj.gov.cn/pub/sfbzhfx/zhfxfzzx/fzzxyw/202612/t20261228_543518.html) · [草案原文 PDF 镜像](https://npcobserver.com/wp-content/uploads/2026/12/Artificial-Intelligence-Law-Draft.pdf) · [征求意见及起草说明](https://npcobserver.com/2026/12/31/china-ai-law-draft-npc/) · [纽约州现行法条](https://www.nysenate.gov/legislation/laws/GBS/1422)。

## 简讯

- **Anthropic 披露第三方防欺诈服务数据误传（12 月 31 日披露，1 月 1 日后续报道）。** 公司称误向 Sift 发送部分聊天、项目和 Artifact 标题及页面地址，某些标题或 URL 可能含原始提示；少数授权定位的移动端版本还涉及位置数据。网页与桌面端各套餐受影响范围为 2024 年 6 月至 2026 年 12 月，其他产品时期不同；公司称未发送完整对话或 API 请求与响应，终端 Claude Code 的标题不在所列范围。供应商正在协助删除，尚非已完成删除的证据。官方建议手机升级至 1.260709 或更高版本，网页重新加载、桌面端重启。[Anthropic 说明](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)。
- **72 小时回看｜ARD 1.0 与 Banyan：先找到指标定义，再向原始发布方取数。** Hugging Face 12 月 31 日发布说明，Banyan 描述 SEC、世界银行、美国人口普查局等超过 125,000 个公共变量，而不是复制所有数据表。需联网取最新数值；托管搜索入口不要求 API key，并不意味着所有原始数据均无访问限制。作者对 18 个多步公共数据问题、每种配置 720 次尝试报告平均耗时 130.8→45.9 秒、平均推理成本 4.30→2.15 美分，属于特定问题集的项目方评测。适合宏观、财报和研究数据检索，仍须核对单位、年份或报告期、修订数据与原始出处。[Hugging Face 发布与评测](https://huggingface.co/blog/agentic-resource-discovery)。
- **72 小时回看｜Xinference 5.2.0（12 月 31 日）。** 支持的 Xavier 部署在 vLLM、SGLang、TensorRT-LLM 扩缩容时保留可复用前缀 KV；兼容的 vLLM/SGLang 原地升级可复用 GPU KV。模型进程崩溃后的权重保留恢复仍须重建 KV，可能中断进行中的请求，因此不是所有升级或故障都可不停机。Python 最低版本升至 3.11，使用 3.10 的部署需先升级解释器。[发布说明](https://github.com/xorbitsai/inference/releases/tag/v5.2.0)。

## 每日 GitHub AI 热点

1 月 2 日 09:04（北京时间）读取 [GitHub Trending 日榜](https://github.com/trending?since=daily)，页面共 15 个仓库；累计 star 与 today 增量分列，today 不等于严格滚动 24 小时。对照第 065–071 期，选取未重复收录的三个项目，并明确已有版本与新变化。

| 仓库 | 累计 star | 日榜增星 | 用途、更新与限制 |
| --- | ---: | ---: | --- |
| [Unsloth](https://github.com/unslothai/unsloth) | 86,610 | +200 | [Apache-2.0](https://github.com/unslothai/unsloth/blob/main/LICENSE)，本机模型推理与微调。[v0.1.945-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.945-beta)（12 月 31 日 21:18）项目方报告 Qwen4 在 12 GB NVIDIA GPU、至少 48 GB RAM 上可支持约 131K 上下文；12 GB NVIDIA GPU、32 GB RAM 的 Linux 提示处理速度提高 1.23–1.45 倍。M5 Mac 加速要求 macOS 26.2+。这是测试版和指定硬件条件下的报告，不保证任意模型与上下文都能达到该速度。 |
| [llmfit](https://github.com/AlexsJones/llmfit) | 42,478 | +45 | [MIT](https://github.com/AlexsJones/llmfit/blob/main/LICENSE)，检测 CPU、内存、GPU 和模型量化配置，估算本地或集群推理可行性。1 月 1 日 15:18 主分支合并 [#1540](https://github.com/AlexsJones/llmfit/pull/1540)，修正 Kubernetes GPU 分区可能被计作整卡的情况；另有 [#1543](https://github.com/AlexsJones/llmfit/pull/1543) 修正 DeepSeek、GLM、Hy 等共享专家宽度计算。稳定版仍为 [1.1.28](https://github.com/AlexsJones/llmfit/releases/tag/v1.1.28)，主分支修复不等于已发版；估算不等于真实显存峰值和吞吐。 |
| [Speech-to-Speech](https://github.com/huggingface/speech-to-speech) | 14,763 | +195 | [Apache-2.0](https://github.com/huggingface/speech-to-speech/blob/main/LICENSE) 本地语音代理，可分别替换语音检测、识别、语言模型、合成模块，兼容 Realtime WebSocket/WebRTC 协议。当前 [v1.1.0](https://github.com/huggingface/speech-to-speech/releases/tag/v1.1.0) 是 10 月 25 日发布的旧版，并非今日发版；默认 Apple Silicon 建议 16 GB 统一内存，NVIDIA 机器建议 24 GB VRAM；12 月 27 日主分支合并 [#1013](https://github.com/huggingface/speech-to-speech/pull/1013)，TorchScript 不可用时支持 ONNX 语音检测。可选 Phonon 40M 默认权重 CC BY-NC 4.0，非商业使用，代码与各模型许可需分别核对。 |

星数仅代表关注度，不代表质量、安全、真实采用情况或本期实测。上期见[第 071 期归档](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2027-01-01.md)。
