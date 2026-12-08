# AI 前沿札记

> 更新日期：2026-12-08（Asia/Shanghai） · 第 047 期
>
> 信息范围：12 月 7 日至 12 月 8 日早间（北京时间）。查阅日期：2026-12-08。

## 本期关注：能下载、能迁移、能在生产上用，是三回事

Ling-3.2-flash 开放了多模态模型权重，但每个 token 激活 250 亿参数，不等于只需装下 250 亿参数。与此同时，四家公司承诺推动代理上下文互通，公开信却没有承诺迁移私人聊天记录。对已经在用 Claude-Mem 的团队，则有一项可以直接核对的变化：两个不同搜索后端的中日韩文字问题已进入正式版。

## 01｜Ling-3.2-flash 开放权重：25B 是每次激活量，文件约 575 GB

inclusionAI 于 **12 月 7 日**公开 Ling-3.2-flash 权重，仓库标注 **MIT**。模型接受文本、图片和视频输入；混合专家架构总计 **560B** 参数，每个 token 激活 **25B**。按 Hugging Face 文件清单加总，54 个 safetensors 文件约 **574.7 GB**（十进制，不是运行显存）。该体积也不包含推理时的缓存等开销。

模型卡宣称支持百万 token 上下文，随权重提供的配置是 **262,144**，百万窗口示例需要额外的 YaRN 长度配置。SGLang 测过的 H200 与 GB300 配方则按 **131,072** 提供服务；其中列出的张量并行配置分别为 **8 卡**与 **4 卡**。这三种数字回答的是不同问题，不能把模型卡上限当成默认值，也不能把它当成百万长度下的速度或质量实测。团队在模型卡报告 DeepSWE **72.1%**，高于上一版的 **59.7%**；本期未复测。准备处理长文档或视频时，先用自己的输入查峰值内存、首 token 延迟和长段落的检索准确性。

来源：[inclusionAI 模型卡](https://huggingface.co/inclusionAI/Ling-3.2-flash) · [权重文件清单](https://huggingface.co/inclusionAI/Ling-3.2-flash/tree/main) · [原始模型配置](https://huggingface.co/inclusionAI/Ling-3.2-flash/raw/main/config.json) · [SGLang 配方与实测范围](https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.2-flash)。

## 02｜四家推动代理上下文互通：可共享文档，不等于可搬走聊天历史

OpenAI、Notion、Microsoft 和 NVIDIA 的联合公开信标注 **12 月 7 日**更新。它把知识库、技能、指令和代理生成的文档列作适合跨工具复用的内容，点名已有的 MCP、AGENTS.md、Agent Skills 和 Agent Plugins。信中也明确承认，聊天历史、记忆、个性化等内部状态可以留在原平台。**这是扩展标准的承诺，不是已经上线的迁移工具，也没有给出统一格式或交付时间。**

对有多个代理的团队，第一步可以先让两种工具读取同一份仓库指令和知识库，再检查它们能否获得相同的授权范围。更值得等的是权限能否随材料迁移：例如源系统撤回某个成员的读取权限后，目标代理是否也会失去访问，还是仍能通过先前的副本读到。

来源：[Interoperable Context 联合公开信](https://interoperable-context.org/letter)。

## 03｜Claude-Mem 17.2.6：SQLite 排名、Postgres 漏召回是两件事

**12 月 8 日 03:10（北京时间）**，Claude-Mem 发布 **17.2.6**，自动更新清单在查阅时也指向该版本。上期讨论的 #6828 是更换语义检索后端的提案；这一版下列修复不依赖那项提案。

- **SQLite 提示词排序（#6816）**：合并后的实现按 Unicode 码点计算检索词长度，与 SQLite 的字符串长度口径一致。此前像「𠮷」这样的补充平面汉字在 JavaScript 中占两个 UTF-16 码元，但 SQLite 算一个字符，混在查询里可能让词频权重偏低。
- **Postgres 中文、日文等查询（#6852）**：含未分词文字的普通关键词回退到已有的子串匹配，例如用「東京」找「新東京駅開業」；带引号、排除项或 `or` 的查询仍走原有语法路径。作者报告 **8 项测试**通过，说明未运行启用 `pg_textsearch` 的现场集成测试；本期也未复测。
- **升级路径（#6785）**：发行说明确认收录了 liuyinchu 的防降级修复。旧版 hook 回收进程时，不再因版本不一致就自动替换已经就绪的较新 worker；这不是禁止用户主动回退。发行版还包含旧库观察记录的 v79 迁移，升级后值得先核对新记录能否写入，再用实际查询验收检索。

来源：[17.2.6 发行说明](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.6) · [默认自动更新清单](https://raw.githubusercontent.com/thedotmack/claude-mem/main/releases/promoted-release.json) · [SQLite 排名变更 #6816](https://github.com/thedotmack/claude-mem/pull/6816/files) · [Postgres 查询变更 #6852](https://github.com/thedotmack/claude-mem/pull/6852) · [Worker 防降级 #6785](https://github.com/thedotmack/claude-mem/pull/6785)。

## 04｜Deep Agents CLI：模型拒绝时，不再只留一个空回合

**12 月 8 日 01:01（北京时间）**发布的 `deepagents-code 0.2.18` 将供应商返回的拒绝内容显示出来，而不是静默结束回合。这是 CLI 的呈现修复，不改变模型的拒绝策略。新版同时把 `langchain-core` 最低版本从 **1.9.1** 提到 **1.9.2**。若脚本曾把空输出一律当成接口无响应并自动重试，升级后先用测试输入确认它能区分供应商拒绝、超时和空结果；不要靠回合是否为空猜原因。

来源：[Deep Agents CLI 0.2.18 发布说明](https://github.com/langchain-ai/deepagents/releases/tag/deepagents-code==0.2.18) · [PyPI 版本记录](https://pypi.org/project/deepagents-code/0.2.18/)。

## 每日 GitHub AI 热点

12 月 8 日 **08:58（北京时间）**采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 与「stars today」取自同一页面，不是精确滚动 24 小时。查看了项目说明与许可；未安装试跑，热度不代表质量。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [icm-architect](https://github.com/RinDig/icm-architect) | 8,825 | +1,293 | MIT；把工作流程拆成文件夹和 Markdown 供代理按步骤读取，也可为旧目录拟迁移方案。先在副本上检查引用与文件移动，不直接改主工作目录。 |
| [Magnitude](https://github.com/magnitudedev/magnitude) | 11,778 | +1,026 | Apache-2.0；本地推理引擎，可以把部分专家权重分布到显存、内存和 SSD。对显存不够的用户有用，但能加载不等于交互够快；优先测磁盘参与后的延迟。 |
| [Archify](https://github.com/tt-a1i/archify) | 105,448 | +712 | Apache-2.0；让编码代理把代码结构、项目说明或 PR 整理成交互图。生成图是讲解稿，架构关系仍应对照源码核验。 |
| [Unsloth](https://github.com/unslothai/unsloth) | 82,123 | +483 | 本地模型运行与微调工具；核心包是 Apache-2.0，部分可选组件另有 AGPL-3.0 条款。若要嵌入服务，应按用了哪些模块和权重分别查许可。 |

## 还需要观察

本期最值得追踪的两个验证：Ling-3.2-flash 拉长到百万窗口后还能否保持实际检索质量；代理上下文的互通标准能否同时传递授权范围并执行撤权。前者需要实测，后者需要公开规格与可运行实现。
