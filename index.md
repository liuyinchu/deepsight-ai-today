# AI 前沿札记

> 更新日期：2026-12-31（Asia/Shanghai） · 第 070 期
>
> 信息范围：12 月 30 日 09:00 至 12 月 31 日 09:00（北京时间）；明确标注 72 小时内回看的重要进展。来源于 31 日核对，GitHub 日榜于 09:02 采样。

## 本期速览

- **强形式 BSD 猜想的候选证明取得新的独立机器核验结果。** MIT 数学家公布 11 项命题的 88 次检查全部通过，但其中 9 项是在作者提供的两份补丁上完成的；形式化命题的对应关系和数学界审议仍然重要。
- **Kimi 科研插件已进入产品与托管代理 API。** 新增 20 项生命科学技能及十余个数据库连接，适合文献检索与专业工作流；它与研究机构自行后训练的专用模型不是一回事。
- **LLaDA3.0-Air-Preview 开放权重。** 蚂蚁 InclusionAI 用同一个视觉语言模型并行起草、逐块验证，尝试降低长输出的推理时间，公开了对照测试及部署入口。

## 01｜72 小时回看：强 BSD 候选证明，独立核验究竟检查了什么？

第 067 期介绍了 OpenAI 公布的强形式 Birch–Swinnerton-Dyer（BSD）猜想及相关数学结果的候选证明。新的实质进展是 MIT 数学家 Andrew V. Sutherland 的独立核验报告（12 月 27 日发布，29 日 14:46 北京时间更新）：11 项形式化命题各接受 8 次检查，报告最终记录为 88/88 通过。

BSD 猜想把椭圆曲线的有理点群与其 L 函数在特定点附近的行为联系起来。弱形式要求解析秩与代数秩一致；强形式还给出首项系数与算术不变量的精确关系。本次核验范围更广，包含数域上阿贝尔簇的 BSD 公式以及相关命题，不应与此前仅核验弱形式的结果混淆。

**核验版本尤其值得注意：**

| 检查对象 | 状态 |
| --- | --- |
| 原公开提交 `0364b3e06d1c` | 两项全部通过；其余九项有部分检查因内存问题未能完成 |
| 同一提交加作者两份补丁 | 其余九项全部通过；补丁修改六个文件，增加 31 行、删除 12 行 |
| 命题与公理 | 核验者独立构建挑战文件，补丁未改变挑战；核对依赖公理为 `propext`、`Classical.choice`、`Quot.sound` |

核验者记录了原版在高达 1,536 GB 内存的机器上仍不能完成部分 Lean 内核检查的情况。补丁将这一障碍显著降低，修补后的九项在新建的 384 GB 机器上完成全部核验。这里原版的超内存并不是证明被拒绝，后续的通过也并非自动把补丁并入公开主分支：截至本期核查，公开仓库最新提交仍为上述版本。

从科研方法上看，这比单纯展示模型写出的论文强得多：可分离原始命题、代码版本、依赖公理、独立检查器和可回查日志。不过，检查器确认的是明确形式化陈述在其逻辑系统中的证明；陈述是否完整对应传统数学猜想、定义是否符合原意，以及专业数学界的审议仍是另一层工作。本期不把这一核验报告写成千禧年大奖已认定或正式同行评审已完成。

