# AI 前沿札记

> 更新日期：2026-12-25（Asia/Shanghai） · 第 064 期
>
> 信息范围：12 月 24 日 09:00 至 12 月 25 日 09:00（北京时间）；补充回看注明原始发布日期。来源于 12 月 25 日核对，GitHub 日榜于 09:05 采样。

## 本期速览

- **腾讯 Hy4.1 flash 同时放出原精度与 INT4 权重。** 重点改善办公和电脑操作；量化版权重文件仍超过 200 GB，大型模型服务商还需留意商业许可条件。
- **《Nature》量化论文中的虚假引文。** 作者估计，仅 2025 年四个学术文献库就多出约 12.8 万条指向不存在作品的引用；有实际作者名、甚至已进入期刊，并不保证引文有效。
- **阿里 HappyOyster 1.5 Adventure 将互动世界的单次时长提高到 10 分钟。** 开发者可以实时用自然语言改变场景，但旧版本生成的世界不能直接迁移。

## 01｜Hy4.1 flash：同一模型两种精度，办公任务为何是本轮重点？

腾讯在北京时间 12 月 24 日 12:05 左右更新发布 Hy4.1 flash 及官方 INT4 量化版权重，随后更新模型卡。据模型卡，模型接受文字、图片并输出文字，支持 1,048,576 token 的上下文。约 2,200 亿总参数包含 635 亿 Engram 参数（通过哈希检索的词组表示），文本每 token 激活约 113 亿参数。

| 对照项 | 本次可核实的规格 |
| --- | --- |
| 原精度权重 | Hugging Face Safetensors 文件合计约 440.5 GB |
| INT4 权重 | 同口径约 215.4 GB，包含保留较高精度的部分，并非全模型统一 4 bit |
| 产品使用 | 官方称 WorkBuddy 已可用新模型做电脑操作 |
| 本地推理 | 官方示例使用专门的 vLLM 或 SGLang 容器；Transformers 示例暂需指向未合入主干的 PR |

此次比较有意义的是后训练。在 WorkBuddy 的工具与执行环境中纳入强化学习，并扩展表格、文档和演示任务后，官方报告 OSWorld 2.1 的任务成功率由上一版的约 68.1% 提升至 74.9%，相差 6.8 个百分点。该结果来自腾讯自身评测，不是在任意电脑、任意任务上的成功率；官方明确表示跨应用协调和专业工作流仍需改进。

**商业许可比单纯下载权重更需要注意。** 腾讯 Hy License 1.0 第 10 条不同于 Apache-2.0：运营 MaaS（向第三方提供远程模型推理或微调服务）的实体及其关联主体，若任意连续 12 个月全球合计总收入超过 5,000 万美元，或者将模型用于月活超过 1 亿的产品或服务，需取得腾讯另行书面许可。仅内部使用且不向第三方提供模型、衍生物及输出，有特定豁免。量化、微调亦受衍生作品条款覆盖。

对于自建推理服务，模型参数激活量主要影响每 token 的计算，而实际部署仍需处理大规模常驻权重、跨卡通信和上下文缓存。此处核实了模型文件元数据及许可，未下载或运行；不能根据活跃参数规模推断单卡可用。

