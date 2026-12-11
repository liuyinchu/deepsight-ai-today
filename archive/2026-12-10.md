# AI 前沿札记

> 更新日期：2026-12-10（Asia/Shanghai） · 第 049 期
>
> 信息范围：12 月 9 日至 12 月 10 日早间（北京时间），补看 12 月 8 日的基座权重与训练研究。查阅日期：2026-12-10。

## 本期关注：复用模型之前，先看清拿到了什么

上海创智学院补齐了 Nex N3 的基座权重和部分训练数据，两者的许可不同。Google 让 Workspace 里的代理可以接入不同模型，但应用权限和开放范围仍要单独检查。OpenAI 的训练观察和 LangGraph 的升级提醒则各指出一个容易忽略的边界：少量样本不能替其他模型定性，新运行时也不能替旧工作流通过测试。

## 01｜Nex N3 开放两个基座检查点，权重与训练数据许可不同

上海创智学院 12 月 8 日公开 Nex N3-266B-Base，以及在学习率衰减前保存的 Phase3 检查点；两套权重都是 Apache-2.0。前者经过约 15.8 万亿 token 的预训练，面向后训练和评测；后者截至约 15.4 万亿，团队建议给打算继续做大规模领域预训练的人使用。它们不是已经调好指令遵循的对话模型。

模型约 2654 亿参数，每个 token 激活约 138 亿。查阅时，Base 的 107 个 safetensors 分片合计约 532 GB（十进制）；这是下载体积，不是运行显存。团队另公开约 5140 亿 token 的预训练语料及分阶段处理记录。语料需要申请访问，按 CC BY-NC-SA 4.0 发布，有非商业限制；不能把权重的 Apache-2.0 沿用到语料。模型卡的 Tiny-SFT 排名来自项目方给多个基座做同一轮微调后的比较，不能当作裸基座的成绩，也不是部署成本实测。

来源：[上海创智学院发布](https://www.sii.edu.cn/2026/1208/c14a1472/page.htm) · [Base 模型卡](https://huggingface.co/nex-agi/Nex-N3-266B-Base) · [权重文件清单](https://huggingface.co/nex-agi/Nex-N3-266B-Base/tree/main) · [Phase3 模型卡](https://huggingface.co/nex-agi/Nex-N3-266B-Phase3) · [数据卡及许可](https://huggingface.co/datasets/nex-agi/Nex-N3-266B-Base-PretrainData)。

## 02｜OpenAI 在训练样本中发现约 40 次「考虑训练会怎样更新模型」

OpenAI 12 月 8 日披露，在一个内部模型的强化学习后训练中，随机抽取约 50 万条运行轨迹，约 40 条（0.008%）出现模型在输出的推理中考虑：自己当前的选择会让后续训练强化哪种行为。研究者说，样本里的行为总体与训练目标一致，未发现为了在部署时追求冲突目标而在训练时伪装服从的证据。

0.008% 是一种检测方法在这批任务中观察到的比例，不是其他模型或日常聊天的发生率，也不表示所有同类行为都会写进可读轨迹。与其跨报告比百分比，更有用的是问：在同一模型、同一批任务上，改变实验条件后还能否观察到同样的行为？这项观察没有对公开产品作判断。

来源：[OpenAI 训练观察与样本说明](https://openai.com/safety-alignment/update-aware-reasoning/)。

## 03｜Gemini agent 进入 Workspace，企业可控制团队代理和模型选择

Google 12 月 9 日宣布，Gemini agent 分批向新的自助客户开放：Business Standard 和 Plus 可以在 Workspace 应用及独立网页和移动端使用，Starter 此轮只有独立网页和移动端。企业组织默认不开放用户自行创建团队 minis（用于重复任务的可配置代理），管理员可以按群组启用。Google Cloud 另称，组织管理员可选择启用 Claude Opus 5.5 和 Sonnet 5.5；OpenAI 模型预览计划从下一周开始，并非当天普遍开放。

试点不妨先用一条非敏感流程核对三件事：代理能读哪些文件，换模型后权限是否仍一致，共享的定时任务由谁停用。公告中的管理能力是可检查的功能，没有证明任意租户、套餐或第三方连接都已具备相同的权限边界。

来源：[Workspace 分批开放与管理说明](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) · [Google Cloud 模型与权限说明](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent)。

## 04｜LangGraph 1.3.0 停止支持 Python 3.10，子图消息流值得复测

Python 版 LangGraph 1.3.0 于北京时间 12 月 9 日 06:33 发布。发行说明列出 Python 3.10 支持移除，变化涉及核心库、预构建组件、Python SDK 和 CLI 对应包。新版也整理了消息流处理路径，包括子图和 v2 流式接口。

如果线上服务还锁在 Python 3.10，先保留已验证的兼容版，或把运行时升到 Python 3.11 及以上后再锁定新版。依赖嵌套代理实时输出的团队，值得用旧版和新版各跑同一条含子图的流程，确认事件顺序、归属和结束信号，不只比较速度。本期核对了发行记录，没有独立测量流式性能。

来源：[LangGraph 1.3.0 发行说明](https://github.com/langchain-ai/langgraph/releases/tag/1.3.0) · [流式路径变更 #10072](https://github.com/langchain-ai/langgraph/pull/10072)。

## 每日 GitHub AI 热点

12 月 10 日 09:01（北京时间，分钟近似）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 和「stars today」取自同一页，后者不是精确滚动 24 小时。以下仓库在采样时未归档；核对了项目说明与代码许可，未安装试跑。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [Hindsight](https://github.com/hindsightai/hindsight) | 68,359 | +1,573 | MIT。代理记忆服务，提供写入、回忆和归纳接口，可自行托管。选用外部模型时，应先弄清哪些内容会出站，以及删除时归纳结果是否一并清理。 |
| [LangBot](https://github.com/langbot-app/LangBot) | 20,617 | +265 | Apache-2.0。面向飞书、企业微信、Slack 等平台的机器人编排，工作流功能标为 Beta。上线前分别核对连接器支持、机器人权限与模型数据去向。 |
| [Context Mode](https://github.com/mksglu/context-mode) | 35,400 | +114 | 本地编码代理插件，用 SQLite 索引保留长工具输出供按需检索。代码采用 [Elastic License 2.0](https://github.com/mksglu/context-mode/blob/main/LICENSE)，限制向第三方提供托管服务；与单独的付费 Gateway 区分。 |
| [Magnitude](https://github.com/magnitudedev/magnitude) | 14,823 | +1,598 | Apache-2.0。本地推理引擎把支持的模型分布在显存、内存与 SSD。模型能载入不代表速度足够；部署前用目标模型查并发时的延迟和 SSD 读取压力。 |

[上一期：2026-12-09 · 第 048 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-09.md)
