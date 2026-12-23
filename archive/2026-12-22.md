# AI 前沿札记

> 更新日期：2026-12-22（Asia/Shanghai） · 第 061 期
>
> 信息范围：12 月 21 日 09:00 至 12 月 22 日 09:00（北京时间）；较早的论文按与本期公告的关系单独标注。来源于 12 月 22 日核对。

## 本期速览

- **Claude 5.6 保持 token 单价，但旧脚本关闭推理会报错。** 同日上线测试的 3D Builds 可以把草模导出为 STEP，供 CAD 用户继续检查。
- **OpenAI 用 Voyager 向部分机构提供 GPT-Ada，不是面向公众的发布。** 同日公开的物理案例说明了哪些计算由作者复算、哪些环节有形式化证明。
- **中国人工智能法草案拟提请全国人大常委会审议。** 目前公布的是 12 月 28–31 日的会议安排和建议议程，不是新规生效。

## 01｜Claude 5.6：模型单价没变，迁移不能只换模型名

Anthropic 的 12 月 21 日公告发布 Opus 5.6 和 Sonnet 5.6。Claude API 每百万输入／输出 token 的标价分别是 **4／20 美元**和 **2／10 美元**，与各自上一版相同。两款的自适应推理都常开，显式传旧参数关闭会报错。如果原先靠关闭推理控制延迟或成本，迁移时应按新接口的推理强度设置试跑同一批任务，比较完成率、耗时和整项消耗；单价不变不意味着账单不变。同名强度档在新旧模型上也不保证用同样多的推理 token。

同日推出的 **Claude 3D Builds** 是另外一项功能，向 Pro、Max 和 Ultra 用户开放测试。可用文字、图像或已有 CAD 开始，导出 STEP 供其他 CAD 软件读取，或用 STL／3MF 做打印原型。对画外壳、支架或夹具草模的人，STEP 的实际价值是能把几何交给下一道工序，但不保证原生可编辑特征树或尺寸公差。检验一次导出，可先做一块尺寸已知的两孔板，只改孔径，再对照两版的孔距、外形尺寸和实体完整性。厂商的应力检查是初步估计，不等于结构验收；本期没有试跑导出或仿真。

来源：[Anthropic 发布公告](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [Opus 5.6 API 变更](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6) · [Claude 3D Builds 测试版说明](https://claude.com/ja/changelog/design-3d-parts-in-claude)。

## 02｜Voyager 限量接入：GPT-Ada 物理案例中，复算和证明分别做到了哪一步

OpenAI 的 12 月 21 日公告把 GPT-Ada 的初期使用范围限定在选定的公司与研究机构。部分合作方可直接使用模型，部分由 OpenAI 代做实验；公告提到 Codex、API 和合作平台这些通道，并不表示普通账号已获权限。

同日发布的物理案例比一个总分更容易核对。De Luca、Silverstein 与 Torroba 的预印本于北京时间 **12 月 18 日 15:59** 提交，描述了一个在指定有效场论假设下具有亚稳正能量极小值的 M 理论模型。作者称他们用 Mathematica 人工复算了第 4 节；附录中的 Lean 证明覆盖指定的壁面丛拼接与通量计算，不是对整篇稳定性结论的形式化证明，也不是对真实宇宙加速膨胀的观测验证。另一个案例中，Craig 给出的是手征 SU(5) 在空间格点、连续时间下的哈密顿量构造，提供走向实时计算的路径，而不是已经完成标准模型全套实时模拟。两项都是有明确范围的研究结果，本期未运行其复现代码。

来源：[Voyager 开放范围](https://openai.com/index/voyager/#availability) · [OpenAI 物理案例说明](https://openai.com/index/gpt-ada-physics/) · [De Luca 等预印本，第 1.2 节及附录 F](https://arxiv.org/html/2612.30255v1) · [Craig 预印本](https://cdn.openai.com/pdf/e30847dd-30ae-4b10-94c2-d0797c97be47/hamiltonian-formulation-of-chiral-lattice-gauge-theories.pdf#page=1)。

## 03｜中国人工智能法草案拟提请审议，公布的是程序而非条文

新华社 12 月 21 日报道，全国人大常委会将于 **12 月 28–31 日**举行会议。委员长会议建议审议国务院关于提请审议人工智能法草案的议案。对开发者和采购方，值得跟踪的是正式草案、适用范围与后续审议结果；这份通稿没有公布可据以修改产品流程的新义务，也没有确定生效日。

来源：[新华社会议通稿](https://www.news.cn/politics/20261221/faae36f31b9f4bc19f499dafa0bf7d4f/c.html)。

## 每日 GitHub AI 热点

12 月 22 日 **09:02（北京时间）**采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)，与第 054–060 期对照。「stars today」是榜单展示窗口，不是精确滚动 24 小时；累计数与当日增量分列。优先列出本期可核实的项目用途或更新，本期没有安装或实测这些工具。

| 仓库 | 累计 star | 日榜增星 | 新变化、用途和限制 |
| --- | ---: | ---: | --- |
| [Google GNM](https://github.com/google/GNM) | 6,662 | +1,839 | [Apache-2.0 代码](https://github.com/google/GNM/blob/main/LICENSE)。第 059 期说的是单摄像头头部预测；北京时间 12 月 22 日 06:02 新增 [GNM Body 预览页与浏览器交互演示](https://github.com/google/GNM/commit/2743c06b0aee2bb5add7a0b99a360c0d95aa1203)，可看人体比例和姿态控制。预览不等于头部预测器已升级为单镜头全身追踪，两套模型也不是已统一的全身模型。 |
| [jcode](https://github.com/1jehuang/jcode) | 23,440 | +442 | [MIT](https://github.com/1jehuang/jcode/blob/master/LICENSE)。Rust 编写的多会话编程代理运行器；[v1.11.7](https://github.com/1jehuang/jcode/releases/tag/v1.11.7)（北京时间 12 月 19 日 21:26，72 小时回看）将缺少完整记录的旧会话与能核算价格的用量数据分开。适合比较并行会话的开销；项目自测的常驻内存不包含远端模型，缺失的历史费用也不会因升级补齐。 |
| [VoiceStudio](https://github.com/debpalash/VoiceStudio) | 133,166 | +1,640 | [AGPL-3.0 代码](https://github.com/debpalash/VoiceStudio/blob/main/LICENSE)，模型授权另查。面向需要本地听写、转录或字幕的用户；[v0.6.2-beta.1](https://github.com/debpalash/VoiceStudio/releases/tag/v0.6.2-beta.1)（北京时间 12 月 19 日 19:54，72 小时回看）仍是预发布，Windows 安装包未签名，ARM64 标为实验性；不要把有安装包当作稳定生产部署保证。 |

[上一期：第 060 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-21.md)