来源：[腾讯模型卡](https://huggingface.co/tencent/Hy4.1-flash) · [原精度文件元数据](https://huggingface.co/api/models/tencent/Hy4.1-flash) · [INT4 文件元数据](https://huggingface.co/api/models/tencent/Hy4.1-flash-INT4) · [Hy License 全文](https://huggingface.co/tencent/Hy4.1-flash/raw/main/LICENSE)。

## 02｜回看 12 月 23 日｜科学论文的引文幻觉，不仅是错一个 DOI

Zhenyue Zhao、Yihe Wang、Yian Yin 等作者（康奈尔大学与加州大学伯克利分校合作）于 12 月 23 日在《Nature》发表论文，研究 2020–2025 年 arXiv、bioRxiv、SSRN 和 PubMed Central 中的虚假引用。

研究并不是把搜不到的引文一律认作 AI 编造。作者把引文标题与学术数据库、Google Scholar 进行匹配，使用 2022 年末以前相对稳定的未匹配率作为基线，再估计后来超过基线的部分。拼写错误、数据库漏收及其他原因本来就可能导致未匹配。根据两所大学的作者研究介绍，估计 2025 年有 128,193 条虚假引用；这不是逐条证明由某个人或某模型生成。

| 2025 年下半年文献库 | 相比各自基线的额外未匹配引文比例 |
| --- | ---: |
| SSRN | 1.71% |
| arXiv | 0.39% |
| PubMed Central | 0.30% |
| bioRxiv | 0.16% |

各库基础比例、数据范围及学科不同，数字不能用来给平台做质量排名。论文摘要进一步指出，虚假引用常常使用真实作者名，可能将原本没有发表的成果归功给知名学者；而且错误散落在许多论文里，并非仅集中在少数明显劣质稿件中。

值得特别警惕的是，有些研究工具会先输出一个似乎合理的文献标题，再给出基于它的技术结论。对于需要追溯实验条件、数学推导或具体性能数字的科研工作，建议分成两个动作：首先核对出版商页面上的标题、作者和 DOI，再去正文的对应图表或公式检查它是否真的支持结论。真实存在的论文也可能被错误引用。

本期可核实论文摘要、作者机构的研究介绍及统计口径；期刊全文访问失败，因此不外推未读的模型、领域或样本细分结果。

来源：[Nature 论文（2026-12-23）](https://www.nature.com/articles/s41586-026-11457-9) · [UC Berkeley Haas 研究介绍](https://newsroom.haas.berkeley.edu/fake-citations-are-spreading-through-academic-research-and-peer-review-misses-nearly-half-of-them/) · [Cornell 研究介绍](https://news.cornell.edu/stories/2026/12/ai-sometimes-gives-credit-where-its-not-due-research-citations)。

## 03｜回看 12 月 22 日｜HappyOyster：生成一段视频，还是进入一个能互动的世界？

阿里云百炼 12 月 22 日的模型上架记录公布 HappyOyster 1.5 Adventure。它使用文字描述和首帧图像生成实时可互动的视频流，而非只生成固定时间轴的一段视频。与 1.0 相比：

| 功能 | 1.0 → 1.5 |
| --- | --- |
| 单次会话时长 | 60、90 或 120 秒 → 可选 60–600 秒整数秒 |
| 分辨率 | 新版本可在创建世界时选择 480p 或 720p |
| 互动 | 新增挥手、拍手及拾取物品等预设动作；新增自由文本指令改变场景及角色行为 |

它更适合游戏原型、影视场景预演及互动展示。服务器端负责创建世界并换取临时凭证，Android、iOS 或 Web 客户端通过实时传输 SDK 接收画面并发送控制。接口接受自然语言指令不等于动作已经执行，接入方应查看会话状态。旧 1.0 世界与会话绑定创建版本；想迁移到 1.5，需从原始输入重新创建，不能只换模型名。官方发布记录列出新加坡、美国及中国内地的相应部署范围。

这是实时生成视觉内容的产品接口，不能把时长扩展解读为物理仿真已经准确或空间状态可持续保存超过 10 分钟。本期未订购服务或实测延迟、视觉一致性。

来源：[阿里云版本上架记录](https://www.alibabacloud.com/help/zh/model-studio/newly-released-models) · [HappyOyster 概览](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/happyoyster-overview) · [接入与跨版本限制](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/happyoyster-integration-flow)。

## 简讯

- **SenseNova Decision 4B 的 Q8 权重现已可下载。** 昨日第 063 期截稿时尚无量化权重，今日核实官方仓库中已有 4.5 GB 的 Q8_0 主文件及 672 MB 的 F16 视觉投影文件，合计约 5.17 GB（不含运行时额外内存）。两文件均需按相应的多模态使用场景部署；不能把 5.17 GB 文件大小直接当作显存要求。Apache-2.0。[文件列表及许可证](https://huggingface.co/sensenova/SenseNova-Decision-4B-GGUF-Q8/tree/main)。
- **上海完善 AI 一人公司（OPC）扶持措施。** 12 月 23 日公布政策，24 日披露操作细节。符合条件的创业主体可通过市级平台获得每月最高 5,000 元、累计最高 5 万元的词元补贴额度；并非向所有个人现金发放，而是依托 OPC 社区实施。[上海市政府政策解读](https://www.shanghai.gov.cn/wzjd/20261223/341d97cee5394d2fa93bb7235572850a.html) · [24 日实施信息](https://www.shanghai.gov.cn/nw4411/20261224/d57285f74323437baf8964857860584c.html)。

## 每日 GitHub AI 热点

12 月 25 日 09:05（北京时间）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)，比对第 057–063 期。下列为榜单显示的累计 star 与当日增量，后者不是严格滚动 24 小时统计。此处选择有具体用途及新变化的项目，未安装或运行。

| 仓库 | 累计 star | 日榜增星 | 用途、更新及限制 |
| --- | ---: | ---: | --- |
| [Horizon](https://github.com/Thysrael/Horizon) | 16,944 | +361 | [MIT](https://github.com/Thysrael/Horizon/blob/main/LICENSE)。北京时间 12 月 24 日 15:45 发布 [v2.0.0](https://github.com/Thysrael/Horizon/releases/tag/v2.0.0)，支持给新闻和长技术文章分别定义筛选、分析和输出规则。升级前须删除旧配置顶层 `filtering`、`version`，按 [迁移指南](https://github.com/Thysrael/Horizon/blob/v2.0.0/docs/upgrading.md) 调整。主分支随后更新了 Brotli 相关依赖；该修复不属于原始 2.0 标签。[提交记录](https://github.com/Thysrael/Horizon/commit/4791f6bf46553cd46e2aef6ed8e6c0275745c208)。 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,775 | +75 | [主体 MIT、企业目录另有许可](https://github.com/BerriAI/litellm/blob/main/LICENSE)。回看 12 月 23 日 05:49 北京时间发布的 [1.115.0](https://github.com/BerriAI/litellm/releases/tag/v1.115.0)，新增可持久化的 Gateway Chat、虚拟密钥 IP 限制；需核对 MCP 内部主机白名单及模型别名。依赖 Pro 或 ultrafast 模式时，发布说明要求显式调用旧模型 ID，不能假设 `gpt-astra-latest` 仍指向 GPT-6.2 Astra。 |
| [Monty](https://github.com/pydantic/monty) | 9,860 | +118 | [MIT](https://github.com/pydantic/monty/blob/main/LICENSE)。Rust 编写的 Python 子集解释器，用于执行模型生成的计算代码。主分支北京时间 12 月 25 日 01:10 合并 [Path.read_text 行尾转换](https://github.com/pydantic/monty/pull/1747)，改善跨平台文本处理；未确认纳入正式发布版。沙盒默认不提供宿主文件、网络或环境变量，需通过显式挂载或函数访问。并非完整 CPython，也不保证任意第三方库可运行。 |
| [Gemini DemoLab](https://github.com/google-gemini/demolab) | 9,396 | +560 | [Apache-2.0](https://github.com/google-gemini/demolab/blob/main/LICENSE)。研究和交互演示技能库。北京时间 12 月 24 日 23:00 合并 [deep-research 多语言修复](https://github.com/google-gemini/demolab/pull/12)，让最终报告按用户语言生成；配套研究图示技能可组织可核对的数据。仓库提供工作流指令，不附模型权重或搜索权限，目前未见正式 release。 |

[上一期：第 063 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-24.md)
