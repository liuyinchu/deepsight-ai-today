# AI 前沿札记

> 更新日期：2026-12-09（Asia/Shanghai） · 第 048 期
>
> 信息范围：12 月 8 日至 12 月 9 日早间（北京时间），含 12 月 7 日发布的语音模型技术资料。查阅日期：2026-12-09。

## 本期关注：快多少，要看测的是哪一步

Claude 帮研究者从望远镜旧数据中找出一个海王星外天体，但真正有说服力的是没参与轨道拟合的影像也拍到了它。工程上也有类似的区别：语音转写的整卡吞吐不是单条录音的延迟，长上下文的 GPU 成本不是 API 账单，而 vLLM 新版跑得再快，旧部署也不能跳过兼容性检查。

## 01｜Claude 在旧影像中找到候选天体，未参与拟合的影像验证了预测

Anthropic 于 12 月 8 日刊出了多伦多大学博士生 Nolan Koblischke 对 11 月搜索过程的回顾。据他记述，Claude Fable 5.2 用不到 5 小时写程序、搜索公开档案，在每块天空尝试最多约 2.5 万条可能轨迹。它先在 TESS 影像里发现信号，随后用其他年份、其他巡天的影像做交叉检查。研究者按拟合轨道预测位置，再在没有用于拟合的 Subaru 影像中找到了对应光点。

麻省理工学院团队在并行搜寻中也找到了同一对象，编号为 TESS TNO-2。其 11 月预印本报告了 11 个新海王星外天体，另有 8 个尚缺可靠独立影像复查的候选。Koblischke 称，双方合并观测后，轨道拟合精度约为原来的 4 倍。这不是发现第九行星，也不意味着对象已被正式认定为矮行星；按亮度估出的约 700–900 公里直径取决于对表面反射率的假设。

这项案例最值得复用的是验证方式，而不是「不到 5 小时」：在遍历大量轨迹时，背景残余有机会碰巧叠成一个亮点。模型先给出预测，再用独立数据复查，比反复检查同一套图更能区分真目标和假信号。

来源：[研究者在 Anthropic 发表的搜索记录](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data) · [Te Han 等人的 arXiv 预印本](https://arxiv.org/abs/2611.18452)。

## 02｜vLLM 0.35.0 换了运行环境，也移除了旧模型和输出后端

vLLM 于 12 月 8 日 19:07（北京时间）发布 0.35.0。官方发行镜像默认 Python 从 3.12 切到 3.14，默认 CUDA 构建从 13.0.3 升到 13.2.1；ROCm 10.1 的发行 wheel 只面向 Python 3.14。新版移除了 Mamba1 模型及内核、`lm-format-enforcer` 结构化输出后端；旧版 `grpc_server`、`api_server` 和 `run_batch` 入口是已弃用，计划到 0.37.0 才移除。

如果部署镜像挂载了按 Python 3.12 编译的扩展，或服务明确指定旧结构化输出后端，升级不宜只改镜像标签。先在同一批请求上验证扩展能否加载、线上模型能否启动、JSON 输出能否通过原有 Schema，确认后再比较吞吐和尾延迟。这里的版本变化有发行说明支持，本期未运行迁移测试。

来源：[vLLM 0.35.0 发行说明及安装矩阵](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)。

## 03｜Cohere 开放两款转写模型：轻量版更快，混说场景差距更大

Cohere 于 12 月 7 日发布 Transcribe 2（约 20 亿参数）和 Nano（4.5 亿参数），权重采用 Apache-2.0。两者覆盖普通话、英语等 14 种语言，支持逐字稿或清理口头停顿后的文本，并能输出时间戳。Cohere 报告在六个英语长录音数据集上，两者平均词错误率分别是 7.77% 和 8.20%；在语言切换数据集 SwitchLingua 上则是 7.05% 和 14.91%。因此，Nano 在英语长录音上接近大版，不能据此推断它也适合所有中外语混说录音。

项目方报告，在单张 H100、长音频和 Cohere 的 vLLM 镜像下，两款模型分别处理约 4,310 和 8,120 秒音频／秒；开启时间戳后，吞吐分别降约 8% 和 20%。这是并发服务的吞吐，不是单条录音的响应时间，也不是在笔记本上的成绩。做会议字幕时，除了错误率，再测专名、语言切换以及时间轴能否对上；模型卡注明中日文的时间戳按 token 而非按自然词输出。

来源：[Cohere 发布与评测方法](https://cohere.com/blog/transcribe-2) · [Transcribe 2 模型卡](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) · [Nano 模型卡](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)。

## 04｜Muse Ember 1.1 降价，代码评测仍有取舍

Meta 于 12 月 8 日在 Muse Code 和 Meta Model API 上发布 Ember 1.1，公告称免费期至 12 月 15 日，之后每百万输入、输出 token 分别为 0.07 和 0.35 美元，缓存输入为 0.002 美元，长提示不另加价。Meta 基于单 GPU 实测服务吞吐推算，新版在 256K 上下文的每 token 解码成本约为旧版 48K 的水平；这不是客户账单，也不能用来推断首次响应延迟。

Meta 引用的 Artificial Analysis 评测里，新版在 Terminal-Bench 4.1-AA 为 54.0，高于同表的 Claude Haiku 5.5（33.3）；FrontierCode 2.0.1-AA 则为 29.7，低于 Haiku 的 34.9。若要替换现有编码代理，建议用同一组仓库任务、测试环境和工具权限，比较一次真实修复能否过测试，以及每个通过任务的总费用，而不是只比较 token 单价或挑一个榜单。

来源：[Meta 发布公告、价格和评测口径](https://research.meta.ai/blog/muse-ember-1-1)。

## 每日 GitHub AI 热点

12 月 9 日 09:05（北京时间）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 和「stars today」取自同一页，不是精确滚动 24 小时。核对了仓库说明和代码许可，未安装试跑。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [Basalt](https://github.com/jesdga95/basalt) | 4,602 | +618 | MIT；面向 NVIDIA Blackwell 的本地推理，显存放不下的专家可留在系统内存。硬件和模型都有支持范围，部署前查型号及构建选项，不能把实测速度套给其他卡。 |
| [OpenUI](https://github.com/thesysdev/openui) | 21,552 | +1,187 | MIT；用紧凑格式让模型流式生成界面，维护 React、Vue、SwiftUI 等运行时。对用户开放前，先验证未知组件和不完整输出如何降级。 |
| [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 82,395 | +219 | MIT；带练习的 AI 工程课程，从向量、梯度到模型部署。它是自学材料，不是生产模板；实际依赖和外部素材的许可需分开核对。 |
| [Magnitude](https://github.com/magnitudedev/magnitude) | 13,100 | +1,409 | Apache-2.0；延续昨日观察。支持把混合专家模型分布到显存、内存和 SSD。若在拿它和 Basalt 比选型，应固定模型和量化格式，分别测首 token 延迟与持续输出速度。 |

## 还需要观察

转写部署值得用一批真实中英混说录音比较大版与 Nano，并分别记录漏字、专名错字和字幕时间偏差。长上下文 API 则应把预填充、首 token 延迟、完整任务成本分开记录；这样才能判断改用新模型是否真省钱。
