# AI 前沿札记

> 更新日期：2026-12-27（Asia/Shanghai） · 第 066 期
>
> 信息范围：12 月 26 日 09:00 至 12 月 27 日 09:00（北京时间），兼顾过去 72 小时尚未收录的重要进展；来源于 27 日核对，GitHub 日榜于 08:59 采样。

## 本期速览

- **智源 BrainToken 把三种物种的八类神经与行为记录转为离散词元。** 开放编码器、重建模型和科研工具接口；脑科学研究者可以直接研究重建信号能否保留实验结论，而不是只能参考模型评分。
- **Mistral 研究者提出 CREMA，针对异步强化学习中的训练崩溃。** 在 Mistral 5 Nano 的六类推理题实验中，200 步后正确率达到 93.2%，但每种配置只训练了一次；尚不能直接推广到所有训练任务。
- **DeepSeek 独立搜索接口加入以文搜图、以图搜图。** 对图表溯源、资料检索和多模态应用有用；搜索结果中的临时图片链接仅有效七天。

## 01｜智源 BrainToken：从脑信号到统一词元，压缩后还能否复现实验？

智源研究院 12 月 25 日发布 BrainToken，26 日在智源社区公开技术解读。这次开放的是 Brainμ 基础模型的编码与重建组件，而不是完成训练的 Brainμ 1.0。相较 8 月面向小鼠的 Brainμ0，使用同种架构扩展到人类、猕猴、小鼠的脑信号，以及跨物种行为和外周生理记录。

脑电、功能磁共振与钙成像的采样方式、空间尺度和物理含义差别很大。BrainToken 先按不同模态切分观测数据，经卷积与 24 层 Transformer 编码，再用八组各含 4,096 个条目的码本量化；每个输入块形成一个由八个编号构成的词元，解码器据此重建信号。比如人类 EEG 的一个数据块覆盖八个电极、八个时间采样点。**四个模型采用相同的架构和词元接口，但不是一个共享全部权重、可以不区分输入物种的模型。**

| 公开模型 | 编码器参数 | 包含解码器在内的总参数 |
| --- | ---: | ---: |
| Human | 357M | 785M |
| Monkey | 355M | 783M |
| Mouse | 323M | 717M |
| Behavior | 310M | 650M |

项目方称训练数据来自约 1,000 个数据集和合作队列，累计记录约 89.9 万小时。发布材料报告在 201 组测试样本中实现约 115 倍的压缩，人类头皮 EEG 重建与原始波形的 Pearson 相关系数达到 0.9968；在 60 项下游评测中的 42 项超过所比较的专用参考模型。这些分别是该团队在特定测试中报告的压缩率、波形相关和任务对比，不是所有实验数据的统一误差界。

更值得关注的是它直接检验了科学结论：团队从 International Brain Laboratory 与 Cogitate Consortium 2025 年的两项研究选取三类分析（小鼠全脑决策表征、fMRI 类别解码和颅内脑电类别解码时间），保持原分析代码及参数不变，将输入替换为词元重建数据，再观察是否能得到相同的主要结论。项目页报告三项分析结论一致，完整系统评估仍待 Brainμ 1.0 技术报告。

**科研使用条件。** BrainToken 代码采用 Apache-2.0，仓库提供 CPU/CUDA 示例（Python 3.10+、PyTorch 2.4+）；示例将一个 64 通道 EEG 试次编码成 1,328 个词元。配套 Brainμ-MCP v0.5.1 于北京时间 25 日 21:10 发布，使用官方 BrainToken 0.1.0 实现、兼容已下载的 1221 权重，修正 MEG 非整数传感器分量索引被静默截断的问题；MCP 服务要求 Python 3.12+。数据许可仍需分别核实。

对精密测量及其他科研数据处理也有启发：相关系数高不代表幅值、相位、窄带谱峰和极小信号都没有失真。采用有损表示前应根据实际科学问题比较统计量、频谱及分析结论，并保留原始数据。不能因为这几项复现成功就认定编码器适用于其他传感器或临床任务。本期核查了公开材料，未复跑实验。

