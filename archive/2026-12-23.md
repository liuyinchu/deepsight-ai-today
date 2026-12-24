# AI 前沿札记

> 更新日期：2026-12-23（Asia/Shanghai） · 第 062 期
>
> 信息范围：12 月 22 日 09:00 至 12 月 23 日 09:00（北京时间）；较早的新发布按 72 小时回看标注。来源于 12 月 23 日核对，GitHub 日榜于 09:02 采样。

## 本期速览

- **Kimi 首次推出 Flash 档，瞄准高频工作。** 已在产品中逐步上线；官方同时预告低价 API 和开放权重，但这两项尚未开放。
- **Mistral Voxtral 3.1 加入粤语转录和长录音支持。** 做访谈记录或语音应用时，可以按录音文件与实时流分别选模型。
- **紫东太初 5.1-4B 发布权重及仿真工具链。** 机器人研究者可下载基础模型和训练数据，但真机脚本与部分专用权重仍未提供。

## 01｜Kimi K3.2 Flash：长上下文不再只属于旗舰档

月之暗面 12 月 22 日推出首个面向高频工作的 Flash 模型，Kimi Code 更新日志标注 12 月 21 日。新模型能接收图片、视频，支持 **1,048,576 token** 上下文和三档推理强度。Kimi Work、网页版、移动端和 Code 已开始逐步推送；Code 的旧 Andante／新 Plus 及更高会员可使用，默认推理强度为 high。官方说明切换模型会丢失原会话已有的上下文缓存，因此长会话不宜仅为节省成本反复切换。

按官方**预告**的独立 API 单价（美元／百万 token）：

| 输入 | 输出 | 缓存命中输入 |
| ---: | ---: | ---: |
| 0.30 | 1.20 | 0.006 |

以单次 100,000 输入、10,000 输出 token、无缓存为例，纯模型调用按预告价约 0.042 美元，未计额外工具或重复推理。当前不能按这个价格直接开通 API，权重也尚未提供；产品会员额度和将来的按量 API 是不同计费方式。

它更适合文献初筛、财报表格抽取、并行代码阅读等可分拆的任务，而不是直接替换负责复杂推导的旗舰模型。厂商也承认 K3.1 Pro 对高难任务更强，Flash 在 Max 档可能过度推理，模型也偶尔会探索任务范围之外的文件。需要比较的是同一工作负载的成功率和总成本，而不只是单个 token 单价。

