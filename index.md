# AI 前沿札记

> 更新日期：2026-12-28（Asia/Shanghai） · 第 067 期
>
> 信息范围：12 月 27 日 09:00 至 12 月 28 日 09:00（北京时间）；回看过去 72 小时尚未收录的重要进展。来源于 28 日核对，GitHub 日榜于 08:59 采样。

## 本期速览

- **OpenAI 发布八篇声称证明强形式 BSD 猜想的数学手稿。** 这轮不仅讨论秩，还给出 L 函数首个非零泰勒系数的算术公式；研究者已有 Lean 形式化材料可检查，但尚不等于数学界承认猜想已解决。
- **OpenMOSS 放出仅用仿真强化学习训练的 27B 机器人操作模型。** 公开模型和运行代码；在作者的评测中实现从仿真向两类真实机械臂迁移，精细操作仍是明显短板。
- **Google 开始给 Gemini Carbon、Neon 部署专门的密码学安全限制。** 防御性后量子密码迁移、教学及正常数学证明仍可获得帮助；公告没有证明某种广泛使用的密码已经被 AI 破解。

## 01｜从秩到首项系数：OpenAI 数学仓库更新强形式 BSD 猜想的候选证明

北京时间 12 月 27 日 15:10，[OpenAI 数学仓库 PR #11](https://github.com/openai/math/pull/11) 合并，加入了署期 12 月 25 日的八篇手稿及配套 Lean 源码（第 387 个成果组）。本次工作的背景是 12 月 19 日公布的四篇手稿，当时团队声称已证明有理数域上椭圆曲线的 BSD 秩猜想，但一般情形的首项系数尚未确定。

BSD 猜想联系的是同一数学对象的两类信息：一边是椭圆曲线有理点群的代数结构，另一边是相关 L 函数在中心点附近的解析行为。如果 L 函数在 s=1 附近的第一项非零泰勒项为 c(s−1)ʳ，秩形式关注指数 r，强形式进一步要求系数 c 由周期、调节子、Tate–Shafarevich 群、Tamagawa 数及有理挠点等算术量给出。**即使秩已经确定，也不能由此自动得到首项系数。**

| 公开材料 | 主张与范围 |
| --- | --- |
| 12 月 19 日手稿 | 有理数域上椭圆曲线的秩等式；一般首项系数未定 |
| 12 月 25 日第 V 篇 | 有理数域上椭圆曲线的强 BSD 公式 |
| 第 VII 篇 | 数域上任意阿贝尔簇的 BSD 公式（秩及首项系数） |
| 第 VIII 篇及配套形式化 | Artin 扭曲情形；仓库说明对应 Comparator 定理只形式化零点阶数，不包括扭曲首项系数 |

本次还提供十一条 Comparator 定理的链接。形式化范围说明列出了主定理及若干相关结果，但也明示部分比较结果在 Lean 外完成。原仓库把这些由未公开内部模型生成的成果定位为待检验的研究材料，并非经过学术期刊评审的定稿。与此同时，本次合并修正了 19 日有限性手稿第 479 页命题 18.3 证明中的生成元数目估计，项目方称定理陈述未改变。

**现在能核实什么。** 可以查阅按版本记录的手稿、Lean 定理陈述和证明文件，对照经典猜想的准确表述；本期没有独立编译形式化、核查完整依赖或审完纸面证明。克雷数学研究所（CMI）12 月 23 日针对 19 日候选解发表声明，称其与此前黎曼猜想候选证明同样重要，同时强调仍需形成严格的数学理解。这不是对 25 日这批新手稿的独立验收。CMI 现行规则要求合格出版物发表、至少经过两年及国际数学界广泛认可，才能考虑奖金问题。

这次更新的意义不只是某个题目被交给模型求解，而是它给出了多篇相互依赖的理论构造以及可供复核的形式化产物。接下来应关注独立数论专家能否核对定义、假设和证明链，特别是形式化与原始数学命题是否等价、未进入 Lean 的部分是否成立；截至本期仍不能宣布 BSD 猜想已获公认解决，也不能说内部数学模型已向用户开放。

来源：[OpenAI #11 合并记录](https://github.com/openai/math/pull/11) · [12 月 25 日成果组](https://github.com/openai/math/blob/main/history.md#december-25-2026) · [第 V 篇手稿](https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026) · [第 VII 篇手稿](https://github.com/openai/math/tree/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026) · [Lean 形式化范围及定理链接](https://github.com/openai/math/blob/main/lean/docs/387.md) · [仓库说明](https://github.com/openai/math/blob/main/README.md) · [CMI 12 月 23 日声明](https://www.claymath.org/news/millennium-prize-problems-update-2/) · [千禧年问题规则](https://www.claymath.org/millennium-problems/rules/)。

## 02｜72 小时回看｜OpenETA-RL：把机器人仿真任务变成可验证的训练信号

OpenMOSS 于北京时间 26 日 13:42 上传了 ETA-RL-27B 完整权重。它从 Qwen3.8-27B 出发，在 186 项仿真任务上通过可验证奖励强化学习（RLVR）获得机器人操作能力，项目方报告共训练 436 步、采集约 51 万条轨迹，没有使用人类操作示范作为此次强化学习的训练数据。这不意味着基础模型没有经过人类数据预训练，也不意味着现实机器人的传感器、标定及控制接口不需要人工准备。

它尝试让通用多模态模型通过视觉与机器人状态理解场景，再利用代码和控制工具开展操作，执行后读回反馈。研究团队将这一流程接入五种编程代理框架，包括 Codex、Kimi Code、DeepSeek Harness、pi 和 OpenCode。相比只输出低层动作的专用策略，研究目标更接近能利用已有软件工具处理多种操作任务的通用代理。

| 测试设置 | 项目方报告的成功率 |
| --- | ---: |
| 同一底座 Qwen3.8-27B，438 项仿真任务 | 11.2% |
| ETA-RL-27B，同组审计提示和评判标准 | 79.27%（1,736/2,190） |
| ETA-RL-27B，同组任务隐藏评判标准 | 79.73% |
| ETA-RL-27B，改用原始基准提示、不附标准 | 68.24% |
| 未见 VLABench（50 项任务） | 76.0%（190/250） |

438 项混合基准包含训练内和训练外任务，每项五个固定随机种子，匹配每次最多 25 万输出 token 的预算；以上为 BF16 模型在团队标准环境下的结果。使用原始提示后成绩下降约 11 个百分点，说明任务提示形式仍影响表现，不能把 79.3% 直接外推到任意机器人任务。

**真机数据更能揭示边界。** 在 Franka Research 3 上，清理桌面 10/10、叠盘子 10/10、形状插槽 6/10，合计 26/30（底座 4/30）。在训练时未见的双臂 AgileX PiPER 上，抓放、双环汉诺塔和拧瓶盖分别成功 7/10、2/10、2/10。作者称未进行真机微调；结果仍是每任务十次的小样本，不是工业现场连续运行的可靠性数据。

权重以 Apache-2.0 开放，八个 BF16 Safetensors 分片合计约 54.71 GB（不含运行时缓存），配置最大上下文 262,144 token；框架和运行代码也已公开。[代码许可](https://github.com/OpenMOSS/OpenETA-RL/blob/main/LICENSE) 为 Apache-2.0。研究者可从仿真评测开始，不必购买作者的设备；真实平台部署仍需独立安全限位及人工监护。对需要精密装配或科研设备控制的人，尤其有价值的是对接触、标定误差、不同机械结构和重复任务稳定性的后续评估，而不只是观赏一次成功演示。本期未部署模型或复做真机实验。

来源：[OpenMOSS 技术项目页（方法和真机逐项数据）](https://openmoss.ai/OpenETA-RL) · [OpenETA-RL 代码](https://github.com/OpenMOSS/OpenETA-RL) · [模型卡与完整评测](https://huggingface.co/OpenMOSS-Team/ETA-RL-27B) · [权重文件](https://huggingface.co/OpenMOSS-Team/ETA-RL-27B/tree/main) · [模型提交记录](https://huggingface.co/OpenMOSS-Team/ETA-RL-27B/commits/main)。

## 03｜Gemini 的密码学新限制：防御迁移与研究能力不是一回事

北京时间 27 日 22:50，Google DeepMind 发布公告，称已经开始向最新的 Gemini Carbon 和 Neon 部署专门保护机制，并将进一步明确生成式 AI 禁止用途政策，限制利用模型削弱广泛使用的密码方案及其安全假设。这是在美国 ONCD、NSA、CISA 于 12 月 2 日倡议加快后量子密码（PQC）迁移，以及 Google 等八家公司随后共同表态后，公开宣布的模型侧措施。

公告区分了使用场景：

| 场景 | Google 公布的变化 |
| --- | --- |
| 利用模型破坏现行广泛应用的密码安全 | 已开始部署针对性限制 |
| 迁移应用至后量子密码、使用密码库保护软件 | 仍支持防御工作 |
| 密码学教材学习、数学证明生成与检查、其他科研 | 仍支持相关正常研究 |

Google 也承认双重用途研究可能遇到不必要的拒答，并称将继续减少误拒；尚未公布两款模型该限制的完整评测结果、误拒率、各服务入口部署进度或实际破解案例。因此不能把该公告解读成“AI 已攻破某种具体的广泛使用的加密算法”，也不能保证每条正常科研请求不会受到影响。

对软件和科研团队，当前可执行的工作是梳理长期数据、签名及第三方库中依赖的密码方案，基于官方标准和供应商支持安排迁移与兼容性测试，而不是根据模型回答判断现有密码是否安全。这也是为什么后量子算法准备度和模型产品策略应分别评估。

来源：[Google DeepMind 27 日原公告](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) · [ONCD、NSA、CISA 12 月 2 日联合声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) · [Google 等企业 12 月 3 日联合表态](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/) · [NIST 后量子密码标准与迁移资料](https://csrc.nist.gov/projects/post-quantum-cryptography)。

## 简讯

- **回看 27 日凌晨｜DeepSeek Harness 0.4.0 首个候选版。** 00:14（北京时间）发布的 `dsh-v0.4.0-rc.1` 新增会话全文索引，可检索消息正文、思考内容和工具调用；标题、翻译、时间线及自动审查支持分配不同辅助模型，工作区可关联多个本地目录。同时重构 Agent 启动和工具注册接口、调整上下文压缩，并取消子代理结构化输出协议，调用者改读最终回复。长期维护自定义插件或依赖会话存储结构的开发者不宜当成无迁移成本的小版本。它是预发布 RC，不是稳定 0.4.0；本期未安装。[发布及迁移提示](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-rc.1) · [MIT 许可](https://github.com/deepseek-ai/deepseek-harness/blob/master/LICENSE)。

## 每日 GitHub AI 热点

12 月 28 日 08:59（北京时间）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)，本次页面共 13 个项目，并与第 060–066 期比对。下表的 today 增星与累计 star 是同次页面统计，非精确滚动 24 小时增量。重复上榜但尚无新变化的项目不再罗列；传统优化工具仅在有明显科研或代理工具调用价值时收入。

| 仓库 | 累计 star | 日榜增星 | 用途、更新与限制 |
| --- | ---: | ---: | --- |
| [Google OR-Tools](https://github.com/google/or-tools) | 15,963 | +649 | [Apache-2.0](https://github.com/google/or-tools/blob/main/LICENSE)，约束规划和运筹优化库，可作为 AI 排程工具的确定性求解器。28 日 01:18–02:02，北京时间主分支合并三项修复：切换目标时清除旧常数偏移 [#5866](https://github.com/google/or-tools/pull/5866)、无界 FlatZinc 集合变量返回 MODEL_INVALID 而非崩溃 [#5867](https://github.com/google/or-tools/pull/5867)、CP-SAT 在去重 no_overlap 时跳过已失效的可选区间 [#5868](https://github.com/google/or-tools/pull/5868)。最后一项可影响最优解判断，值得排程用户关注。已合并主分支，不是已发布新稳定版；当前 [v10.0-rc.1](https://github.com/google/or-tools/releases/tag/v10.0-rc.1) 仍为候选版。 |
| [Pi Web](https://github.com/agegr/pi-web) | 9,524 | +200 | [MIT](https://github.com/agegr/pi-web/blob/main/LICENSE)。面向本机 Pi 编程代理的 Web 与桌面客户端。[v0.26.0](https://github.com/agegr/pi-web/releases/tag/v0.26.0)（27 日 19:00）把手机远程访问测试版加入 Mac/Windows 桌面，Android 10+；项目称默认节点协助点对点连接，并注明部分网络需中转或其他 VPN。此功能不在 npm/Docker 版，Windows 仅自动测试、iPhone 未真机验证。[v0.26.1](https://github.com/agegr/pi-web/releases/tag/v0.26.1)（28 日 00:00）修复只读安装目录导致启动失败及中日韩输入法重命名提前提交的问题。远程访问仍应审核设备控制权限及验证方式。 |
| [Lusor](https://github.com/lusor-ai/lusor) | 1,750 | +58 | 回看 26 日 23:36 发布的 [v0.7.10](https://github.com/lusor-ai/lusor/releases/tag/v0.7.10)：为本地手机代理提供统一的 phone 接口，旧自定义 `page.*` 与 `device_*` 调用需迁移；增加本地技能测试及 iOS 敏感文本 Unicode 匹配改进。本地 Android/iOS 客户端并不等于已经验证可无人值守执行任意应用任务。仓库根、CLI、SDK 为 [MIT](https://github.com/lusor-ai/lusor/blob/main/LICENSE)，Android 引擎与应用为 AGPL-3.0-only，iOS WDA 分支为 BSD-3-Clause；具体范围见 [README 的许可证说明](https://github.com/lusor-ai/lusor#license)。远程服务亦不等同本地开源运行时。 |

[上一期：第 066 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-27.md)
