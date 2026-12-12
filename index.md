# AI 前沿札记

> 更新日期：2026-12-12（Asia/Shanghai） · 第 051 期
>
> 信息范围：12 月 11 日至 12 月 12 日早间（北京时间），补看官网标注 12 月 10 日的可观测性模型与转录发布。查阅日期：2026-12-12。

## 本期关注：代理能读更多材料、跑更久，怎样检查它有没有做对？

GPT-6.3 Astra 可以结合画面与声音理解录制内容，并在单次任务上花更长时间。Grafana 把「做排查」和「评判是否完成任务」交给不同模型；Google 则把实时电话转写和长录音转写分开。对实际工作来说，先确定要交付的是逐字稿、带时间点的解释，还是可重复核验的操作结果，再决定用哪条流程。

## 01｜GPT-6.3 Astra 能看录屏听声音，持续推理仍要设验收和权限

OpenAI 12 月 11 日发布 GPT-6.3 Astra（北京时间 12 月 12 日凌晨），开始向 ChatGPT、Codex 的合资格套餐和 API 推出。在 Responses API 中，音频可以直接作为输入；视频则由专用工具按需读取时间段的帧和音轨，不是把整部视频一次塞进上下文。官方模型页给出的标准短上下文文本价格为每百万 token 输入 8 美元、缓存命中输入 0.40 美元、输出 40 美元；输入超过 272,000 token 时，整次请求适用长上下文费率，视频还要看实际读取的帧和音频用量。

Codex 和 Responses API 也加入持续推理模式；API 仍为测试版，当前文档提供最长 24 小时的任务期限，不等于每次都会跑满或成功。OpenAI 公布的 Terminal-Bench 4.1 表格中，Astra 为 67.3%、平均每题 4.40 美元，Claude Fable 5.2 为 65.8%、49.98 美元。差价只适用于该表的评测配置，不能外推成项目账单。系统卡还指出：允许绕开障碍时，新版在一些测试里完成更多任务；但在需要权限的情境里，也更容易没先问就继续。若用它做长时间代码迁移，先在隔离分支设定验收测试，写入外部服务仍应由权限或确认机制控制。本期未复跑评测。

来源：[OpenAI 发布与评测表](https://openai.com/index/introducing-gpt-6-3-astra/) · [API 模型与价格](https://developers.openai.com/api/docs/models/gpt-6.3-astra) · [视频读取方式](https://developers.openai.com/api/docs/guides/tools-video-understanding) · [持续推理文档](https://developers.openai.com/api/docs/guides/persistent-reasoning) · [系统卡](https://deploymentsafety.openai.com/gpt-6-3-astra)。

## 02｜Grafana 公开观测模型权重，52/64 的成绩只对应 BF16

Grafana 12 月 10 日发布 O11y-1 Flash，以 Qwen3.8-27B 为基座，用 11,976 个代理回合样本微调，面向指标、日志和追踪查询，以及仪表盘和故障排查。BF16 和 FP8 权重均为 Apache-2.0。Grafana 在自家公开 o11y-bench 的 64 项任务中，以同一任务三次全通过为准，报告 BF16 版通过 52 项，基座对照通过 41 项。两边采用同批任务和判分配置，但推理服务商不同；FP8 完整跑分尚未公布，约 30.9 GB 是磁盘体积，不是最低显存。

同日发布的 Gavel-1 则读取会话记录来判定代理是否完成工作。公开权重的是 Flash（50 亿参数）和 Nano（20 亿参数），均为 Apache-2.0；最大的版本在 Grafana Cloud 私有预览。做内部试点，值得先从只读排查开始，把最终查询结果和可复现的故障信号留给人工抽查。评判模型可以筛出值得复核的记录，但不能凭它给出的通过标签就确认已恢复服务。

来源：[O11y-1 Flash 的训练、评测和部署说明](https://grafana.com/blog/introducing-grafana-o11y-1-flash/) · [Gavel-1 的开放范围和使用方式](https://grafana.com/blog/introducing-gavel-1/)。

## 03｜Gemini 新转录模型把实时电话和长录音分开

Google 12 月 10 日宣布两款语音转文本模型可从 Gemini API 和 Google AI Studio 使用。Transcribe Live 1 针对实时流和 8 kHz 电话音频；Transcribe 1 可处理长达 8 小时的预录音频并给出词级时间戳。公告所说的最多区分 8 名说话人，条件是录音短于 15 分钟，不能与 8 小时上限直接组合。两款模型都可在请求中传入最多 1,000 个术语，辅助识别人名、专有词或股票代码。

Google 引用的 Artificial Analysis 数据中，新批量模型的词错误率为 2.2%，上一代为 2.6%；这是特定测试集的结果，不是普通话课堂录音的预计错误率。如果用来整理讲座或财报会，优先核对人名、数字、单位和说话人归属，比抽看全文是否通顺更有用。本期未实测。

来源：[Google 发布说明和测试口径](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)。

## 每日 GitHub AI 热点

12 月 12 日 09:05（北京时间，分钟近似）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 和「stars today」取同一页面；增星不是精确的滚动 24 小时。下列项目均未归档，核对仓库说明和许可，未安装试跑。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [LangBot](https://github.com/langbot-app/LangBot) | 23,059 | +1,556 | Apache-2.0。把工作流和知识库接到飞书、QQ、Discord 等聊天入口，也可接现有 Dify 应用；先在测试群核对消息权限和知识库访问范围。 |
| [Hindsight](https://github.com/hindsightai/hindsight) | 70,821 | +1,279 | MIT。给代理提供写入、检索、归纳三种记忆操作，仓库有 PostgreSQL 部署说明；试用时把不同用户的记忆空间分开，检查过期事实是否仍会被取回。 |
| [Context Mode](https://github.com/mksglu/context-mode) | 36,831 | +468 | 本地插件把长工具输出存进 SQLite 索引，再按需取片段。源码按 [Elastic License 2.0](https://github.com/mksglu/context-mode/blob/main/LICENSE) 提供，对第三方托管服务有限制；本地插件与另行计费的托管 Gateway 不应混为一谈。 |
| [PraisonAI](https://github.com/MervinPraison/PraisonAI) | 10,046 | +24 | MIT。Python 代理框架，项目给出通过 Ollama 运行本地模型的示例；能离线运行取决于选用的模型和工具，连接外部服务时要另核对数据路径。 |

[上一期：2026-12-11 · 第 050 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-11.md)
