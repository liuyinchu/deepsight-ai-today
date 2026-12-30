# AI 前沿札记

> 更新日期：2026-12-29（Asia/Shanghai） · 第 068 期
>
> 信息范围：12 月 28 日 09:00 至 12 月 29 日 09:00（北京时间）；补充回看此前 72 小时未收录的变化。来源于 29 日核对，GitHub 日榜于 09:05 采样。

## 本期速览

- **中国人工智能法草案进入初次审议。** 6 章 81 条的框架已公开，涉及分级分类治理、关键 AI 与全生命周期安全义务；目前仍是草案，不是已经生效的法律。
- **蚂蚁数科开放 DT-OCR-1.0。** 约 0.85B 的识别模型配合独立版面分析，可输出公式、表格、像素坐标及 Markdown；对科研文档数字化尤其有用，但还需核对公式与跨页结构。
- **Duo 1.2 补齐新的蒸馏、量化权重。** 实时音视频交互的实现材料更完整，四步蒸馏有望降低生成端负担；部署仍须下载基础包，且权重有地域和商用限制。

## 01｜人工智能法草案初审：从分散规则走向综合立法

12 月 28 日，《中华人民共和国人工智能法（草案）》正式提请十四届全国人大常委会第二十六次会议初次审议。第 061 期关注的是拟议审议安排，这次新增的是实际审议及公开的草案框架。新华社于当日 10:09 发布的报道显示：草案共 **6 章 81 条**，属于人工智能领域基础性、综合性立法。

| 公开说明中的方向 | 对研究和产品的一般意义 |
| --- | --- |
| 发展与安全协调 | 研发、应用推广与安全治理并行，并覆盖模型和系统的全生命周期 |
| 分类分级监管 | 不同应用的风险及治理要求可能有所区别，对关键人工智能另有安排 |
| 产业和国际合作 | 兼顾技术创新、生态建设、行业应用及国际交流 |
| 法律责任 | 安全义务未履行或造成严重后果等情形将有相应责任规则 |

**关键边界：** 以上是公开审议报道对框架的概括，而非逐条法条全文。此次并未核实“关键人工智能”的具体认定标准、模型规模阈值、科研豁免、罚则数额或生效日期；不能据此断言某种模型必须备案，或某款产品已经违规。对科研团队与模型开发者，本报判断最值得跟进的是后续完整草案如何界定提供方、部署方和应用方的义务，以及基础研究与高风险应用之间的边界。

来源：[新华社 12 月 28 日报道（审议及框架）](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html)。

## 02｜DT-OCR-1.0：公式、表格和坐标可以一起保留

北京时间 28 日 14:04，Hugging Face 出现蚂蚁数科 DT-OCR-1.0 模型仓库，当日 19:20 仍有更新；本期核实代码、模型文件及评测说明已可访问。与只把一页图像转换成纯文本的 OCR 不同，它先检测版面区域，再用视觉语言模型识别各区块，最后按阅读顺序拼装。也可以独立提交单个文本、表格或公式裁图。

| 组件或输出 | 本期核实的规格 |
| --- | --- |
| 区域识别器 | 852,985,920 个参数，BF16；权重文件约 1.706 GB |
| 版面 | 单独加载 PP-DocLayoutV4；识别器参数量不包括检测器 |
| 文档输入 | PDF、PNG、JPEG、WebP、BMP、TIFF |
| 结构输出 | Markdown、HTML 表格、LaTeX 公式、带页码和阅读顺序的 JSON |
| 公开评测 | OmniDocBench v1.6，1,651 页 |

项目方的 OmniDocBench v1.6 对比表给出综合分 **97.83**、公式 CDM 98.90、表格 TEDS 97.11。综合分等权平均文本相似度、公式相似度及包含内容的表格相似度，并非“97.83% 的整篇论文无错”。官方复现说明在一张 80 GB A800、默认并发 128 时同样报告综合分 97.83（公式 CDM 98.87）；它提供固定数据集修订号、评分镜像及配置，便于其他团队复测。本期未独立部署或复跑。

对于论文分析，带坐标的 JSON 比只保存 Markdown 更有价值：可定位公式、表格、图注在原件中的位置，方便回查。需注意页 ID 从 1 开始，坐标基于转正或渲染后的图像像素，左上为原点；表格识别的裁剪范围可能超过检测框。默认页面规则可修改最终 Markdown，但区块原始识别内容仍保留。布局置信度并非文字准确率。