来源：[Sutherland 核验报告、补丁和检查日志](https://math.mit.edu/~drew/full-bsd/) · [OpenAI 公开提交](https://github.com/openai/math/tree/0364b3e06d1c3b91010358658966a9ae79491f15) · [此前弱 BSD 核验记录](https://math.mit.edu/~drew/openai-bsd/)。

## 02｜Kimi：科研插件可以直接接入数据库，研究团队仍需要自己的证据链

月之暗面 30 日发布生命科学插件，并于同日更新公告，明确在 Kimi Work、Kimi.ai 之外，Kimi Hosted Agents（KHA）也可经 API 使用。插件包含 20 项专业技能、十余个生物医学数据库连接，如 PubMed、Open Targets，可用于文献查找、靶点评估、多组学分析及科研图表等。这是早期发布，不是一个独立的新基础模型；官方托管代理文档注明官方插件单独计费。

同一份公告还回顾了两类针对具体研究任务的定制模型案例：

| 用途 | 参与团队报告的变化 | 评测范围 |
| --- | --- | --- |
| 湿实验流程排查 | Kimi K3 后训练前 46.9%，后训练后 71.8% | BenchBench-Protocol，九个实验生物学领域；使用约 2,000 个真实任务进行后训练 |
| X 射线衍射分析 | 基于 Kimi K2.6 的 Neon：2.7% → 55.3% | FrontierXRD，134 个实验样品 |

这些是月之暗面汇总参与团队的结果，不是新插件的实测成绩，也不是对任意科研任务的提升幅度。公司自己也指出复杂科学推理仍存在能力差距。两种路径的区别在于：普通研究者可直接使用已有数据库和工具；有专有数据及算力的研究机构则可以在自有集群后训练开放权重。后一条路径并不意味着托管插件也在本地运行。

实际科研使用时，建议将插件返回的出处、原始谱图与分析代码分别保存。比如 XRD 的材料判定需要记录测量条件、拟合模型和实验数据，不能直接以模型给出的候选结果替代独立分析。本文未安装插件、调用计费 API 或检验生命科学任务。

来源：[Kimi 30 日科学研究公告](https://www.kimi.ai/news/open-model-for-science) · [托管代理插件文档](https://platform.kimi.ai/docs/hosted-agents/plugins)。

## 03｜LLaDA3.0-Air-Preview：同一模型并行起草，不必另备一个小草稿模型

InclusionAI 于 30 日 16:16（北京时间，Hugging Face 初始仓库时间）公开 LLaDA3.0-Air-Preview，模型卡与权重采用 MIT 许可。它以 124B-A5.5B 的 Ling-3.2-Air 混合专家模型为基础，通过同时训练下一个 token 预测和掩码块重建，让同一模型先并行提出一组 token，再以自回归方式验证。这种自投机解码与另行维护一个草稿模型的方案不同。

项目方在同一 BF16 模型上，以普通自回归解码为基线，选取 16 项基准的样本比较：

| 负载 | 解码速度比 | 端到端速度比 |
| --- | ---: | ---: |
| 通用任务（6 项） | 3.38× | 3.27× |
| 工具代理（6 项） | 3.35× | 2.44× |
| 视觉语言（4 项） | 2.65× | 2.58× |

其中代理任务的端到端口径是各模型步骤的平均，不包括任意外部工具等待时间；不能直接外推为完整工程任务快 2.44 倍。计时与质量测评中 AutomationBench 的版本也不同。模型卡另报告 OmniDocBench 1.5 得分 90.82，仍属项目方测试，不是独立复测。

目前部署指南采用 SGLang 专用分支，在 Linux 上使用四张支持 BF16 和 FlashAttention-3 的 GPU；完整快照约 233 GiB，参考配置为四路张量并行、同时一个请求。1,048,576 token 是输入与输出合计上限，近百万 token 的多模态准确性尚未验证。它对需要长报告、代码或图表理解的推理服务有研究价值，但真正的吞吐、单位成本和延迟取决于并发设置、模型权重、显存及输入长度。本期未下载或运行权重。

来源：[模型卡、评测、部署及许可](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview) · [模型仓库元数据](https://huggingface.co/api/models/inclusionAI/LLaDA3.0-Air-Preview)。

## 简讯

- **Qwen-Image-3.5 发布（30 日）。** 阿里云文档明确支持一次最多十张参考图、局部蒙版及直接输出带 alpha 通道的 RGBA 图像；团队展示百轮以上编辑的细节保持表现，不等于任意图片零漂移。国际部署（新加坡）1K 输出每张 0.012 美元、输入图每张另收 0.008 美元；一张输入加一张 1K 输出合计 0.020 美元（不计免费额度等）。已公开 API 规格，未核实开放权重。[团队公告](https://qwen.ai/blog?id=qwen-image-3.5) · [官方 API 规格及价格](https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5)。
- **MiniCPM-o 5.5（29 日权重及部署指南公开，72 小时回看）。** 350 亿总参数、约 30 亿激活，Apache-2.0 代码和权重，将实时视听、语音输出和工具调用接在同一工作流中。新增的是自部署资源，而非 23 日已经上线的 API。官方 BF16 模型仓库约 73.2 GB（含非权重文件，不是显存需求）；工具调用的全模态实时接口每个输入单元接收 1 秒 16 kHz 单声道音频及一帧图像。M4 iPad 特定优化配置的 P95 帧级决策延迟为 0.88 秒，不是全句语音端到端延迟，也不是普通 BF16 配置。[发布记录](https://github.com/OpenBMB/MiniCPM-o#news) · [模型卡和部署条件](https://huggingface.co/openbmb/MiniCPM-o-5_5)。
- **AWS 将推理配置自动评测扩展至 HyperPod EKS 集群（30 日）。** 此前由 SageMaker AI 创建独立评测实例，现在可在现有集群临时添加节点，按吞吐、首 token 延迟或成本之一实测候选容器与参数，并输出对应 Kubernetes 配置。官方案例中一项吞吐优化作业耗时 2 小时 32 分钟，且 16 次推荐作业有 9 次因所需实例容量不足失败。评测与草稿模型训练也有计算成本；不是免费、即时或保证找到全局最优配置。[AWS 官方技术说明](https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/)。

## 每日 GitHub AI 热点

12 月 31 日 09:02（北京时间）直接读取 [GitHub Trending 日榜](https://github.com/trending?since=daily)，页面共 16 个仓库。累计 star 与页面 today 增星分开列出，后者不是精确滚动 24 小时。对照第 063–069 期，优先选择有实质技术变化的三个项目，不重复没有新内容的高星项目。

| 仓库 | 累计 star | 日榜增星 | 用途、更新与限制 |
| --- | ---: | ---: | --- |
| [MinerU](https://github.com/opendatalab/MinerU) | 89,735 | +403 | 第 066 期记录 4.5.6，本次 [4.5.8](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.8-released) 于 30 日 20:35 发布：混合方向扫描件旋转表格后复查页码，避免将 089 误读为 680；改善表格漏检、末行脱离与段落重复。WebUI 与核心包需同时升级；[Apache-2.0 加附加条款](https://github.com/opendatalab/MinerU/blob/master/LICENSE.md) 需单独核对。 |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | 226,398 | +515 | [AGPL-3.0](https://github.com/firecrawl/firecrawl/blob/main/LICENSE)。网页转 Markdown、结构化抽取；31 日 02:02 合并 [#6827](https://github.com/firecrawl/firecrawl/pull/6827)，修正行内空白及上标小数价格（示例 319.34 美元不再误合并为 31934）；02:01 合并 [#6832](https://github.com/firecrawl/firecrawl/pull/6832)，增加可选正文剪裁，作者在 59 页语料上全转换中位时间 7.17 → 2.85 ms。两项均默认关闭，属主分支更新，不能当作已部署的默认能力。 |
| [Agent Sprite Forge](https://github.com/0x0funky/agent-sprite-forge) | 14,780 | +2,326 | 第 068 期 v1.1.3、日榜 +1,492；本次 [v1.2.1](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.2.1) 于 30 日 05:19 发布，继续修复帧序、往返动作循环结束标记与地图坐标，增加保留帧时长的 GIF 预览。项目方报告 3,015 张自身素材在新旧版本间逐像素相同（限定测试），门洞验证变严可能使旧素材不再通过。[MIT](https://github.com/0x0funky/agent-sprite-forge/blob/main/LICENSE) 不涵盖第三方生成服务或素材许可。 |

星数是关注度，不是软件质量、安全或实际采用证明。本期没有安装或执行上述项目。上一期见[第 069 期归档](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-30.md)。
