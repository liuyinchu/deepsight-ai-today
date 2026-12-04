# AI 前沿札记

> 更新日期：2026-12-04（Asia/Shanghai） · 第 043 期
>
> 信息范围：12 月 3 日至 12 月 4 日早间，补记 12 月 2 日的研究与模型发布，以及 12 月 1 日的 Bedrock 预览。查阅日期：2026-12-04。

## 本期关注：平均分上去了，哪里还会失手？

两项新公开的评测把问题说得很具体：代码在多数测试上更快，可能仍输在两份输入；网页任务能做完，也不代表遇到错误指令时能停下来。到了部署环节，预算和重试同样需要单独验证。

## 01｜FrontierCS 2：平均分超过论文作者，仍可能判失败

伯克利人工智能研究实验室 12 月 2 日发布了 FrontierCS 2 的项目解读与扩展榜单。预印本最早在 10 月提交，并非 12 月新论文。与只给题目、检查最终程序的基准不同，团队从真实论文仓库移除贡献代码，让代理在留下的代码上提交替代实现。**48 项任务覆盖 13 个方向**，包括数据库、机器学习系统、高性能计算和机器人；每次有 **5 小时**，可用开发工作负载迭代，最后只在隐藏测试上评一次。

过线要求是隐藏测试的各项指标和工作负载都达到参考门槛。例子是 KV 缓存压缩：一个方案拿到最高综合分，仍有 **24 篇文章中的 2 篇**准确率低于参考实现，最终未过线。作者的扩展榜单覆盖 20 个模型与配套运行工具的组合，每项运行一次。Claude Opus 5.5 配 Claude Code 通过 **28/48**；两款 Gemini 4 各过 **26/48**。这些是具体工具、预算和测试集下的系统表现，不是裸模型排名，也没有测从零选择课题、取得新科学结论的能力。本期未复跑实验。

来源：[BAIR 项目解读与案例](https://bair.berkeley.edu/blog/2026/12/02/fcs2/) · [项目原榜](https://frontier-cs.org/?v=2) · [arXiv 预印本](https://arxiv.org/abs/2610.29932)。

## 02｜MolmoWeb 2：网页任务完成率和拒绝能力，应该分开量

Ai2 12 月 2 日发布基于 Qwen3.5 的 **4B、9B、27B** 网页操作模型，开放权重、训练资料和评测工具。27B 权重标注 Apache-2.0。模型接收任务描述、当前页面截图和最近 **30 个操作**，输出下一步点击、输入或滚动等调用。模型负责提出动作，仍需外部程序连接浏览器、执行调用并控制权限。

按 Ai2 的评测，27B 在 Online-Mind2Web 上以 GPT-6 Luna 判分，成功率为 **75.3%**，4B 为 **60.3%**；27B 在另一套 WebVoyager 上为 **94.2%**。这两套数字不能直接比较，网页变化和判分方法都会影响结果。作者还报告，加入约 4,000 个拒绝示例后，27B 在 WebTailBench-Refusals 上从 **61.9%** 升到 **95.5%**，后续强化学习阶段保持 95.5%；这不是对所有网站和指令的安全保证。试用时值得用目标页面重测，并把只读成功率和外部写入出错率分开记录。本期未部署。

来源：[Ai2 发布与评测条件](https://allenai.org/blog/molmoweb2) · [27B 模型卡、许可与限制](https://huggingface.co/allenai/molmoweb2_27B)。

## 03｜Claude-Mem 17.2.1：先记待索引记录，再把任务交给 Chroma

12 月 3 日，**17.2.1** 打标签，并被项目选为自动更新版本。ZedingZhang 的 **#6734** 修复的是导入已有 Claude-Mem 记录的 HTTP 接口：写入 SQLite 后，观察记录还可能在队列里等 Chroma 索引。若较新的记录先写入、推进了增量扫描的进度线，旧记录又因重启没来得及写，就可能留在数据库里却进不了索引。现在接口在派发前先记下待写记录，重启后索引补扫仍能找到它们。

这项修复适用于新导入，不会自动全量重扫旧版本漏索引的记录；也与上期讨论的历史聊天导入命令不同。项目同一天合并的 **#6732** 则修复路径迁移前的 SQLite 备份，让快照包含仍在预写日志（WAL）中的已提交内容；它在 **17.2.1 标签之后**合并，不能当作该版本已经交付。这里核对了发布与标签关系，未执行本机升级或复跑 Chroma 回归测试。

来源：[17.2.1 发布说明](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.1) · [自动更新清单](https://raw.githubusercontent.com/thedotmack/claude-mem/main/releases/promoted-release.json) · [导入修复 #6734](https://github.com/thedotmack/claude-mem/pull/6734) · [备份修复与标签比较](https://github.com/thedotmack/claude-mem/compare/v17.2.1...99b6ebc6caad9431be0b7ced8572a2c0cabe4287)。

## 04｜Bedrock 托管代理预览：应用能叫停，不等于平台能预先封顶

AWS 12 月 1 日宣布在 Bedrock 预览 Claude Managed Agents。预览不额外收托管代理服务费，模型调用、自动工具权限判断所消耗的模型 token、AgentCore 运行和存储仍可计费。Claude Platform 可按公示价格设置会话上限，达到上限后不再发起新的模型请求，但在途请求仍会完成，最终金额可能略超。相比之下，**Bedrock 预览拒绝会话的 `budget` 字段**。应用可以累计模型请求的用量事件并请求中断，但这不能把已经发生的费用撤回。

另一个差别会影响异常重试：如果创建代理或会话的响应丢失，AWS 明确说明再次创建可能产生第二个对象，建议先查询已有对象。这是上一期「恢复对话不等于外部操作只执行一次」的具体例子。接入前可以分别检查预算、创建重试、工具写入三个边界，而不是默认随模型一起迁移。

来源：[AWS 预览公告](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) · [Bedrock 架构与计费](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html) · [会话预算限制](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html) · [重试说明](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html#claude-managed-agents-bedrock-retries) · [Claude Platform 会话预算与计量边界](https://platform.claude.com/docs/en/managed-agents/budgets)。

## 每日 GitHub AI 热点

12 月 4 日 **08:56（北京时间）**读取 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 与「stars today」出自同一个快照；日榜增星不是精确滚动 24 小时。以下都未安装试跑，增长只表示关注度。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | 216,262 | +966 | 仓库主体 AGPL-3.0。将网页转为适于代理读取的内容，可用本机版或自托管服务；Alexandria 数据提供方目录是云端功能，不随自托管安装。 |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | 80,228 | +689 | MIT 的跨来源检索技能。适合整理已有访问权限的公开报道与讨论；每个来源仍受凭证、接口、主题覆盖限制，不能把一次报告当作全网采样。 |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 70,550 | +585 | Apache-2.0。将 Blender、QGIS 等软件能力包成代理可调用的命令；适配器覆盖范围和宿主软件许可分别核对，不等于整个图形界面都可自动操作。 |
| [OpenSRE](https://github.com/Tracer-Cloud/opensre) | 18,029 | +365 | Apache-2.0，仍是公开 Alpha。自托管命令行可读 CI 失败日志、提出修复；试用先用脱敏日志和受限权限，保留人工核对与发布步骤。 |

## 还需要观察

同一软件任务除了平均速度，还应留一组不能退步的输入；同一浏览器任务除了能否做完，还应记录有没有误提交、误授权或重复执行。把这两类失败单列，比用一个综合分决定能否上线更有用。
