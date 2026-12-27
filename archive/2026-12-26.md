# AI 前沿札记

> 更新日期：2026-12-26（Asia/Shanghai） · 第 065 期
>
> 信息范围：12 月 25 日 09:00 至 12 月 26 日 09:00（北京时间）；近期补充注明原始日期。来源于 12 月 26 日核对，GitHub 日榜于 09:01 采样。

## 本期速览

- **蚂蚁百灵 Ling-3.3-flash 公开模型并完善推理配置。** 参数规模与 3.2 相同，科学推理及文档任务有所提升；原始 FP8 权重约 567 GB，部署仍面向多卡服务器。
- **把已知算法写进 Transformer 权重，循环执行。** 一篇来自 MBZUAI 的预印本让不到 2 万个权重的模型求解迷宫，还扩展到一个 100 亿网格单元的迷宫；这项研究真正有价值的是用可验证的算法构造模型，而不是训练出通用超长推理模型。
- **日本 NII 公开 LLM-jp-4.2 8B 及部分后训练数据。** 同一预训练底座下，数学、代码与工具使用得到改善；新发布的 Q4 权重约 5.5 GB。研究机构可进一步核查训练方法及数据。

## 01｜Ling-3.3-flash：不扩大参数规模，改进科学推理与文件任务

12 月 25 日，蚂蚁 inclusionAI 的 Ling-3.3-flash 公布评测及更新后的 SGLang 接入配置。权重文件于 24 日上传，25 日模型卡多次修订，20:16（北京时间）更新首日 SGLang 推理说明。它延续 3.2 的原生多模态混合专家结构，官方标示约 5,600 亿总参数、每 token 激活 250 亿，支持文字、图片和视频输入以及约 100 万 token 上下文。

| 项目方公布的指标 | Ling-3.2 → 3.3 |
| --- | ---: |
| Artificial Analysis Intelligence Index v5.1.1 | 30 → 41 |
| Terminal-Bench-Science 0.1 | 19.1% → 39.0% |
| GDP.pdf 全部要求均满足的任务比例 | 24.8% → 38.0% |

这些是此次模型卡披露的对照，不是本刊独立实测。科学类终端任务的提高，不等于一般科学问题的正确率翻倍；专业文档任务的 38% 指同时达到全部要求，不是 PDF 字符识别正确率。此外，模型卡列明其 SkillsBench、Toolathlon 使用部分修订后的任务与评分规则，这些指标必须在相同版本和评测配置下比较。

**真实部署成本。** 本期通过 Hub 文件元数据核实，主模型 Safetensors 文件合计约 566.7 GB（FP8），可选 DSpark 草稿模型 BF16 文件另约 12.9 GB。SGLang 配方提供 8 卡 H200/B200 或 4 卡 GB300 的部署路径；100 万 token 是支持的上下文上限，不能直接推导任意并发量和显存占用。推测解码的效果还取决于输入与硬件。模型卡标注 MIT，仓库未另附 LICENSE 文件；使用或再分发前应核对具体条款。尚未独立核实 API 价格，也未下载权重或实际运行。

