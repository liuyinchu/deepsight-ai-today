# AI 前沿札记

> 更新日期：2026-12-06（Asia/Shanghai） · 第 045 期
>
> 信息范围：12 月 4 日至 12 月 6 日早间。查阅日期：2026-12-06。

## 本期关注：机器检查通过之后，还要问它检查了什么

OpenAI 公开了光滑四维庞加莱猜想的反例论证，外部团队从源码构建通过了其中一项 Lean 定理。DeepMind 同期公布的论文形式化库提供了一个对照：同样是 Lean 检查通过，有的证明只依赖标准公理，有的还依赖库里明确列出的额外假设。两种结果都可检查，但结论的适用范围不同。

## 01｜怪异四维球面：第三方构建通过了存在性定理，不是六篇论文

OpenAI 于 **12 月 5 日 09:03（北京时间）**把六篇手稿及 Lean 形式化合入公开仓库，手稿版本标注为 12 月 4 日。核心主张是：存在一个与标准四维球面 **同胚但不微分同胚** 的光滑流形。也就是说，两者在连续意义下是同一种空间，却找不到一个双向都光滑的对应。如果成立，反驳的是**四维光滑版**猜想，不是拓扑版，也不是通常所说的三维庞加莱猜想。

OpenAI 的 PR 说明，准备此次 PR 时未运行 Lean 或 Comparator。之后，Is It Solved 在同一合并提交 `231fff3` 上报告从源码构建成功，耗时 **1 小时 43 分**；公开回执对应定理 `smooth_dimension_four_false`，未使用 `sorry`，只依赖 Lean 的标准公理。这条形式化路线用环面填充和非阿贝尔单极子计数，与主手稿的 Khovanov 同调路线不同。**精确 Yamabe 不变量、无穷多个怪异光滑结构等主张不在这次检查内。**

下一步值得看数学专家怎样核对形式化定义与经典表述，以及分别审阅未覆盖的手稿结论。外部构建为指定定理提供了实质证据，不等于整套手稿已经同行评议。本期没有自行重跑 Lean。

来源：[OpenAI 12 月 5 日合并记录](https://github.com/openai/math/pull/7) · [固定提交的形式化范围](https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/docs/381.md) · [Is It Solved 构建回执](https://isitsolved.com/lean/receipts/d02985e9d68f) · [12 月 5 日核验日志](https://isitsolved.com/changelog)。

## 02｜DeepMind Formal Papers：没有占位证明，也可能有额外公理

DeepMind 于 **12 月 4 日 UTC** 公开 Formal Papers 与共享库 PaperLib，把 AI 生成的数学和计算机科学论文形式化按年份整理。每篇作品作为独立 Lake 项目，固定 PaperLib 版本。当背景定理缺少足够的形式化基础时，库会把它标成 **megatheorem**，用明确可追踪的额外公理支撑；每篇作品的 `formalization.yaml` 记录依赖。

它可用来找可复用的定义和证明，也可以指出哪些背景仍需补齐。若准备引用某个定理，先对照原论文的命题和量词，再看它依赖的公理。**内核检查通过**不保证形式化陈述忠实于原文；项目也提醒，笔记中的差异可能来自隐含约定或 AI 转写错误，不能据此认定原论文出错。仓库标注 Apache-2.0。

来源：[DeepMind 项目说明与限制](https://github.com/google-deepmind/formal-papers/blob/main/README.md) · [2026 年分库与许可](https://github.com/google-deepmind/formal-papers-2026)。

## 03｜Chronos-3 可把活动通知用于预测，但要先把通知翻译成约束

Amazon Science 在 **12 月 4 日**介绍 Chronos-3。它先让语言模型把容量变化、节假日等事件转成受限的文本描述，再由时序模型结合数值历史给出预测，而不是让语言模型直接改预测值。Base 权重可下载，标注 **Apache-2.0**；纯数值预测可在本地运行，模型卡的文本输入示例则用 Bedrock 调用 Claude，需要 AWS 凭证，两者不要混为一谈。

在 Amazon 自建、混合真实与模拟场景的 fev-text 上，作者报告加文本让 Chronos-3 的平均预测误差减少约 **30%**。用 Opus 5.5 翻译文本后交给 Base 预测，分数 **59.1**，低于让同一语言模型修订预测的 **62.1**；作者按当时 Bedrock 价格估算，每千次约 **27 美元对 1,120 美元**。延迟比较覆盖 44 项任务抽取的 515 次预测，并计入模型调用和重试。它给出了准确度与成本的取舍，不是生产账单。试用时可先用已知假日或计划停机做回测，并加入不相关的通知，检查模型会不会被无关文本带偏。

来源：[Amazon Science 架构、评测与费用口径](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language) · [Chronos-3 Base 模型卡、权重与部署示例](https://huggingface.co/amazon/chronos-3-base)。

## 04｜MiniMax M4 接入：最低推理强度不等于关闭推理

Claude-Mem 的 **12 月 5 日 PR #6802** 提出修复：作者用中国大陆 MiniMax 的 Chat Completions 接口测试，显式选 `none` 返回 **HTTP 400**，映射到 `low` 后返回 **HTTP 200**。MiniMax 自己的 **Anthropic 兼容接口**文档也写明 M4 不允许关闭推理，支持 `low` 至 `max` 五档，省略强度时默认 `max`。两个接口请求字段不同，不能直接互抄配置，也不能据此判断 OpenRouter 的行为。

对维护多供应商接入的人，配置界面里的「关闭」不是通用请求值，还要针对供应商核对最低强度、输出预算和默认值。查阅时 **#6802 仍为开放提案**，官方自动更新清单仍指向 **17.2.4**。实测来自 PR 作者，本期未发起付费调用。

来源：[Claude-Mem #6802 与作者测试矩阵](https://github.com/thedotmack/claude-mem/pull/6802) · [MiniMax Anthropic 兼容 API 文档](https://platform.minimax.io/docs/api-reference/text-anthropic-api#thinking-control) · [默认自动更新清单](https://raw.githubusercontent.com/thedotmack/claude-mem/main/releases/promoted-release.json)。

## 每日 GitHub AI 热点

12 月 6 日 **08:59（北京时间）**读取 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 与「stars today」来自同一快照，日榜并非精确滚动 24 小时。仓库许可不自动覆盖模型权重或企业模块；本期未安装试跑。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [Infisical](https://github.com/Infisical/infisical) | 31,974 | +499 | 为工程团队和代理集中管理密钥、证书及访问。普通代码采用 MIT Expat，`ee/` 另有许可；试接时应核实目标功能所在模块以及代理能读取的凭证范围。 |
| [Unsloth](https://github.com/unslothai/unsloth) | 81,220 | +181 | Apache-2.0；提供模型本地运行、微调和桌面界面。代码许可不是数据或权重许可；升级前可用实际模型核对硬件、量化格式和训练支持。 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 137,640 | +173 | MIT；以 C/C++ 运行本地 GGUF 模型，可提供推理服务。适合验证低资源部署，不同后端与量化版本的速度、内存和输出需分别测。 |
| [oMLX](https://github.com/jundot/omlx) | 24,484 | +81 | Apache-2.0；面向 Apple Silicon 的本地推理服务，支持连续批处理和内存／SSD 两级 KV 缓存。共享机器上先核实缓存保留和访问范围，不把本地运行等同于不留盘。 |

## 还需要观察

形式化结果先核对命题和公理；预测结果用业务历史做回测，并记录文本输入是否真的增加信息。下一期若有新的复核，优先记录它改变了哪一个结论，而不是只补一条「已验证」。
