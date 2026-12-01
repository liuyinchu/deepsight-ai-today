# AI 前沿札记

> 更新日期：2026-12-01（Asia/Shanghai） · 第 040 期
>
> 信息范围：11 月 29 日至 12 月 1 日早间的模型、工具和开源更新。查阅日期：2026-12-01。

## 本期关注：模型怎么学会，助手怎么找回

Ai2 不只给出训练完成的小模型，还开放了训练路上的 1,707 个检查点。Claude-Mem 则让精确标识符和语义相似度一起参与记忆排序。两项变化都让原本难查的问题有了对照：能力是在训练的哪一段出现的？一条明明存过的记录，又是在搜索的哪一步掉出前十的？

## 01｜Ai2 Olmicro：从同一套训练流程里取出 1,707 个检查点

Ai2 11 月 30 日发布五个基础语言模型，规模从 **2.75 亿到 27 亿参数**。它们沿用同一套三阶段训练方案，各规模的训练总量不同，最终上下文均可到 64K。Ai2 同时开放训练数据、代码、评测与 1,707 个中间检查点，代码和模型采用 Apache-2.0；第三方组件另有声明。研究者不必从头跑一遍，可以从同一个检查点分出两条训练路线，观察某项能力何时出现，或比较哪种后训练更有效。

这批模型每五层只有一层全注意力，另四层用大小固定的循环状态。Ai2 估算在 65,536 token 时，27 亿参数版的**上下文状态**占 1.55 GiB，假设的同规模全注意力版需 7.50 GiB；不是整机显存，也不含模型权重。在项目自己的 OlmoBaseEval 上，Olmicro 27 亿版为 **56.5**、SmolLM3 30 亿版为 **56.7**，训练 token 分别为 5.27 万亿和 11.2 万亿。这个对照不能替代同训练预算的消融，也不说明 Olmicro 在所有长上下文任务都更强：Ai2 自己的 32K 对照就有其他混合模型拿到更高的综合成绩。本期未重跑。

来源：[Ai2 发布及对照结果](https://allenai.org/blog/olmicro) · [技术报告](https://allenai.org/papers/olmicro) · [训练代码与许可](https://github.com/allenai/olmicro) · [模型与检查点](https://huggingface.co/collections/allenai/olmicro)。

## 02｜Claude-Mem 17.1.2：用关键词把函数名找回来

Claude-Mem 于北京时间 12 月 1 日 06:41 发布 **17.1.2**。开启 Chroma 时，新版把向量结果和 SQLite 关键词结果按各自的排名融合。这样，包含准确函数名、错误码或配置键的笔记，不会只因向量排序靠后就被漏掉。手动键入的搜索也不再默认排除太旧的记录；自动注入保留时效规则，显式日期筛选依然有效。

贡献者用固定抽样的 **600 个代码标识符**做离线评测，前十名召回率从向量为主的旧方案 **31.0%** 升至融合后的 **98.5%**，纯关键词为 **98.7%**。题目按字面命中构造，天然有利于关键词；在更接近日常会话的 LOCOMO 问题上，旧方案、融合、纯关键词分别是 **45.1%、55.7%、56.9%**。这说明融合修复了精确检索退化，不说明它在该测试中赢过纯关键词，也不能外推到多语言检索或线上耗时。

同版加入 MiniMax Code 新会话的实时记录与 MCP 回查，并不是补录历史聊天。文档记录的测试环境是 Linux 上的 MiniMax Code 0.7.10；已有用户钩子的读者须注意，安装前若未配置总开关，安装器会启用同一个文件里的其他钩子，已有的显式关闭则保留。截稿时 npm 的 `latest` 已是 17.1.2，但内置升级清单仍是 17.1.1，两者不同步。

来源：[17.1.2 发行说明](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.2) · [检索合入记录](https://github.com/thedotmack/claude-mem/pull/6602) · [离线评测与限制](https://github.com/thedotmack/claude-mem/blob/v17.1.2/scripts/eval/README.md) · [MiniMax Code 接入说明](https://github.com/thedotmack/claude-mem/blob/v17.1.2/docs/public/mcode-integration.mdx) · [npm 标签](https://registry.npmjs.org/-/package/claude-mem/dist-tags) · [内置升级清单](https://raw.githubusercontent.com/thedotmack/claude-mem/main/releases/promoted-release.json)。

## 03｜AWS Quick：同一份文档里审改，再看谁有权发出去

AWS 11 月 29 日公布 Quick Docs 预览。按官方演示，成员可在同一份文档中协作，评论里可让代理提出或处理修改，变更能显示由谁做出以及所用信息的来源。预览限公告列出的五个区域，由管理员申请，获准后从 12 月起获得访问，不是所有账户当天即用。

11 月 30 日公布的主动跟进是另一项预览：Quick 可从已授权的邮件、会议、聊天与文档中找出变化，准备后续内容。AWS 称对外发送仍需批准；公告并未给出误报率，也不能据此推断所有内部修改都要逐项确认。评估这类工作流时，比起让它多发几条提醒，更值得先试两件事：被引用的原文是不是每个审阅者都有权限打开？文档改动能不能从日志里追到发起人、来源和最终批准人？

来源：[AWS Quick Docs 预览与区域](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-docs-preview/) · [AWS Quick 主动跟进预览](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-proactive-capabilities/)。

## 每日 GitHub AI 热点

12 月 1 日约 08:59（北京时间）读取 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 与页面的「stars today」来自同一快照，后者不等于精确滚动 24 小时。以下查阅了项目与许可，未安装试用。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [OpenVINO](https://github.com/openvinotoolkit/openvino) | 13,310 | +143 | Apache-2.0 的推理工具包。[2026.5.0](https://github.com/openvinotoolkit/openvino/releases/tag/2026.5.0) 于 11 月 30 日发布，加入 GGUF 前端预览，覆盖部分 Qwen3/3.5、LFM2/3 架构。先按设备和模型核对支持矩阵；工具包许可不涵盖模型权重。 |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | 213,771 | +794 | 网页提取和检索服务，主仓库主要采用 AGPL-3.0，适合把网页整理成下游可用的文本。官方自托管说明与云端能力并不相同；不要假设云端专属的 Alexandria 可随镜像部署。 |
| [Cursor Plugins](https://github.com/cursor/plugins) | 20,629 | +247 | Cursor 的插件规范及官方示例仓库，适合核对包结构。各插件目录可能不同授权，不能把整库当成一个许可；接入前逐项确认技能、外部服务和文件权限。 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | 76,226 | +683 | MIT 的图示技能，生成可编辑的 HTML/SVG，适合把架构和流程画成可审稿的图。仓库示例不代表图里的因果与数据已校验；发布前仍应核对标签、单位和可访问性。 |

## 还需要观察

Olmicro 值得用相邻检查点复现一次同任务对照，看看提升发生在数据切换还是长上下文阶段。Claude-Mem 可用同一批真实但不敏感的查询分别测精确标识符、改述及中日韩查询，再决定是否调整默认排序。AWS Quick 则等预览实际开放后，再核实来源追踪和审批是否能覆盖同一个跨部门文档。
