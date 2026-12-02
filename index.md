# AI 前沿札记

> 更新日期：2026-12-02（Asia/Shanghai） · 第 041 期
>
> 信息范围：11 月 30 日至 12 月 2 日早间的发布与研究更新。查阅日期：2026-12-02。

## 本期关注：先看数字回答的是什么问题

亚马逊和 SGLang 给同一个模型报出了几种不同的“速度”：有的是单路生成体验，有的是多请求的总吞吐量。混合整数优化也有类似的口径差异：找到更好的可行解，不等于证明再也没有更好的解。把指标和测试条件一起读，才知道结果能用于什么决策。

## 01｜Amazon Ergo：2,200 个输出 token，并不是 76,115 个 token 的另一种写法

亚马逊 12 月 1 日发布 **Ergo-1.0**。模型有 1.1 万亿总参数，每个 token 激活约 550 亿。亚马逊称，Bedrock 标准档在 Trainium3 上每秒生成逾 **400 个输出 token**；配合 SRAM 芯片 Trainium3SR 分担生成阶段的工作，Turbo 档最高达到 **2,200 个输出 token/s**。Turbo 仍是有限预览，尚未公布价格。标准档每百万输入／输出 token 的价格为全球跨区 **1／3 美元**、美国跨区 **1.10／3.30 美元**，不能拿标准档价格估算 Turbo。

SGLang、Amazon FMR 和 NVIDIA 的发布测试用 MXFP4 权重、FP8 KV 缓存和 DSpark，在 Vera Rubin NVL72 上重放 AgentX 的编程代理请求。**76,115 token/s/GPU** 是 112 个并发请求下的吞吐，计入命中缓存的输入 token；同一点的单路交互速率是 **73.9 token/s**。报告里单请求达到的 **655.3 token/s** 则取第 90 百分位输出 token 间隔的倒数，并非该并发点的单路速度。这些数字不能相除得出端到端提速；上线还要按自己的上下文长度与并发分别测首 token 等待、输出间隔及完成一次任务的时间。

权重可下载，最小的 MXFP4 检查点 **626 GB** 是文件体量，不是部署显存。权重采用亚马逊自定义许可，不等同于开源软件许可。本期未重跑模型或测速。

来源：[亚马逊发布与预览](https://www.aboutamazon.com/amazon-ergo) · [Bedrock 定价](https://aws.amazon.com/products/ergo/pricing/) · [SGLang 测试配置与曲线](https://www.lmsys.org/blog/2026-12-01-amazon-ergo) · [权重文件](https://huggingface.co/Amazon-FMR/Ergo) · [权重许可](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)。

## 02｜Kiro 同步的是记忆条目，不是正在进行的会话

Kiro 11 月 30 日宣布，IDE **1.6.2** 和 CLI **3.8.0**（本地 V3 会话）可导入、导出和同步记忆。12 月 1 日的说明补充，开启账户同步后，已保存的项目约定等记录可在其他设备的后续会话里使用，不会把当前对话状态接过去。同步默认关闭；关掉它不会清除已有云端副本，关闭期间在本地进行的删除也不会在下次开启时补传。若需要删云端副本，可在 Kiro Web 查看并单独删除。

迁移时，Kiro 给出提示词，请原助手先把学到的记忆写成 JSONL。导入检查格式、作用域、秘密信息与重复项，但不核验条目说的是否正确，总容量为 **1,000 条**。对照 Claude-Mem 的导入，从原始会话预览带日期的轮次，再由用户显式执行、本地模型挑选原话，保存来源和时间。两者分别迁移的是「已经整理过的规则」和「从原对话重建的观察记录」；使用同样的文件扩展名，不代表格式互通。

来源：[Kiro 发行说明](https://kiro.dev/changelog/general/memory-across-devices/) · [Kiro 产品说明](https://kiro.dev/blog/memory/) · [同步、删除与导入规则](https://kiro.dev/docs/memory/) · [Claude-Mem v17.1.2 导入验证指南](https://github.com/thedotmack/claude-mem/blob/v17.1.2/docs/development/chat-import-testing.md)。

## 03｜LLM4MIP：把可行目标值从 258 降到 42，仍未证明最优

Huang 等人的混合整数优化技术报告于 11 月 27 日提交 arXiv，12 月 1 日列入 math.OC。基准库 MIPLIB 独立记录，团队此前把 `allcolor58` 的最佳已知可行目标从 **258 降到 42**，该实例仍标为 **open**。对最小化问题，42 说明至少存在这么好的方案，是一个上界；还需要能排除更低目标值的下界，才能确定最优。

作者报告在当时的 **217 道**开放实例中解决 **52 道**：49 道证明最优、2 道判定不可行、1 道判定无界。每次尝试限两小时，可调用 COPT 或 Gurobi，并非模型独立求解。另一组 20 道匿名化实例在同样时限下，不用 MIP 求解器的模型解出 **9 道**，COPT 解出 **20 道**。前者显示模型有时能利用结构，后者提醒我们仍应让求解器与可核验证书承担各自的工作。本期核对了报告与基准记录，没有复跑求解。

来源：[arXiv 技术报告与结果表](https://arxiv.org/html/2611.38194v1#S3) · [MIPLIB 实例与可行解历史](https://miplib.zib.de/instance_details_allcolor58.html)。

## 每日 GitHub AI 热点

12 月 2 日约 09:00（北京时间）读取 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 与「stars today」出自同个快照；后者不是精确滚动 24 小时。列出有实际用途且能确认许可的项目，未安装试用。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [AutoClip](https://github.com/zhouxiaoka/autoclip) | 20,205 | +799 | MIT 的桌面剪辑工具。[v1.6.6](https://github.com/zhouxiaoka/autoclip/releases/tag/v1.6.6) 新增剪辑工程导出，支持 Premiere／Resolve 的 XML、Final Cut Pro 的 FCPXML 等。交付前用目标编辑器核对时间轴、字幕和素材路径，不把导出工程等同于成片。 |
| [OpenSRE](https://github.com/Tracer-Cloud/opensre) | 17,331 | +314 | Apache-2.0，仍是 Alpha，已有 [12 月 1 日版本](https://github.com/Tracer-Cloud/opensre/releases/tag/v0.1.2026.12.1)。面向排查 CI 失败的团队；先用无敏感内容的失败日志试验，并确认它的判断能否回指真实日志，别直接授予修改权限。 |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 69,427 | +618 | Apache-2.0，为已有软件做可供代理调用的 CLI。发布版和清单里的不同适配器不一定支持同一组操作；若在脚本里依赖 JSON 输出，先测试目标适配器的成功、错误和空结果。 |
| [Stitch Design Skills](https://github.com/google-labs-code/stitch-skills) | 15,280 | +465 | Apache-2.0，让编码助手通过 Stitch 的 MCP 接口调用设计流程。技能是接入方式，不是独立的本地设计引擎；评审时可先用非敏感原型验证跨客户端的结果和权限边界。 |

## 还需要观察

Ergo 需要同任务、同上下文和同并发的首 token 延迟与总耗时，才能比较实际使用成本。Kiro 值得用一条无敏感内容的项目约定核对从导入到另一台设备的新会话，再分别验证本地与云端删除。LLM4MIP 后续更值得看哪些可行解补上了可复验的下界，而不是只看一次汇报里的解题总数。