来源：[Kimi 模型技术公告与预告价格](https://www.kimi.com/en/blog/kimi-k3-2-flash) · [Kimi Code 更新日志与会员范围](https://www.kimi.com/code/docs/en/kimi-code/whats-new.html)。

## 02｜72 小时回看｜Voxtral 3.1：一段录音的转录，与实时语音对话是两类需求

Mistral 12 月 21 日公布四款 Voxtral 3.1 音频模型，在 API 和 AI Studio 均为公开预览。转录方面的实用新增包括粤语识别、限定 2–5 个候选语言、离线转录中提供说话人参考，以及 API 单个长音频文件上限增至 2 GB（AI Studio 为 1 GB）。实时版增加主动结束当前片段并请求输出的能力。

| 用途 | 预览版 | 公告单价 | 60 分钟音频示例 |
| --- | --- | ---: | ---: |
| 会议或访谈文件转录 | Mini Transcribe 3.1 | 0.0035 美元/分钟 | 0.21 美元 |
| 文件转录（更高精度档） | Small Transcribe 3.1 | 0.004 美元/分钟 | 0.24 美元 |
| 边说边转录 | Mini Transcribe Realtime 3.1 | 0.008 美元/分钟 | 0.48 美元 |

上述仅为语音识别费用，不包含后续总结、语言模型或语音合成。文件版覆盖 54 种语言，实时版覆盖 46 种语言及方言；官方称实时延迟低于 500 ms，不能当成整个语音助手的端到端响应保证。对需要粤语、普通话及英语混杂的组会或访谈，限定候选语言有实际意义，但专业术语、多人重叠说话的准确率还需用自己的录音检验。这里的“文件转录”指非实时 API，不是声明可以在本机离线完成。

来源：[Mistral 3.1 发布说明](https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family) · [Mini 文件转录模型](https://docs.mistral.ai/models/voxtral-mini-transcribe-3-1) · [Mini 实时转录模型](https://docs.mistral.ai/models/voxtral-mini-transcribe-realtime-3-1)。

## 03｜72 小时回看｜紫东太初 5.1-4B：同一个模型，机器人动作接口改变了什么？

紫东太初代码仓库标注 2026 年 12 月发布，12 月 20 日晚（北京时间）仍有更新。本期回看其已公开的 4B 基础模型权重、训练流程、四套仿真评测工具和筛选出的 24,607 条监督微调仿真轨迹。模型接受文本、图像和视频，可生成步骤计划或控制程序。

作者在 RoboCasa365 仿真中报告同一基础模型使用视觉语言动作（VLA）工具体系时获得 **46.80%** 成功率，直接控制末端执行器（EEF）时为 **14.80%**。二者是不同运行配置，不能把 32 个百分点差值解释成单个模型模块的独立因果增益。在 RoboDojo 中，另行专门训练的版本成功率为 34.17%，公开基础版对应 17.62%；专用版本权重尚未公开，不能据其成绩承诺基础版效果。

对机器人实验室而言，有了可下载基础模型和仿真环境，才有机会在同一任务、同一控制接口与相同初始条件下对比。项目仓库提供真机演示说明，但实际真机执行脚本仍标为随后发布；不能把仿真成功率视作实体设备的成功率。代码为 Apache-2.0，模型还涉及上游视觉编码器的许可，数据集为 CC BY-NC 4.0（研究教育用途）；部署前需分别核对。

来源：[紫东太初仓库及评测表](https://github.com/Taichu-AI/ZDTaichu5.1-4B#benchmark-results) · [公开模型权重](https://huggingface.co/TaichuAI/ZDTaichu5.1-4B) · [训练数据](https://huggingface.co/datasets/TaichuAI/ZDTaichu5.1-RUA-SFT)。

## 每日 GitHub AI 热点

12 月 23 日 09:02（北京时间）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)，对照第 055–061 期。「stars today」对应日榜展示窗口，不等于精确滚动 24 小时。以下为本期榜单中新选的真实用途项目；仅核对文档与发布记录，未安装或实测。

| 仓库 | 累计 star | 日榜增星 | 用途、更新及限制 |
| --- | ---: | ---: | --- |
| [NVIDIA NOCA](https://github.com/NVIDIA/NOCA) | 8,786 | +2,518 | [Apache-2.0](https://github.com/NVIDIA/NOCA/blob/main/LICENSE)，实验性电脑操作代理研究工具，目标桌面与代理沙盒分离，可检查操作日志及授权。当前 [v0.0.1](https://github.com/NVIDIA/NOCA/releases/tag/v0.0.1) 是 12 月 17 日（北京时间）发布的初版；不捆绑模型权重，隔离也不自动证明无人值守任务安全可靠。 |
| [Pi](https://github.com/earendil-works/pi) | 128,541 | +321 | [MIT](https://github.com/earendil-works/pi/blob/main/LICENSE)。[v1.11.0](https://github.com/earendil-works/pi/releases/tag/v1.11.0)（12 月 22 日 06:24 北京时间）增加自定义分类及图像模型配置，并接入 Claude 5.6。适合希望定制模型和工具链的开发者；默认继承启动进程权限，没有内置文件和网络权限系统。 |
| [Alibaba Open Code Review](https://github.com/alibaba/open-code-review) | 59,997 | +63 | [Apache-2.0](https://github.com/alibaba/open-code-review/blob/main/LICENSE)。以 Git diff 和确定性流程组织模型审阅；[v1.15.0](https://github.com/alibaba/open-code-review/releases/tag/v1.15.0)（12 月 22 日 20:27 北京时间）调整搜索多轮后的证据复核，并修正 CI 的 Node 24/Debian 环境。连接外部模型时需留意提交内容送往何处；不是自动批准 PR 或替代维护者审阅的工具。 |

[上一期：第 061 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-22.md)
