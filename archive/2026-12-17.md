# AI 前沿札记

> 更新日期：2026-12-17（Asia/Shanghai） · 第 056 期
>
> 信息范围：12 月 16 日 09:00 至 12 月 17 日 09:00（北京时间）；补看 12 月 15 日公开的同传权重、决策模型及 API 迁移。来源均于 12 月 17 日查阅。

## 本期速览

- **Gemini 可以在回答时继续看屏幕、听你讲话。** 全双工版已可在 AI Studio 和 API 试用，但主要针对英语，不是手机端推送的版本。
- **CASCADE 把一次科研任务的解法留给下一次。** 材料科学实验中，小模型借用大模型积累的技能后，成功率由 72.8% 升到 96.6%；这不是陌生研究任务的通过率。
- **腾讯公开四语同传权重和服务代码。** 打算自建会议或课堂同传的团队可以评估；首音延迟不是从说话到听完译文的全程耗时。

## 01｜Gemini Live 分成两款：现有语音应用不用为全双工重写

Google 12 月 16 日发布 Gemini Live 1 和 Live Duplex 1。后者在输出语音时仍能接收音频和相机或共享屏幕画面，可以在你演示时插话，也允许你打断它。API 文档给出的实时画面输入是 **每秒 1 帧**。用来讲解静态界面或讨论草图，有机会省掉一问一答的停顿；不要把它当成逐帧视频分析。

**选哪个：**新建需要双向随时打断的原型，可在 AI Studio 试 Live Duplex 1，或接入支持 WebRTC 与 WebSocket 的 **Live Interactions API（v1beta）**。它主要针对英语，会话并发有额度，不适合常开应用。做多语客服或已有 WebSocket 语音服务，则可以评估正式上线的 **Gemini Live 1**：官方列出 70 多种语言，继续支持原有的 `BidiGenerateContent` 接口；旧 `gemini-4-live` 未宣布停用日期。手机 Gemini App 正在推送的是 Live 1，不是 Duplex 1。

来源：[Google 发布公告](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) · [Gemini API 12 月 16 日更新](https://aistudio.google.com/docs/changelog#12-16-2026)。

## 02｜CASCADE：小模型借用大模型留下的科研技能，收益有边界

12 月 16 日，*Nature Machine Intelligence* 刊出 CASCADE 研究。它把已验证的操作步骤保存下来，下一次可以检索、改写并执行。比如给出晶体结构后，代理先用材料分析软件确定空间群和点群，再据对称性判断是否可能存在压电性，而不是只凭模型记忆回答。

论文的 **116 项材料科学与化学任务**中，关闭记忆并使用同一 GPT-5 底模，CASCADE 的成功率为 **94.5%**，对照 Codex 与 OpenClaw 分别为 **85.3% 和 82.8%**。另一个实验让 GPT-4.1-mini 只读访问 GPT-5 已积累的技能，成功率从 **72.8% 升到 96.6%**。这两组数字来自不同设置；第二组衡量的是已遇到或相关任务上的复用，不证明它能独立解决新课题。

**对实验室的意义：**比起保存一整段聊天，更值得保留的是可执行步骤、软件版本和独立验收条件。论文发布了逐任务结果及统计复算脚本，想移植到仿真或数据处理时，可以先用一批没有写进技能库的新样例检验迁移效果。

来源：[论文](https://www.nature.com/articles/s42256-026-01350-5)（12 月 16 日） · [SciSkillBench 数据及结果](https://doi.org/10.6084/m9.figshare.30924998) · [CASCADE 源码](https://github.com/CederGroupHub/CASCADE)。

## 03｜补记｜腾讯 LIVoice-Simul：自建四语同传有了可下载的权重

腾讯 12 月 15 日公开推理仓库。模型逐块听取语音，自己决定何时开始译出，同时生成译文和 **24 kHz** 语音，覆盖中、英、日、韩之间的 **五个语言对、十个方向**，不是四种语言两两全覆盖。官方给出单张支持 BF16 的 NVIDIA GPU 服务一路实时会话的示例，不是单卡并发承诺。模型卡标注 Apache-2.0，下载须登录接受条件，模型卡还列有欧盟使用限制。

做跨语种会议时，值得同时量三件事：多久开始译、关键术语是否正确、说话人仍在讲话时译文有没有漏掉后半句。官方 FLEURS 对照中，自家首音延迟是本地测量，对照服务包含网络与服务端时间；不能拿这两类延迟直接宣称自建一定更快。

来源：[腾讯推理仓库](https://github.com/Tencent/LIVoice-Simul) · [4B 权重、测评与许可](https://huggingface.co/tencent/LIVoice-Simul-4B)。

## 简讯

- **Google 开始迁移 Gemini 4 Argon。** 官方 12 月 15 日更新：旧项目对 `gemini-4-argon` 的请求自动路由到 `gemini-4-carbon`，按 Carbon 费率结算；新项目不能再调用 Argon。写死旧模型 ID 的应用即使还在返回结果，也要核对预算和行为回归。[官方 API 更新](https://aistudio.google.com/docs/changelog#12-15-2026)
- **NVIDIA 发布 Nemotron 3.5 Decision 8B 权重。** 适合工单分类、模型路由等已有候选项的任务，返回结构化选项或分数，不生成长回答。BF16 权重约需 17 GB 显存，另计推理开销；权重采用 OpenMDW 1.1，模型卡明确说输出置信度不是校准后的正确概率。[NVIDIA 公告](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents)（12 月 15 日） · [BF16 模型卡](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)。

## 每日 GitHub AI 热点

12 月 17 日 **09:00（北京时间）**采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 与日榜增星取自同一页；「stars today」不是精确滚动 24 小时，也不是质量或采用量。对照近七期后只保留一项；未实测部署。

| 仓库 | 累计 star | 日榜增星 | 用途与限制 |
| --- | ---: | ---: | --- |
| [vLLM Ascend](https://github.com/vllm-project/vllm-ascend) | 3,365 | +6 | [Apache-2.0](https://github.com/vllm-project/vllm-ascend/blob/main/LICENSE)。在昇腾上运行 vLLM 的硬件插件。日榜观察，不是今日发版：[12 月 8 日稳定版 v0.30.0.post2](https://github.com/vllm-project/vllm-ascend/releases/tag/v0.30.0.post2) 加入 A5 UBX 与 A5 PCIe 镜像构建目标；两者的 CANN 基础镜像版本不同。部署时应按硬件选镜像，不能把支持范围推到所有模型与设备组合。 |

[上一期：第 055 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-16.md)
