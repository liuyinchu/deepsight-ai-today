# AI 前沿札记

> 更新日期：2027-01-01（Asia/Shanghai） · 第 071 期
>
> 信息范围：12 月 31 日 09:00 至 1 月 1 日 09:00（北京时间）；比较新近进展时明确标注 72 小时内回看。来源于 1 月 1 日核对，GitHub 日榜于 08:57 采样。

## 本期速览

- **千问音频 4 系列已有正式 API 文档。** 实时语音加入可打断的后台任务委托和分档计费，流式转写新增可选说话人区分，适合会议及语音助手开发。
- **小米 XR-2 公布真实操作结果。** 两台机器人在工厂工作站连续折叠 3,294 个箱子，陌生环境的组合任务仍明显困难；权重和 API 尚未开放。
- **LastKV 将全局注意力缓存从十层压到一层。** 开放代码与适配权重后，一份下游实测发现部分显存节省会被更慢的长输入处理和质量下降抵消。

## 01｜Qwen-Audio-4：语音助手一边对话，一边执行后台任务

阿里云百炼的模型更新记录在 12 月 30 日列出 Qwen-Audio-4 系列，31 日更新的 API 文档同时确认流式转写支持可选说话人区分。与只负责语音识别或合成的接口不同，`qwen-audio-4-live` 在同一个双向会话内处理语音交互、打断与任务委托。比如查询订单时，应用可以把查询交给后台业务系统，同时继续收集用户补充的信息，而不是让用户一直等待结果。

当前 Live API 的公开部署地区为新加坡和中国北京。开发者可以选择由自己的应用执行后台任务（Client 模式），或由平台调用配置好的后端模型（Responses 模式）。连接需要工作空间与 API 凭证。用户可以在执行期间补充、修改或请求取消任务，但业务动作是否真正撤销仍由后台系统决定。历史消息默认上限为 128 条、总计不超过 1 MiB，只能在第一次会话更新时传入。旧版 3.1 Live 的 WebSocket 路径仍可用但停止维护，官方要求迁移到新路径 `/api-ws/v1/live`。

**新加坡国际部署公开价格（不计免费额度和额外模型调用）：**

| 服务 | 价格及条件 |
| --- | --- |
| `qwen-audio-4-live` 活跃连接 | 0.000650 美元/秒，合 2.34 美元/小时 |
| 同一 Live 会话进入待机 | 0.000325 美元/秒，合 1.17 美元/小时，须收到待机事件；静音本身不算待机 |
| `qwen-audio-4-asr` | 0.00003 美元/秒，合 0.108 美元/小时输入录音，含静音 |
| `qwen-audio-4-asr-streaming` | 0.00005 美元/秒；按音频起点至最后识别句的终点计算，尾部静音不计 |
| `qwen-audio-4-tts` | 每万字符 0.20 美元，语音输出不另外计费 |

离线与流式 ASR（自动语音识别）均有 153 种语言及方言覆盖的官方规格。流式说话人区分可选择启用，并不意味着在任意口音、专业词汇或多人同时说话时都能准确归因。Live 的 Responses 模式还会另计后台模型实际 token 费用，以上连接时间价格不能视作整套代理的总成本。

对实验组会议记录、客服和语音助理而言，值得比较的是说话人时间戳、识别纠错、端到端延迟与实际会话成本，而非单看语言数。本期仅核对 API 和计费文档，没有调用付费接口，也没有核实开放权重。

