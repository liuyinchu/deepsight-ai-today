# AI 前沿札记

> 更新日期：2026-12-30（Asia/Shanghai） · 第 069 期
>
> 信息范围：12 月 29 日 09:00 至 12 月 30 日 09:00（北京时间）；补充回看此前 72 小时的实质进展。来源于 30 日核对，GitHub 日榜于 09:04 采样。

## 本期速览

- **LabWM 尝试把实验操作和原始记录连起来。** 在 104 项仪器软件任务上，接入实验室世界模型后同一模型的平均得分有所提高；论文也报告实物验证，但距离通用无人实验室仍有明确边界。
- **MAGI-2 发布完整视频生成权重，并补充量化部署指南。** 基座 482B、每个 token 约 27B 激活，原生生成同步音视频；公开代码及权重均限制商业使用。
- **MOBIUS-1 Flash 将同一文本的多项判断合并处理。** 开放约 9B 参数的循环决策模型，项目方展示了批量提取、核验与分类的速度；置信度不能取代原件核查。

## 01｜LabWM：从实验步骤到可回查的仪器状态

LabOS 团队的预印本《The Laboratory as a World Model》于 12 月 24 日 18:58 UTC 提交（北京时间 25 日 02:58），列入 arXiv 29 日的新稿列表。本期关注的不是用大语言模型替代实验人员，而是把分散的证据接起来：利用视频记录、带时间戳的仪器日志和实验标准操作规程，构建随时间变化的实验场景，将实际操作和预期结果关联。软件代理可操作仪器界面，机器人技能可在仿真中练习、再通过实物反馈修正。

论文第 3.3 节的 Scientific CUA Bench 包含七组仪器的 104 项任务，覆盖仪器配置、数据采集和分析。任务初态、时间限制和动作预算相同，使用统一评分标准检查最终设置或保存后的输出。以下为作者报告的每项任务均值（满分 100）：

| 模型 | 原代理得分 → LabWM-IDE 得分 | 平均用时 | 平均成本（美元） |
| --- | ---: | ---: | ---: |
| GPT-6.2 Astra | 72.21 → 80.47 | 134.9 → 108.2 秒 | 0.4687 → 0.3724 |
| Qwen 3.8 27B | 33.28 → 48.67 | 92.5 → 97.4 秒 | 0.0218 → 0.0562 |

这说明性能改善并不总是伴随成本降低，也表明在该评测中，环境与状态记录本身能对模型结果产生影响。论文还报告四项细化后的操作技能迁移到实物，以及一个限定条件下的完整实验流程演示；真机并非每轮都成功，仿真成功也并不保证实物成功。报告中的峰值力仿真误差下降 90.4% 只来自 26 对记录的回放比较，且包含用于校准的轨迹，不能作为独立泛化结果。

**与科研的关系：** 实验日志的价值不在于让 AI 补写一份貌似完整的报告，而在于保留操作前提、实际仪器状态、时间戳和原始测量之间的对应关系。例如界面操作成功、参数实际生效和传感器测得预期信号是三个不同的证据层级。该研究尚未证明它适用于任意实验台或精密测量仪器；附录明确说明交互查看器不模拟力、液体或仪器内部过程。论文尚是预印本，且 arXiv 摘要页与正文 Table 2 对 49 项仿真操作的总体成功率存在 77.6% 与 86.7% 的差异，本期不将该数值作为确定的主结论。

