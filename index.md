# AI 前沿札记

> 更新日期：2026-12-11（Asia/Shanghai） · 第 050 期
>
> 信息范围：12 月 10 日至 12 月 11 日早间（北京时间），补看 12 月 8–9 日发布的评测。查阅日期：2026-12-11。

## 本期关注：代理能跑起来之后，怎样确认结果经得起复核？

RSI-Exam 让代理在看不到最终测试输入的情况下改进研究代码；欧盟委托的另一项评估则把部分运行记录公开，方便外部读者核对分数。日常工具也有变化：Claude Code 加入工作流续跑，Google 把个人 Ultra 的部分推理额度开放给七个外部工具。能继续执行、能换工具和能证明结果可靠，是三件不同的事。

## 01｜RSI-Exam 1.0：最高 48.7 分，隐藏输入仍让所有系统掉分

12 月 8 日提交的预印本比较了 19 种模型与代理框架组合。80 项计算研究任务中，35 项公开、45 项不公开。代理最多有 12 小时，利用可见反馈改进已有程序或研究产物；最终产物交给独立评估器，在隐藏输入上运行一次。论文中，GPT-6.2 Astra 搭配 Codex 的平均隐藏分最高，为 48.7；起始产物锚定为 0 分，校准参考锚定为 60 分。**48.7 不是 48.7% 的题目做对，也不是模型独立拿到的分数。**

19 套组合在隐藏输入上的平均分，相比用同一最终产物在可见输入上评分，低 8.1% 至 20.4%（相对降幅）。作者另选 20 项任务，从更强的产物起步；Astra 在其中 11 项比起点高出超过 1 分，平均只提高 1.4 个归一化分。这个结果提示：做研究代理的回归测试时，除了藏住最终输入，也应保留一个强基线。论文固定模型和框架、优化任务产物，未证明模型会自行升级权重或把改进迁移到其他任务；本期未复跑。

来源：[RSI-Exam 1.0 预印本](https://arxiv.org/abs/2612.12838) · [评测口径与限制](https://rsiprogress.com/research/rsi-exam-1-0-v1/)。

## 02｜欧盟委托的有害操纵评估，先开放 16 项的运行记录

欧盟委员会在 12 月 9 日发布受欧洲 AI 办公室委托的研究，使用 19 项评测覆盖 10 类场景。12 月 10 日，参与整理的团队公布：首批 16 项结果的配置和运行细节已按 Every Eval Ever 统一格式发布，便于核对样本筛选、重复次数，以及模拟用户和自动评分器选用的模型。

价值在于遇到分数差异时可以先查是不是评估条件变了，而不是急着给模型排序。样本和判分条件仍会影响结论；这个报告也不能直接证明某个模型合规，或估计现实用户遇到伤害的概率。

来源：[欧盟委员会报告发布页](https://digital-strategy.ec.europa.eu/en/library/report-evaluates-manipulation-risks-ai-models) · [Hugging Face：首批开放范围](https://huggingface.co/blog/evaleval-eu-ai-office)。

## 03｜Claude Code 2.1.345 支持续跑，已完成的代理不重跑

GitHub 发布记录显示，2.1.345 于北京时间 12 月 11 日 06:04 发布。失败或主动停止的工作流可在 `/workflows` 里恢复；发行说明称已经完成的代理不会再次执行。同一版修复了部分长后台会话重启后卡在第一轮，以及后台钩子失败却看不到报错的问题。更早的 2.1.341（北京时间 12 月 10 日 04:25）已修复部分定时任务在多个会话重复运行、或在重启后漏跑的情况。

如果工作流会写仓库、发通知或调用收费接口，升级后值得先用一条无副作用的任务确认恢复时会重走哪些步骤。发行记录说的是已完成代理的处理，不保证一个中途失败的步骤已经产生的外部操作不会重复。本期核对发行说明，没有实测。

来源：[2.1.345 发行说明](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) · [2.1.341 发行说明](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)。

## 04｜Google AI Ultra 把独立额度开放给七款第三方工具

Google 12 月 9 日（官网标注日期）宣布试点，初步持续至 2027 年 1 月 9 日。Amp、fx、Hermes Agent、omp、OpenClaw、OpenCode 和 Pi 支持通过内置入口连接个人 Ultra；独立月额度可用 Gemini 4 Neon、Carbon、Hydrogen 与 Gemini 3.5 Flash-Lite，不影响 Google 公告所列 Antigravity、Gemini 应用或 AI Studio 的现有使用限额。试点限符合条件的个人账户或家庭方案管理员；家庭共享成员、Pro、Plus、Workspace 及教育等账户不在本轮开放范围内。

Google 说明，连接只授予推理请求权限，不给第三方应用访问 Gmail、Drive 或 API 密钥的权限。这个权限边界与第三方工具如何处理自己读到的代码、提示和日志是两回事。用本地项目试之前，先核对各工具的数据政策和额度提示；没有看到统一的具体额度数字，不预估可跑多少任务。

来源：[Google：试点工具、资格与权限](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)。

**API 迁移提醒。** OpenAI 弃用表列明 12 月 11 日是初代 GPT-5、GPT-5 mini/nano/pro 和 o3/o3-pro（含表列快照）的计划停用日期。未确认具体生效时刻；这不是 ChatGPT 界面的产品下线通知。仍锁定这些型号的定时任务，可按替代型号先复测工具调用和结构化输出。[OpenAI API 弃用与替代表](https://developers.openai.com/api/docs/deprecations)。

## 每日 GitHub AI 热点

12 月 11 日 08:59（北京时间，分钟近似）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 和「stars today」来自同页；增星不是精确滚动 24 小时。以下项目在采样时未归档，核对了仓库说明与代码许可，未安装试跑。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | 270,229 | +384 | 主仓代码为 MIT，可运行带持久记忆和技能的代理，也在本期 Ultra 试点名单。仓库支持从其他代理迁移配置；默认先核对迁移范围，不把 API 密钥打包当作必要步骤。推理服务另有条款。 |
| [MiniMax Code](https://github.com/MiniMax-AI/minimax-code) | 2,992 | +201 | 终端编码代理和可嵌入的运行时，支持自带密钥接入多种 API 协议。第一方代码默认 MIT，个别文件、包及依赖许可另计。项目方的省 token 比较不等于任意模型或项目的成本实测。 |
| [World Monitor](https://github.com/koala73/worldmonitor) | 92,280 | +239 | AGPL-3.0，聚合新闻和市场等公开来源，可接本地模型辅助整理。适合做线索面板；时间戳、上游数据许可和原始报道仍要逐项核对。 |
| [Magnitude](https://github.com/magnitudedev/magnitude) | 16,479 | +1,741 | Apache-2.0。让支持的模型跨显存、内存和 SSD 分层运行。可先为目标模型测并发时的首词等待和长输出速度，避免把「装得下」当「用得快」。模型权重按各自许可。 |

[上一期：2026-12-10 · 第 049 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-10.md)