来源：[Ling-3.3 模型卡及评测](https://huggingface.co/inclusionAI/Ling-3.3-flash) · [权重元数据](https://huggingface.co/api/models/inclusionAI/Ling-3.3-flash?blobs=true) · [25 日配置更新](https://huggingface.co/inclusionAI/Ling-3.3-flash/commit/9511d331b622ba5d4bf9c36beb1655ec007496d5) · [SGLang 部署手册](https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash) · [DSpark 草稿模型](https://huggingface.co/inclusionAI/Ling-3.3-flash-dspark)。

## 02｜回看 12 月 25 日凌晨｜Looped Weight-Space Programming：把算法作为神经网络的程序

阿布扎比 MBZUAI 的研究者于北京时间 12 月 25 日 02:56 提交预印本《Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning》。文中不是要求语言模型用文字逐步走完迷宫，而是向构建模型的 LLM 提供任务和算法描述，让它写出一个小型 Transformer 的权重，使模型每次循环完成一个确定性的状态更新。重复执行同一组权重，就能把搜索一层层向前推进。

这类似于把一个已知的数值迭代规则编码成神经网络：计算深度随任务规模增加，但不用为每一步增添参数。作者在 Maze-Hard 的标准 30×30 测试集（1,000 个迷宫）上报告：

| 比较对象 | 迷宫求解率 |
| --- | ---: |
| 编写权重的循环 Transformer（19,936 个权重） | 100% |
| 同架构随机初始化、按论文的梯度下降方案训练 | 0% |
| 独立训练的 EBR / TRM / HRM | 93.5% / 91.6% / 81.7% |
| 论文另列的最强训练基线 LDT | 99.8% |

同架构实验还尝试了不同循环次数、宽度及课程学习，评估的 111 个检查点均未解出标准测试迷宫；但并不说明梯度下降无法学习搜索算法，其他专门训练的架构已经接近满分。

最受关注的结果来自附录 D 的表 6：同一组核心权重求解了一个 100,000×100,000 网格迷宫（100 亿网格单元），其最短路径长 119,395 步。这个规模只测试了 **1 个生成样本（1/1）**，耗时约 82 分钟、占用 23.5 GiB GPU 内存。实验延伸了按公式构造的位置编码，使用 FP64，并且从 10,000 边长开始只重新计算发生变化的局部单元。它不是把 100 亿 token 输入普通语言模型，也不能拿这个耗时与标准稠密注意力直接比较。

为什么值得关注：在研究网络优化和可解释性时，可以先构造一个已知正确的解，把其权重当作参照，再问训练方法能否发现同类算法。作者提供了权重、提示词及可用 NumPy 运行的演示，允许研究者自己检验具体算法，而不是只比黑箱成绩。本期核对了论文及公开文件说明，未运行原实验。论文仍是预印本。

来源：[arXiv v1 与提交时间](https://arxiv.org/abs/2612.41432v1) · [正文表 1、附录 D/E](https://arxiv.org/html/2612.41432v1) · [代码、权重及 MIT 许可](https://github.com/mbzuai-oryx/LoopedWSP)。

## 03｜日本 LLM-jp-4.2：用同一底座检验后训练，再开放更小的本地版本

日本国立信息学研究所（NII）12 月 25 日公开 llm-jp-4.2-8b-thinking（约 86 亿参数）。它采用 9 月发布的 LLM-jp-4.1 8B 相同的预训练底座，新增数学、竞赛编程及软件修复三类强化学习，再进行权重合并与多教师蒸馏。

官方技术文章列出 SFT 训练数据约 350 亿 token，为旧版的约三倍；同时在当前工具调用轮次中保留推理内容，完成该轮后移除，便于模型对照先前假设和工具结果。五个等权领域的平均分从 55.45 提至 67.14；同一评测汇总下 Qwen3.5-9B 为 67.02。各模型的推理参数、模板与运行方式按各自设置，不能视为等算力评测。文章也坦承，知识类改善较小，GPQA 和 AIME 等推理项目仍有差距。

| 已核实的下载文件 | 权重文件大小（十进制 GB） |
| --- | ---: |
| BF16 Safetensors | 17.18 |
| FP8 Safetensors | 10.20 |
| GGUF Q4_K_M（单个量化权重） | 5.50 |

文件大小不是实际运行内存，还需计入上下文缓存和运行时。模型卡标注 Apache-2.0；部分 SFT、DPO、RL 数据、FP8 与 GGUF 权重及 EAGLE3 草稿模型均在发布目录中列出，但不能据此宣称全部训练语料开放。32B-A3B 与 33B 仍计划后续发布。

同日另一个值得跟踪的进展：NII 与 Sakana AI 签署协定，拟把 LLM-jp 纳入多模型协作系统 Sakana Fugu，以处理科研及机密数据相关任务，预计 2027 年向大学和研究机构研究者试用。这是合作和试用计划，不是已上线服务，也没有已验证的保密等级承诺。

来源：[NII 完整技术说明及训练数据链接](https://llmc.nii.ac.jp/llm-jp/blog/llm-jp-4-2-8b/) · [原权重](https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking) · [FP8](https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking-FP8/tree/main) · [GGUF](https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking-GGUF/tree/main) · [NII 与 Sakana AI 合作公告](https://sakana.ai/nii-press-release/)。

## 简讯

- **72 小时回看｜Phai-E1 机器人规划模型开放权重。** 范式在 23 日发布说明，24 日上传模型文件。4B 规划模型以 Qwen3.5-4B Instruct 为底座，模型仓库文件约 9.08 GB。它把任务拆成工具调用并在失败后重新规划，而不是直接控制关节、电机。项目方报告 LIBERO-Pro 四组任务中，与未微调的 Pi0.5 动作模型组合的平均成功率由 0.53 提至 0.75；这是特定测试的结果，不是任意真机任务的成功率。模型卡标注 Apache-2.0，并要求遵守基座许可。[PhanthyMotus 公告](https://motus.phanthy.com/en) · [权重与限制](https://huggingface.co/PhaiModelLab/Phai-E1)。
- **回看 12 月 24 日｜荷兰法院暂停 Meta AI 眼镜销售。** 阿姆斯特丹地区法院当地 24 日发布临时裁决，禁止 Meta 在荷兰销售相关眼镜，并禁止 Meta 继续处理荷兰居民的相关录音影像、将其用于 AI 训练；若不遵守，2027 年 1 月 18 日起可处每日 10 万欧元、最高 1,000 万欧元强制罚款。并非欧盟统一禁售或针对个人持有的禁令。该案的现实意义是可穿戴 AI 的数据收集及非使用者的隐私保护也可能影响产品市场准入。[法院原文](https://www.rechtspraak.nl/organisatie-en-contact/organisatie/rechtbanken/rechtbank-amsterdam/nieuws/2026/12/verkoop-meta-bril-in-nederland-verboden)。

## 每日 GitHub AI 热点

12 月 26 日 09:01（北京时间）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)，比对第 058–064 期。增星为日榜自己的 today 统计，不是严格滚动 24 小时。近几期已收录的项目，只在有实质版本、兼容性变化或明显新增关注时复访；本期核对仓库、许可与发布说明，未安装项目。

| 仓库 | 累计 star | 日榜增星 | 用途、更新及限制 |
| --- | ---: | ---: | --- |
| [T3 Code](https://github.com/pingdotgg/t3code) | 112,269 | +1,281 | [MIT](https://github.com/pingdotgg/t3code/blob/main/LICENSE)。统一管理本机编程代理及手机端确认；[v0.1.18](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18)（北京时间 26 日 08:39）新增 GitHub Copilot 接入、Windows/Linux 托盘后台运行测试版，并按需启动部分 MCP 服务。仍需本机代理及其账号/权限，不代表远程设备已具备全部访问权。 |
| [Horizon](https://github.com/Thysrael/Horizon) | 18,072 | +950 | [MIT](https://github.com/Thysrael/Horizon/blob/main/LICENSE)。自动新闻简报；相较上期日榜 +361，本次显示 +950。北京时间 25 日 23:24 [主分支增加阿拉伯语从右到左的排版](https://github.com/Thysrael/Horizon/commit/317b1a1a886f644dcbadc42c4ea43561907e9246)，23:34 [加入流水线与发送结果摘要](https://github.com/Thysrael/Horizon/commit/64feb43502580ae64cbd7fafbe607a379a83350f)。尚未纳入新的正式版本，v2.0 的迁移要求仍适用。 |
| [Alibaba Open Code Review](https://github.com/alibaba/open-code-review) | 61,271 | +469 | [Apache-2.0](https://github.com/alibaba/open-code-review/blob/main/LICENSE)。第 062 期记录 v1.15.0，本次 [v1.15.2](https://github.com/alibaba/open-code-review/releases/tag/v1.15.2)（25 日 22:12）修复等待工作槽后未重新检查 token 预算的问题，PR 关闭或合并时取消待处理检查；可配置 SDK 重试限制。适合仓库 CI 维护者，并不自动证明代码正确或自动批准 PR。 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 66,051 | +271 | [主体 MIT、企业目录另有许可](https://github.com/BerriAI/litellm/blob/main/LICENSE)。继上期 1.115.0 后，[1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1)（25 日 10:10）提醒启用了支出日志收集器 sidecar 与内置 PgBouncer 的部署：新上游版本不接受空密码，需确保数据库及连接配置含密码；默认未启用该功能的部署不受影响。同时修复部分 Claude 多轮思考、工具调用报 400 的情况。 |

[上一期：第 064 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-25.md)