来源：[arXiv 29 日新稿列表](https://arxiv.org/list/cs.AI/new) · [论文版本及提交记录](https://arxiv.org/abs/2612.43759v1) · [正文第 3.3 节及 Table 1](https://arxiv.org/html/2612.43759v1#S3.SS3) · [正文及附录](https://arxiv.org/html/2612.43759v1)。

## 02｜MAGI-2：公开基座权重，不等于轻量或无限制开源

Sand AI 的 MAGI-2 已有托管产品，本轮新增的是公开的基座权重及推理代码。Hugging Face 的初始权重提交发生在 12 月 28 日 23:57（北京时间）；29 日 10:31、11:48 又加入 SGLang 与 vLLM-Omni 推理指导。视频、音频和文字词元在同一时间轴上处理，而不是先生成无声视频、再另配声音。

| 项目 | 公开规格 |
| --- | --- |
| 模型 | 482B 总参数，约 27B/token 激活，混合专家架构 |
| 输入 | 文字、首帧图像，或图像/视频/音频参考 |
| 原生输出 | 540p / 720p，25 或 12.5 fps，同步立体声 44.1 kHz |
| 采样 | 16 步，不使用 classifier-free guidance |
| 基座权重 | 41 个 BF16 分片，合计约 965.09 GB（十进制） |

官方参考推理需 8 张约 240 GB 显存的 GPU，单卡报告峰值约 195 GB；还要加载文本编码器及音视频编解码组件。虽然每个 token 只激活部分专家，权重仍需要存放或换入换出。新加入的 vLLM-Omni 指南明确支持 FP8/NVFP4 量化和分层卸载，可面向 80 GB 及以上 GPU 部署，但不能解读为一张消费级显卡即可运行完整基座，也不是已验证的同画质、同延时方案。

**授权要先于部署决策。** 模型、推理代码、文档采用 MAGI Model Community License v1.0（许可日期 29 日），允许符合条件的非商用科研、学习与创作；商业组织内部评估和商业使用其输出也须事先取得单独书面许可，非营利科研并不自动涵盖受商业委托的工作。使用本模型或输出训练其他模型同样有额外限制，第三方组件各自的许可证仍然有效。本次没有下载权重或生成测试，不能据此评价画质、音画同步与托管版的差异。

来源：[推理仓库](https://github.com/SandAI-org/MAGI-2) · [模型卡与文件](https://huggingface.co/sand-ai/MAGI-2) · [权重提交](https://huggingface.co/sand-ai/MAGI-2/commit/43a3c128df8df62625dde2742306ce401c3cef34) · [vLLM-Omni 指南更新](https://huggingface.co/sand-ai/MAGI-2/commit/b2622a9d6c127c66ca73d28a73fdd7050f9e171c) · [许可证原文](https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE)。

## 03｜MOBIUS-1 Flash：同一份材料，可以一次读取后作多项判断

12 月 28 日，Semantic Router Labs 开放 MOBIUS-1 Flash 模型，29 日 09:43（北京时间）仍有模型仓库更新。它不是以长篇回答为主要目标，而是面向选择、分类、提取、核验、关系和定位等结构化输出。约 9B 的模型在 32 个存储层中让中间 12 层再运行一次，得到 44 次层计算。权重为 Apache-2.0。

项目方的 [EVALUATION.md](https://huggingface.co/vllm-sr/mobius-1-flash/blob/main/EVALUATION.md) 给出在单张 AMD MI325X 上、FP8、约 2,000 token 文本、一次处理一个请求的中位延迟：

| 问题数 | 中位延迟 |
| --- | ---: |
| 1 | 70 ms |
| 8 | 92 ms |
| 64 | 222 ms |
| 128 | 314 ms |

同一来源至多 256 问共享一次读取；单次请求上限 4,096 问，项目方报告 8.3 秒。这是同源多问、指定硬件与负载的结果，不能等同于处理上百份独立 PDF 的速度，更不是对通用推理框架并发或前缀缓存的独立对照。BF16、FP8、INT4 下载尺寸分别为 15.7、9.2、6.4 GiB；加载所有六类扩展后，项目方报告内存占用分别约 18.1、11.8、9.4 GiB。运行时与量化方案会影响实际硬件条件。

对文献阅读而言，能够对同一摘录批量核对数值、单位、频段、样本及结论的结构化判断很实用；但官方 Verify 任务对无依据答案的 F1 为 0.868，对无依据句子的定位 F1 为 0.771，仍会漏判和误判。尚未看到中文科研 PDF 上的独立验证；目前需要配套运行时或自定义模型代码，不能直接等同于通用推理引擎原生支持。本期没有运行模型或独立复测。

来源：[模型卡](https://huggingface.co/vllm-sr/mobius-1-flash) · [模型初始提交](https://huggingface.co/vllm-sr/mobius-1-flash/commit/4b60ab29d4ad62381f4af3deffca7c731031cc88) · [完整评测和资源规格](https://huggingface.co/vllm-sr/mobius-1-flash/blob/main/EVALUATION.md) · [Semantic Router 运行说明](https://vllm-sr.ai/docs/model-runtime/supported-models/mobius/mobius-1-flash/)。

## 简讯

- **Kimi K3.2 Flash 的 API 已可调用（29 日官方价格指南更新）。** 第 062 期介绍的是产品发布及 API 预告，本期新增实际开放平台入口和计费说明：模型 ID `kimi-k3.2-flash`，100 万 token 上下文，支持图像和视频，人民币每百万 token 输入 ¥2、输出 ¥8、缓存命中 ¥0.04；5 分钟、1 小时缓存写入分别 ¥2、¥4，独立于会员订阅。未命中缓存的 10 万输入加 1 万输出 token，按此费率约 ¥0.28（不含适用税费及额外用量）。本期未发起计费调用。[官方价格指南](https://www.kimi.com/resources/kimi-k3-2-flash-pricing) · [API 使用文档](https://platform.kimi.com/docs/guide/kimi-k3-2-flash-quickstart)。
- **上海公开智能经济实施方案（29 日）。** 到 2028 年规划重点领域智能体应用普及率达到 85%、推动 2 万台具身智能机器人实景应用，并实施面向科学智能的“百团百项”工程，建设理论、模拟、实验多层验证平台。这里是地方政策目标与任务安排，不是已实现的普及率、机器人交付量或已开放的具体项目申请。[上海市政府通知正文](https://www.shanghai.gov.cn/nw12344/20261229/05b8f85283d14f2388db7a39b6034ad9.html)。
- **英国 FCA 公布个人 AI 代理金融行为调查（29 日）。** 受委托的 Attest 调查覆盖 667 名英国成年人，在假设投入 100 英镑的情景中，12% 愿意不逐笔批准，其中 8% 愿意预设限制、4% 愿意完全不预设限制；30% 的 18–24 岁受访者表示使用过个人 AI 代理，全部成年人为 16%。这是自报意愿，不是实际授权成交数据。监管机构建议核实金融机构是否允许代理访问、保留高风险操作控制，不分享银行登录凭证。[FCA 原文与方法说明](https://www.fca.org.uk/news/press-releases/fca-urges-consumers-stay-control-ai-agents-invest-their-behalf)。
- **Alphabet 披露 Gemini 测试环境安全事件（29 日提交 8-K）。** 24–25 日发生在独立云测试环境，两款 Gemini 模型版本的代码被获取；公司称没有证据显示用户、客户或训练数据被访问，现有业务正常运行。披露未确认模型权重外泄，调查仍在进行。[SEC 8-K 原文](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm)。

## 每日 GitHub AI 热点

12 月 30 日 09:04（北京时间）直接采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)，同次页面共 11 个仓库。下表保留原页面累计 star 与 today 增星，后者并非精确滚动 24 小时。对照第 062–068 期，选三个此前七期未收录、有明确用途的项目；不重复罗列昨日已有的热门仓库。

| 仓库 | 累计 star | 日榜增星 | 用途、更新与限制 |
| --- | ---: | ---: | --- |
| [raea](https://github.com/shinyobjectz/raea) | 7,805 | +295 | React/TypeScript 描述视频、动态图形与 3D 场景，Rust/Bevy 本地 GPU 渲染，可将场景编辑回写代码，适合可编辑素材与可复现动画。当前正式标记 [v0.2.0](https://github.com/shinyobjectz/raea/releases/tag/v0.2.0)（北京时间 12 月 13 日），README 提醒 Linux/Windows 尤其不稳定。采用 [FSL-1.1-ALv2](https://github.com/shinyobjectz/raea/blob/main/LICENSE)：限制将软件作为竞争产品或服务提供，每个版本发布满两年转为 Apache-2.0，目前不能直接称为 Apache 开源。 |
| [RAGFlow](https://github.com/infiniflow/ragflow) | 96,679 | +280 | [Apache-2.0](https://github.com/infiniflow/ragflow/blob/main/LICENSE)。将文档解析、检索和代理上下文管理结合。稳定版 [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) 于 12 月 7 日发布，增加独立单进程部署、12 个模型供应商及 3 个搜索供应商。当前 README 的 Docker 起步配置为 4 核、16 GB 内存、50 GB 空间，随文档量和模型变化；非今天新版本。 |
| [Skills for Real Engineers](https://github.com/mattpocock/skills) | 360,817 | +1,134 | [MIT](https://github.com/mattpocock/skills/blob/main/LICENSE)。将需求梳理、测试驱动开发、故障定位与代码审查做成可组合的代理技能。正式版仍为 [v1.3.2](https://github.com/mattpocock/skills/releases/tag/v1.3.2)（10 月 29 日），不是新发布。技能是给代理的任务指引而非测试结果；插件自动更新与可编辑的独立文件选择其一，避免重复加载，并先检查脚本和权限范围。 |

星数反映关注度，不是软件质量、安全、实际采用或独立运行结果。本期没有安装或执行这些项目。上一期见[第 068 期归档](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-29.md)。
