# AI 前沿札记

> 更新日期：2026-11-30（Asia/Shanghai） · 第 039 期
>
> 信息范围：11 月 26 日至 30 日早间的发布、基准记录与开源动态。查阅日期：2026-11-30。

## 本期关注：先看状态，再读数字

空上下文跑出来的速度，不一定能代表长对话。工作台里的「等你处理」，也可能取决于那条任务有没有做过新版评审。本期从这两类实际问题出发，再看一个能在 Lean 中核对、但不等于解开 Rule 30 悬赏题的新结论。

## 01｜llama.cpp 在 AMD 上的实测：上下文填到 32K，生成速度还剩多少？

ggml-org 11 月 26 日公开 AMD 基准面板。11 月 29 日凌晨（北京时间）记录的同组数据里，Radeon 8060S 使用 llama.cpp **b12826**、ROCm、gpt-oss-20b 的 **Q4_K_M** 权重和 **f16** 键值缓存。每种配置重复 10 次，每次生成 128 个 token。空上下文时，关闭和开启 Flash Attention 分别得到 **76.57 / 79.58 token/s**；在已有 **32,768 个 token** 的上下文上继续生成，则分别只有 **22.24 / 61.28 token/s**。与各自的空上下文基线相比，吞吐下降约 **71% / 23%**。

在另一台 Radeon AI Pro R9700S 上，同样在 32K 深度，结果是 **57.69 / 132.40 token/s**。方向相同，幅度不同；这些是项目方两台测试主机的数据，本期查阅了原始记录，没有独立重跑。对本地编码代理或长文档问答，测吞吐时值得用已经装满上下文的会话再跑一遍，而不是只看一个空白对话。这组数也不衡量提示词预填充耗时、首 token 等待或回答质量。

来源：[ggml-org 方法与测试环境](https://huggingface.co/blog/ggml-org/llamacpp-amd-bench) · [8060S 空上下文记录](https://huggingface.co/buckets/ggml-org/install.sh-benches-data/tree/b12826/gfx1151/gpt-oss-20b/Q4_K_M.jsonl) · [8060S 深度扫描](https://huggingface.co/buckets/ggml-org/install.sh-benches-data/tree/b12826/gfx1151/gpt-oss-20b/Q4_K_M-tg.jsonl) · [R9700S 深度扫描](https://huggingface.co/buckets/ggml-org/install.sh-benches-data/tree/b12826/gfx1201/gpt-oss-20b/Q4_K_M-tg.jsonl)。

## 02｜Claude-Mem 17.1.0：旧任务要等下一次评审，才会显示「等你处理」

北京时间 11 月 30 日 05:05，Claude-Mem 发布 **17.1.0**。My Work 首页把评审记录中需要用户行动的请求计入待处理数，并优先展示要做什么。旧请求只有在下一次评审后才会获得这一新状态，升级不会自动重评历史请求。因此，升级后若找不到一条已知在等人决策的任务，先核对它是否已经过新评审，不能只凭首页数字判断。

这版还给 Chroma 的 `uvx` 依赖解析设定默认时间截止点，以便重用环境；如果包镜像不提供上传时间，可以按发行说明关闭这个默认截止点。另可设 `CLAUDE_MEM_SKIP_SHELL_RC=1` 避免安装器和会话启动检查改写 shell 启动文件，此时需自行维护 `~/.local/bin` 的 PATH。已核对发行记录、npm 发布作业和升级清单，未验证托管界面的上线状态。

来源：[17.1.0 发行说明](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.0) · [My Work 设计与发布范围](https://github.com/thedotmack/claude-mem/pull/6587) · [npm 发布作业](https://github.com/thedotmack/claude-mem/actions/runs/46310193150/job/141495355756) · [升级清单](https://raw.githubusercontent.com/thedotmack/claude-mem/main/releases/promoted-release.json)。

## 03｜Rule 30：把相隔若干步的两行做异或，能得到另一条固定规则吗？

11 月 27 日，Wolfram Institute 的 Rule30PrizeKit 纳入一个由 Slash Digital Lab 提交、注明有 Codex 协助的 Lean 模块。结论从一个黑格作为初始状态出发：任选正整数时间间隔，把演化图中相隔这么多步的两行逐格异或。得到的新图案，即使略去开头任意有限步，也不能由某个固定的初等元胞自动机规则继续生成。这里的「初等」指每个新格只读取上一行同位置及左右各一个格，共三个格，并对所有位置使用同一规则。

这给一种简化法划出了边界：对比两个时刻得到的差分，不能直接当作另一套三格邻域规则来演化。它没有排除更宽的邻域，也没有证明 Rule 30 中心列不周期，更不等于拿下悬赏题。本期查阅了合入记录和结论，没有重跑 Lean。

来源：[合入提交与结论](https://github.com/WolframInstitute/Rule30PrizeKit/commit/06279315236b328ae7146ae3609b43487660da7a) · [作者说明与证明范围](https://github.com/WolframInstitute/Rule30PrizeKit/pull/451)。

## 每日 GitHub AI 热点

2026-11-30 约 09:00（北京时间）读取 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 与页面的「stars today」取自同一快照；日榜不等于精确滚动 24 小时。以下核对了仓库说明、许可证和状态，未安装试用。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [AutoClip](https://github.com/zhouxiaoka/autoclip) | 18,650 | +557 | MIT，桌面工具，可把播客、访谈等长视频切成短片并加字幕。[v1.6.3](https://github.com/zhouxiaoka/autoclip/releases/tag/v1.6.3) 有独立发行包。剪辑和渲染可在本机完成；若选用云模型或发布服务，仍需核对传输的内容。 |
| [MiniMind](https://github.com/jingyaogong/minimind) | 72,983 | +353 | Apache-2.0 的小模型训练教学代码，含数据处理、预训练和微调。适合跟一遍训练链路。README 里的「两小时」是单张 RTX 3090 跑一轮监督微调的实测，不是从预训练到部署的总耗时；数据与权重应另核各自许可。 |
| [Stitch Design Skills](https://github.com/google-labs-code/stitch-skills) | 14,306 | +332 | Apache-2.0，给编码助手接入 Google Stitch 的设计与构建技能。[11 月 28 日合入的修复](https://github.com/google-labs-code/stitch-skills/pull/118) 改善上传时项目 ID 与错误响应处理。代码许可不等于 Stitch 服务条款；上传内部界面或素材前要核对权限。 |
| [OpenSRE](https://github.com/Tracer-Cloud/opensre) | 16,713 | +309 | Apache-2.0，公开 Alpha，[0.1.2026.11.26](https://github.com/Tracer-Cloud/opensre/releases/tag/v0.1.2026.11.26) 可查看变更。适合在自有仓库试用 CI 故障归因；若接入模型或允许提交补丁，先核对日志中的敏感信息、模型端点和写权限。 |

## 还需要观察

AMD 的结果值得用同一模型和硬件补测首 token 延迟；Claude-Mem 可观察新评审后首页的计数是否符合实际。另一个有明确日期的迁移点：Anthropic 把直连 Claude API 的 `claude-sonnet-4-5-20250929` 和 `claude-sonnet-4-5` 列为 **11 月 30 日**退役，建议迁往 `claude-sonnet-5-5`。[官方退役表](https://platform.claude.com/docs/en/about-claude/model-deprecations#2026-09-30-claude-sonnet-45-model) 未公布具体时刻；经第三方平台接入的应用应查对应平台的安排。