来源：[阿里云模型更新记录](https://www.alibabacloud.com/help/en/model-studio/newly-released-models) · [Live 使用指南](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-live) · [ASR 支持语言](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/asr-model) · [官方价格](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/model-pricing)。

## 02｜72 小时回看：小米 XR-2，从一次动作演示走向连续工作

小米机器人团队于 12 月 30 日 14:42（北京时间，项目 README 提交时间）公开 Xiaomi-Robotics-2 技术介绍。团队报告同一套权重无需针对每项任务再微调，能在训练未见环境中完成 200 多种操作任务；这里的 200 多项是覆盖的任务数量，不能当成 100% 成功率。

三个层面的结果应分别看：

| 测试 | 观测或限制 |
| --- | --- |
| 开放任务定量评测 | 六类、96 次尝试，成功 52 次（54.2%），平均任务进度 78.1%；工具使用仅 5/18 成功 |
| 工厂工作站 | 全程 20 小时，两台机器人合计折叠 3,294 个箱子；团队曾借助仿真数据反复微调，并非直接用未经适配的模型 |
| RoboCasa365 仿真 | XR-2 总成功率 69.2%，XR-1 57.4%；未见组合任务只有 44.8%，低于已见原子任务的 88.3% |

前两组来自项目方；RoboCasa365 的数字同时可在 12 月 24 日更新的[基准榜单](https://robocasa.ai/leaderboard)核对。仿真成绩与工厂试验不是同一口径，20 小时也不意味着平均故障间隔、全产线通用性或无人工维护已经验证。

XR-2 的工程思路是结合多视角图像、动作历史与机器人状态生成后续动作。项目训练数据涵盖 20 多种机器人硬件配置，并对坐标系、夹爪表示和轨迹做统一处理；异步预填充则在执行当前动作时处理下一轮的历史输入。这是缓解实时控制延迟的设计，不代表任意硬件都可直接兼容。对实验机器人研究者，比短视频更值得关注的是成功率按任务拆分、失败恢复流程及实际部署条件。

截至本期，公开仓库只有项目介绍和 Apache-2.0 许可证，技术报告、权重及 API 仍标为后续发布。不能据仓库许可证断定未发布权重的许可或部署需求。

来源：[小米 XR-2 技术介绍、评测与演示](https://robotics.xiaomi.com/xiaomi-robotics-2.html) · [公开仓库及开放状态](https://github.com/XiaomiRobotics/Xiaomi-Robotics-2) · [RoboCasa365 榜单](https://robocasa.ai/leaderboard)。

## 03｜LastKV：少存九层历史，不保证端到端更快

12 月 30 日 08:01（北京时间，Hugging Face 创建时间），LastKV 项目公开 Qwen4-Preview 权重，配套 [LastKV](https://github.com/Zefan-Cai/LastKV) 代码采用 MIT，Qwen4 Preview 权重为 Apache-2.0。12 月 31 日 22:40，一个下游推理框架 Basalt 的开发者发布实际适配结果，提供了与原作者宣传不同的观察。

通常 Transformer 每层保留自己的历史键值（KV）缓存。LastKV 将输入划分为块，较老块只保留共享的深层 KV，当前及部分最近块仍保留逐层信息；模型需要专门训练或适配，不是给任意冻结模型加一个开关。对于 Qwen4-35B-A3B 的十层全局缓存，作者给出的 BF16 口径是每 token 从 20 KiB 降至 2 KiB，减少 90%。这是**全局 KV 的理论储存量**，不是整个模型显存减少 90%，也没有消除长输入注意力计算的开销。

下游 Basalt 试验采用自己的混合实现（保留四层完整历史、其余六层共享，而非原版十层变一层），比较了标准 NVFP4 KV 与迁移适配器后的同一权重。在预留 131,072 token 容量、输入 129,024 token、生成 256 token 时：

| GPU | 标准 / 混合 NVFP4 KV 进程显存 | 标准 / 混合总耗时 |
| --- | --- | --- |
| RTX 5060 Ti 8 GB | 5,150 / 4,820 MiB | 98.64 / 110.40 秒 |
| RTX 5090 | 21,290 / 20,960 MiB | 4.39 / 6.97 秒 |

5060 Ti 的解码速度从 59.4 提高到 64.1 token/s，但预填充变慢使整个请求多用 11.76 秒。作者还使用匹配的 Preview 权重评估七个长新闻摘要提示，在 RTX 5090 上，与普通 BF16 模型的 top-1 token 一致率从标准 NVFP4 的 93.37% 下降至 89.20%；这是输出分布一致性，不是事实准确率。

这个社区试验只覆盖单卡、单请求、有限任务，并且实现不等同原作者的 vLLM 方案；它不能推翻原作者在特定机器和并发负载下的性能数据。不过它提醒本地部署者：将内存分项、首 token 延迟、总耗时、并发吞吐及长文本任务质量放在同一张测试表上，比只看缓存压缩倍数有用。下游作者暂不推荐将其混合实现投入生产，本期未运行或下载任一权重。

来源：[LastKV 作者技术说明](https://zefancai.com/en/blog/lastkv/) · [Qwen4 Preview 权重元数据](https://huggingface.co/api/models/ZefanCai/LastKV-Qwen4-Preview) · [Basalt 31 日适配报告](https://github.com/jesdga95/basalt/issues/5659#issuecomment-8257006653)。

## 简讯

- **llama.cpp v1.3.0（12 月 31 日 22:33）。** 新增 GLM-5.4 文本推理、MiniCPM-o 5.5 文本/视觉及 Granite Docling V2 等支持，混合专家缓存可加入磁盘后备层，服务端支持持久化提示缓存、共享前缀及抢占调度；Unicode 专用 BPE 预分词引擎减少与 Hugging Face 实现不一致的问题。C/C++ 集成方还须检查 `llama.h` 与 `mtmd.h` 的参数与接口；磁盘缓存并不自动带来更低延迟，MiniCPM-o 的文本/视觉支持也不意味着完整双向音频已实现。[正式发布与 API 变动](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0)。
- **TinyASR：小型端侧语音识别的许可与分发要分别核对。** 12 月 29 日模型仓库改为 Apache-2.0；目前 Rust 源码主分支也为 Apache-2.0，但截至今日 crates.io API 仍只有 12 月 16 日发布的 0.1.0，登记 GPL-3.0-or-later。31 日有下游用户请求新版代码包及可配置 CPU 特性；今日 05:13 合并修正流式 Zapformer 未结束尾帧的 [#170](https://github.com/dkaraush/tinyasr/pull/170)，尚无新 crate。项目报告单个 INT4 模型压缩下载约 30–38 MiB、约 100 MiB RAM，覆盖 75 种语言/文字变体（HF 语言标签 74 种）。适合离线转写评估，不应把作者基准外推为任意录音准确率。[模型卡](https://huggingface.co/TelegramMessenger/TinyASR) · [许可更新记录](https://huggingface.co/TelegramMessenger/TinyASR/commits/main) · [源码 Cargo.toml](https://github.com/dkaraush/tinyasr/blob/main/Cargo.toml) · [注册表版本元数据](https://crates.io/api/v1/crates/tinyasr) · [下游请求](https://github.com/dkaraush/tinyasr/issues/106)。
- **72 小时回看｜强化学习后训练研究的重复训练审计。** 12 月 30 日 04:46 提交的预印本从 2025 年 7 月至 2026 年 6 月公开方法清单随机抽取 300 篇，292 篇符合范围，只有 31 篇（10.6%）明确报告主要对比的独立重复训练。240 篇可提取百分点增益的中位数为 1.9 点；其中 117 项能与已有波动资料匹配，以匹配组中位波动计算，44 项超过 1.96 倍差值标准误。该研究采用模型辅助审读，并以其他论文的波动估计代替部分缺失值；不意味着其余提升是假的。读者应优先查看每个方法的独立训练次数、跨运行方差及测试集选择规则，而非仅重复抽样回答。[论文全文和方法](https://arxiv.org/abs/2612.47345)。
- **Engram v3.10.0（12 月 31 日 23:41）。** 为 Antigravity CLI 新增本地会话登记和每轮提示保存钩子；Claude Code 与 Codex 不再启动时预载全部项目记忆，改成按需查找，压缩后仅恢复当前会话。旧使用者需同时升级相关插件和二进制，Antigravity 钩子仍需独立配置，子代理提示不保存；未验证 Codex 真实压缩和 Antigravity Windows 内实际执行。[发布说明](https://github.com/Gentleman-Programming/engram/releases/tag/v3.10.0)。

## 每日 GitHub AI 热点

1 月 1 日 08:57（北京时间）读取 [GitHub Trending 日榜](https://github.com/trending?since=daily)，页面共 11 个仓库。累计 star 与页面 today 增量分别列出，today 并非严格滚动 24 小时。对照第 064–070 期，选择以下四项确有用途及进展的项目。

| 仓库 | 累计 star | 日榜增星 | 用途、更新与限制 |
| --- | ---: | ---: | --- |
| [raea](https://github.com/shinyobjectz/raea) | 9,578 | +318 | 第 069 期介绍过 v0.2.0；本次 [v0.3.1](https://github.com/shinyobjectz/raea/releases/tag/v0.3.1)（31 日 04:19）支持 Vulkan 硬件光追，项目方在 RTX 4070 的单个玻璃场景报告 2.1 → 0.07 秒/帧，未验证 AMD/Intel；Linux NVIDIA 加速尚有已知问题。新版渲染效果可能变化。[FSL-1.1-ALv2](https://github.com/shinyobjectz/raea/blob/v0.3.1/LICENSE) 限制竞争服务，满两年方转 Apache-2.0。 |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | 227,377 | +1,189 | 继昨日正文剪裁之后，31 日 19:00 主分支合并 [#6856](https://github.com/firecrawl/firecrawl/pull/6856)，将可选 GBDT 正文剪裁扩展为 128 特征，保护价格卡、规格、定义列表等非长文内容；21/21 保真样例为作者测试，仍默认关闭，未确认已部署。网页研究可避免把结构化价格误删；[AGPL-3.0](https://github.com/firecrawl/firecrawl/blob/main/LICENSE)。 |
| [DeerFlow](https://github.com/bytedance/deer-flow) | 88,285 | +376 | [MIT](https://github.com/bytedance/deer-flow/blob/main/LICENSE) 长任务代理框架。31 日 16:51 合并 [#10114](https://github.com/bytedance/deer-flow/pull/10114)，修复压缩上下文时工具成功与失败的文本可能相同、状态却丢失的问题；最终补丁兼顾纯文本块列表与普通字符串，PR 作者报告相关 539 个测试通过。非已验证真实 Gateway 调用；稳定版仍为 v2.2.0。 |
| [Hatchet](https://github.com/hatchet-dev/hatchet) | 8,764 | +35 | [MIT](https://github.com/hatchet-dev/hatchet/blob/main/LICENSE) 后台任务、持久化工作流及代理编排框架。今日 04:35 的 [Ruby SDK 0.16.0](https://github.com/hatchet-dev/hatchet/releases/tag/rb/0.16.0) 增加 outbound webhook 的管理接口，可在任务启动、完成、失败或取消时发送签名请求。适合长任务状态通知；接收端仍须验证签名、处理重试与幂等，不等于模型调用恰好一次。 |

星数仅是关注度，不代表软件质量、安全或实际采用。本期未安装或执行上述项目。上期见[第 070 期归档](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-31.md)。