识别器和项目采用 Apache-2.0，第三方模型及依赖另按各自授权。当前参考部署以 Linux、Python 及 NVIDIA CUDA/vLLM 为主，不能把约 1.7 GB 的识别权重文件直接当作整套系统所需显存。跨页表格拼接和图表语义理解不在本次评测之内。对于计算公式及实验结果，仍宜保留原 PDF、定位坐标和原始区块，并把 OCR 当作待核对的结构化初稿，而非替代原件。

来源：[中文项目首页](https://github.com/ant-research/DT-OCR/blob/main/README_zh-CN.md) · [模型卡](https://github.com/ant-research/DT-OCR/blob/main/MODEL_CARD.md) · [Hugging Face 模型及文件](https://huggingface.co/inclusionAI/DT-OCR-1.0/tree/main) · [模型 API](https://huggingface.co/api/models/inclusionAI/DT-OCR-1.0?blobs=true) · [评测规格和复现说明](https://github.com/ant-research/DT-OCR/blob/main/benchmarks/omnidocbench/README_zh-CN.md) · [CLI 与输出约定](https://github.com/ant-research/DT-OCR/blob/main/docs/usage.md) · [部署指南](https://github.com/ant-research/DT-OCR/blob/main/docs/deployment.md)。

## 03｜Duo 1.2：实时双向视频对话有了更完整的公开权重

inclusionAI 的 Duo 在 11 月已开放初代及 1.2 基础模型；12 月 28 日的新变化是更新基础包，并公开两种 1.2 蒸馏变体。Hugging Face API 显示基础包当日 21:41（北京时间）更新，蒸馏包 21:41 更新，量化包 15:42 更新，三者均为公开、非 gated 仓库。项目主页仍写着计划 28 日发布，但文件、模型卡和提交记录已能核实，不能只凭预告判断。

Duo 把交互意图（何时说、如何回应）和实际音视频生成分成 Intent 与 Realization 两部分：让模型边接收输入边产生输出，支持自然打断及轮流讲话。1.2 的新增权重主要针对 Realization，基础包也更新了 Intent v2.1.3 的适配器与运行协议。

| 模型包 | 已公开文件体量（十进制 GB） | 使用差异 |
| --- | ---: | --- |
| Duo-1.2-causal-base | 约 154.06 | 默认 50 步采样，包含共享 Intent、语音与编解码组件 |
| Duo-1.2-distill | 约 2.79 | 四步 BF16 蒸馏覆盖包，需配合上述基础包 |
| Duo-1.2-distill-quant | 约 47.03 | 四步 FP8 Realization 覆盖包，同样依赖基础包 |

文件体积按公开 API 中各文件大小相加，不是单独推理显存。参考离线流程默认双 CUDA GPU，蒸馏覆盖包不能脱离基础组件独立运行；FP8 优化执行需使用兼容运行时，普通离线流程会反量化。项目方展示单次三小时连续会话中的画面样本，但没有提供足够的独立对照数据来证明所有角色、光照与长时交互均无漂移。四步与五十步是采样配置差异，不是已经实测的 12.5 倍整体加速。

**授权比下载权限更值得留意。** 项目代码为 Apache-2.0；三个模型包所附 MiniMax H3 Community License 则明确排除欧盟、英国、韩国和美国等地区的默认授权，商业产品或服务年收入超过 2,000 万美元需要另获事前书面授权，并有商用标识、使用限制等要求。因此不是全球无限制的开放权重许可，部署前应核对具体地区与使用方式。本期只验证公开材料，没有运行模型或评估本地画质与延迟。

来源：[Duo 仓库与运行协议](https://github.com/inclusionAI/Duo) · [基础包](https://huggingface.co/inclusionAI/Duo-1.2-causal-base) · [BF16 蒸馏包](https://huggingface.co/inclusionAI/Duo-1.2-distill) · [FP8 蒸馏包](https://huggingface.co/inclusionAI/Duo-1.2-distill-quant) · [基础包 API](https://huggingface.co/api/models/inclusionAI/Duo-1.2-causal-base?blobs=true) · [蒸馏包 API](https://huggingface.co/api/models/inclusionAI/Duo-1.2-distill?blobs=true) · [量化包 API](https://huggingface.co/api/models/inclusionAI/Duo-1.2-distill-quant?blobs=true) · [权重许可原文](https://huggingface.co/inclusionAI/Duo-1.2-distill-quant/blob/main/LICENSE)。

## 简讯

- **韩国发布 Agentic AI 个人信息处理指南（12 月 28 日）。** 韩国个人信息保护委员会（PIPC）正式发布指南并修订 AI 隐私风险管理模型，基于对国内外 16 家企业和机构的访谈等材料。其原则包括：处理数据的经营者仍负责任；仅授予任务必要的权限与数据；在现行法律下说明合法处理依据；指南建议用户可查看、修改、删除代理记忆，并对较难逆转的高风险行动预先确认。它是现行个人信息保护法框架下的解释和实务指导，而不是当天新增一部法律。[PIPC 发布说明](https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&mCode=C020010000&nttId=12762) · [正式指南页面](https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS217&mCode=G010030000&nttId=12765)。
- **72 小时回看｜Neutrino-2 扩展本地硬件支持。** Fermion Research 的模型初版于 23 日发布；27 日模型卡新增 0.3.41 对 AMD/Intel Vulkan 及 CPU 后端的说明，此前还新增 6 GB NVIDIA（部分专家放在系统内存、16K 上下文）支持。它是 Inkling-2-Mini 的压缩衍生版，约 26.4B 参数。项目方在 16 GB M5 MacBook Air 上报告带 131 MB 草稿头的持续解码速度 102.1 token/s，不带该头为 44.4；9 项基准平均 86.97% 对官方版 88.01%，但 GPQA-Diamond 从 85.61% 降到 78.79%。不同任务与推理后端不能直接外推。权重为 Fermion Community License 1.1（个人非商用及科研教育免费，小型组织商业使用须营收和融资均低于 100 万美元并预先注册），Fermion-KV 目前为编译二进制，源码开放仍是计划。[模型卡](https://huggingface.co/FermionResearch/Neutrino-2) · [更新记录](https://huggingface.co/FermionResearch/Neutrino-2/commits/main) · [权重许可](https://huggingface.co/FermionResearch/Neutrino-2/blob/main/LICENSE.md)。

## 每日 GitHub AI 热点

12 月 29 日 09:05（北京时间）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)，同次页面共 11 个仓库，对照第 061–067 期。today 增星为榜单原始统计口径，不是精确滚动 24 小时增量。本次选出三个有明确用途或实质新版本的项目，其余重复项目不再罗列。

| 仓库 | 累计 star | 日榜增星 | 用途、更新与限制 |
| --- | ---: | ---: | --- |
| [NVIDIA Warp](https://github.com/NVIDIA/warp) | 8,698 | +680 | [Apache-2.0](https://github.com/NVIDIA/warp/blob/main/LICENSE.md)。新进入本期观察，Python CPU/CUDA 即时编译、可微物理仿真与几何计算，可接 PyTorch、JAX、Paddle。当前稳定版仍为 [v1.20.1](https://github.com/NVIDIA/warp/releases/tag/v1.20.1)（12 日发布），修复部分确定性 CUDA 内核读取结构体数组字段时的错误，含确定性原子更新的情况仍未解决。不是今天新发版；官方说明 Apple Silicon 支持 CPU 而非 Metal GPU 加速。 |
| [Horizon](https://github.com/Thysrael/Horizon) | 22,661 | +1,853 | [MIT](https://github.com/Thysrael/Horizon/blob/main/LICENSE)。第 065 期日榜 +950，本次 +1,853；[v2.1.0](https://github.com/Thysrael/Horizon/releases/tag/v2.1.0) 于 28 日 11:11 发布，新增 Bluesky 公共内容、GitHub Trending、OpenBB 财报来源及企业微信群机器人推送；支持多语言简报切换及发送结果汇总。适合自建信息收集，能否获取完整数据仍取决于来源及访问条件。 |
| [Agent Sprite Forge](https://github.com/0x0funky/agent-sprite-forge) | 10,779 | +1,492 | [MIT](https://github.com/0x0funky/agent-sprite-forge/blob/v1.1.3/LICENSE)。图像与游戏素材处理技能库，以确定性工具将生成结果转换为精灵表和动画；[v1.1.3](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.1.3) 于 28 日 21:38 发布，修复十六帧按字符串排序导致第 10 帧早于第 2 帧、WebP 修补改变其他像素等问题。依赖所选生成服务，MIT 不意味着第三方模型及生成素材授权相同。 |

星数反映关注度，不代表独立采用、功能验证或安全保证。本期未安装或运行上述项目。旧一期可在[第 067 期归档](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-28.md)查阅。