来源：[智源 26 日技术解读](https://hub.baai.ac.cn/view/61095) · [项目页与三项复现](https://brainmu.com/braintoken) · [模型规格与代码](https://github.com/BAAI-Brain-Inspired-Group/braintoken) · [人类模型权重](https://huggingface.co/baai-brain/braintoken-1221-human) · [代码许可](https://github.com/BAAI-Brain-Inspired-Group/braintoken/blob/main/LICENSE) · [Brainμ-MCP v0.5.1](https://github.com/BAAI-Brain-Inspired-Group/brainmu-mcp/releases/tag/v0.5.1)。

## 02｜72 小时回看｜CREMA：生成器落后于训练器时，如何让强化学习保持稳定？

12 月 24 日 21:13（北京时间），Mistral AI 研究者 Laurence Aitchison 提交 CREMA 预印本。大模型强化学习的生成器通常不会在每一次优化后立即同步权重；生成答案的策略可能较旧，推理精度及 MoE 专家路由也可能与训练侧不同。直接将旧生成结果用于新策略更新，可能造成训练不稳定。

CREMA 不使用重要性比率修正，也不依赖重放生成时的专家路由。它在 REINFORCE 更新中对得分函数进行中心化，同时以训练器的指数移动平均（EMA）作为参考策略，逐 token 加入 KL 散度惩罚，避免新策略偏离参考策略过远。理论结果基于固定生成器和固定参考策略等理想条件；实际异步训练采用近似实现。

实验用 Mistral 5 Nano（512 专家 MoE），生成侧 FP4、训练侧 BF16/FP8，每八个优化步骤同步一次生成器，学习率为作者常用值的四倍。六种 Reasoning Gym 题型各取 1,536 个训练提示与 128 个留出提示，200 步结果如下：

| 方法 | 留出集 Pass@1 | 正常终止比例 |
| --- | ---: | ---: |
| 监督微调底座（第 0 步） | 35.0% | 99.0% |
| CREMA | 93.2% | 96.7% |
| CREMA（不使用 KL baseline） | 91.0% | 98.7% |
| CISPO + 路由重放 | 47.1% | 73.7% |
| 仅得分中心化 | 63.5% | 79.4% |
| 普通 REINFORCE | 0.0% | 0.6% |

这些不是不同模型的排行榜，而是同一模型、指定超参数下的作者实验。每种配置只有一轮训练；CREMA 的 93.2±0.7% 中误差是 768 个留出提示的标准误差，每个提示生成两次，共 1,536 次尝试，并未覆盖不同训练随机种子的方差。

这项工作的价值是减少训练与生成系统为保持一致性所引入的额外机制；如果能在不同模型、更新频率、训练负载和真实工具任务中复现，异步后训练可能获得更好的稳定性与工程简洁性。当前证据还不足以说明端到端成本降低多少，也不能断言 CREMA 普遍优于经过充分调参的其他方法。

来源：[预印本提交历史](https://arxiv.org/abs/2612.40955v1) · [论文第 3、5 节及表 1](https://arxiv.org/html/2612.40955v1)。

## 03｜回看 12 月 25 日｜DeepSeek 搜索 API：检索到图片，不等于生成图片

DeepSeek 25 日更新独立 Search API，新增 `text_to_image`（文字检索图片）和 `image_to_image`（图片检索相似图片），并支持在后者中指定图片的局部区域和辅助文字查询。这里变化的是直接调用的搜索接口，而非新推出图像生成模型。

| 使用条件 | 官方文档 |
| --- | --- |
| 每次返回结果数 | 1–50 |
| Base64 解码后图片大小 | 最多 32 MiB |
| 独立 Search API 价格 | 每千次成功且非空请求 0.75 美元 |
| 速率上限 | 每账号 100 QPS，文字与图片搜索共用 |
| 图片及缩略图临时链接 | 有效期七天，过期返回 HTTP 410 |

模型侧服务端工具执行的搜索不另计搜索费，但模型 token 仍计费；直接调用 Search API 则按上表计费。返回的原始网页、图片原始地址和 DeepSeek 临时图片地址是不同字段；图片原始地址不一定提供或可访问。

研究者若用图片寻找论文图表、实验设备或来源网页，可以将图像局部区域作为查询条件，再回源确认作者、发表时间和图注，而不是把视觉相似视为证据。长期归档应保留原始来源链接及获准使用的素材，不能依赖临时链接长期展示，也不能因搜到图片就认为取得了转载许可。本期仅核实 API 文档与变更记录，没有调用付费接口。

来源：[12 月 25 日变更记录](https://api-docs.deepseek.com/updates/#search-api-now-supports-image-search) · [图片检索请求、链接有效期](https://api-docs.deepseek.com/guides/search/#image-search) · [计费及配额](https://api-docs.deepseek.com/guides/search/#billing)。

## 简讯

- **日本 NII 另发布全双工音频模型 LLM-jp-Live。** 12 月 25 日公告的模型以 LLM-jp-4 8B Instruct 为起点，利用 LoRA、流式 Whisper 编码器与 Moshi 音频生成模块，约 5 万小时合成对话及真实数据训练，使模型能够边听边说、处理打断。NII 报告人类对话总体评价与 Haru-122B Preview 未出现显著差异（不等同于证明同等性能），并指出仍需改进口音、可懂度和对话一致性。模型以 80 ms 为输入输出处理步长（非端到端延迟）。模型卡标注 Apache-2.0，部分音频模块从 CC BY 4.0 的 Moshi 权重出发训练；约 1.92 GB 的发布权重不含基础 LLM、Whisper、Mimi，运行时仍需下载这些依赖。这独立于上期的 4.2 文本推理模型。[NII 公告](https://www.nii.ac.jp/news/release/2026/1225-2.html) · [模型卡与许可](https://huggingface.co/llm-jp/llm-jp-live-v1) · [音频演示](https://llm-jp.github.io/llm-jp-live-v1/)。
- **Sakana AI 获选承担日本物理 AI 研究项目。** NEDO 于 25 日公布从五份申请中确定的计划实施方，项目覆盖 2026–2028 财年。Sakana 拟从预训练开始开发用于代理的语言模型与学习物理行为的世界模型，并先在中小规模模型检验方法再扩展。这是研发项目确定，不是新的 Sawara 权重发布或机器人实测成果。[NEDO 决定](https://www.nedo.go.jp/koubo/CD3_100447.html) · [Sakana 项目说明](https://sakana.ai/nedo-sawara/)。
- **Codex 额度动态（待确认）。** 多家监测及报道转述 Tibo 北京时间 26 日 06:49 的公开帖子，称第一轮重置大多已生效，第二轮计划在 27 日 08:00 前完成。截稿时尚未直接核实原帖或官方完成公告，不据此认定所有账户已到账，也不推断适用套餐、额度类型及有效期。[报道与原帖出处](https://sysnote.net/news/openai-s-tibo-rolls-out-a-christmas-codex-usage-limit-reset-and-announces-a-seco)。

## 每日 GitHub AI 热点

12 月 27 日 08:59（北京时间）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)，检视 15 个项目并与第 059–065 期比对。以下为页面同期显示的累计星数和 today 增量，并非严格滚动 24 小时统计。近期反复上榜但没有新的实质变化的仓库不再罗列。

| 仓库 | 累计 star | 日榜增星 | 用途、更新及限制 |
| --- | ---: | ---: | --- |
| [MinerU](https://github.com/opendatalab/MinerU) | 86,324 | +71 | [4.5.6](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.6-released) 于 27 日 04:15 发布，将图表/代码主体与已绑定的同页题注、脚注合并定位，Middle JSON 升至 2.1。自己按坐标裁图的科研文档流程需从顶层 `bbox` 改读 `block.body.bbox`，同步升级 SDK、服务端与 WebUI，依赖 docvortex 0.10.x。[许可](https://github.com/opendatalab/MinerU/blob/master/LICENSE.md) 为 Apache-2.0 加附加商业门槛与在线服务标识义务，不是纯 Apache-2.0。 |
| [Future AGI](https://github.com/future-agi/future-agi) | 6,482 | +906 | 自建模型网关、追踪与评估平台。[v1.68.2](https://github.com/future-agi/future-agi/releases/tag/v1.68.2)（25 日 22:15）修复 Gemini 并行工具调用签名 ID 的处理。主体 [Apache-2.0](https://github.com/future-agi/future-agi/blob/main/LICENSE)，`ee/` 使用[企业许可](https://github.com/future-agi/future-agi/blob/main/LICENSE-EE)，部分评估功能需要企业授权。本地部署默认有注册及使用量遥测；README 明确注册可能包含管理员邮件地址及域名，敏感环境应先核对并配置退出或网络隔离。 |
| [OpenUI](https://github.com/thesysdev/openui) | 26,807 | +938 | [MIT](https://github.com/thesysdev/openui/blob/main/LICENSE)。用预先定义的组件与紧凑的描述语言把模型输出逐步渲染为界面；支持 React、Vue、Svelte 等。近期 [Vue Lang 1.3.2](https://github.com/thesysdev/openui/releases/tag/%40openuidev/vue-lang%401.3.2)（24 日 04:37）等运行时引入查询刷新、保留筛选条件及已有数据。适合做结构化可交互结果的应用开发，仍需限制允许的组件和后端操作，不把模型生成界面视为动作授权。 |

[上一期：第 065 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-26.md)
