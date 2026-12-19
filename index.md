# AI 前沿札记

> 更新日期：2026-12-19（Asia/Shanghai） · 第 058 期
>
> 信息范围：12 月 18 日 09:00 至 12 月 19 日 09:00（北京时间）；另标注两项 72 小时内补记。来源于 12 月 19 日核对。

## 本期速览

- **FastNet 2.0 用小波损失保留窄雨带。** 英国气象局公开了权重和技术报告，便于用同一批历史天气检验；对业务模式的「约 13%」优势还不是同口径结论。
- **Mistral 5 Nano 和 Flash 可试用、可下载。** 两档 API 输入和输出单价相差一倍；如果要自建，显存要按总权重估，不要按活跃参数估。
- **阶跃 Step Plan 已停用 Step 5 Preview。** 受影响的是订阅通道，不是按量 API。对还在用旧模型 ID 的调用，优先换成正式版。

## 01｜FastNet 2.0：模型不能靠把雨带抹平来少扣分

**补记（英国气象局 12 月 17 日发布）。** 天气模型容易把窄雨带和强风梯度预测得过于平滑。FastNet 2.0 把误差按尺度和位置分开衡量，用一个小波损失取代上一版的多项专用损失。它每次向前推 6 小时，在约 **31 公里**的全球网格上给出最长 **10 天**的一条预报，新增总降水、对流降水和垂直速度。英国气象局与图灵研究所已提供权重，尚未把它作为业务模式替换上线。

作者用未参与训练的 2023 年预报做回测，重网格到 **1.5°** 后，高空位势高度等变量比 v1.1 进步较大，**2 米气温反而退步**。报告称与 10 公里业务模式相比，对共同评估的部分变量，均方根误差平均低约 13%；但 FastNet 以 ERA5 为参照，业务模式以自己的分析场为参照。对做复现的人，更有用的比较是统一参照场、网格和预报时效，单独检验强降雨和极值；不能拿平均分证明某地暴雨预警更准，也不能从一条预报读出概率。

来源：[英国气象局发布](https://www.metoffice.gov.uk/blog/2026/preserving-weather-patterns-across-scales-with-fastnet-v2) · [技术报告](https://arxiv.org/abs/2612.26768) · [FastNet 2 权重](https://huggingface.co/MetOffice/FastNet-2)。

## 02｜Mistral 5 开放两档预览：API 便宜多少，自建又要多少资源？

**补记（Mistral 12 月 17 日发布）。** Nano 和 Flash 均在 Mistral API 公开预览，也都提供可下载权重。两款都接受文本和图像输入，官方列出的上下文上限为 **100 万 token**。按未命中缓存的输入和普通输出计，Nano 每百万 token 分别为 **0.105／0.30 美元**，Flash 为 **0.21／0.60 美元**。这只是单价；如果两款生成的 token 数、调用工具次数或返工率不同，完成同一任务的总成本不一定相差一倍。

部署时，Nano 是 **950 亿总参数、67 亿活跃参数**，Flash 是 **4,220 亿总参数、241 亿活跃参数**。混合专家模型不是每个 token 都用全部参数，但活跃量不能当作完整权重的显存需求；还要看量化、分片和长上下文缓存。两款都用 Mistral 5 自定义开放权重许可，并非标准 MIT；经营模型即服务，或组织与关联方连续 12 个月合计营收超过 **10 亿美元**等情形，须另签商用许可。实际接入先区分是使用托管 API 还是下载权重部署。

来源：[Mistral 公开预览说明](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview) · [Nano 权重许可](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md) · [Flash 权重与条款](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)。

## 03｜阶跃 Step 5 Preview：模型 ID 没消失，先看你走哪条通道

阶跃公告确认，**12 月 18 日 12:00（北京时间）**起，订阅制 **Step Plan** 不再接受 `step-5-preview`，推荐在请求的 `model` 字段改用 `step-5`。按量付费 API 暂不受影响。仍能在通用模型目录找到旧 ID，并不代表订阅通道能继续调用；排查失败时先确认请求走的是哪个通道，再验证正式版能否按原流程调用工具、返回结构化结果。不是同一天全平台下线，也不是 12 月 18 日才发布正式版。

来源：[阶跃停服公告](https://platform.stepfun.com/docs/zh/announcements/step-5-preview-retirement) · [Step 5 正式发布](https://www.stepfun.com/news/step-5)。

## 每日 GitHub AI 热点

12 月 19 日 **08:58（北京时间）**采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 与日榜增星取自同一快照；「stars today」不是精确滚动 24 小时，也不是采用量。已对照近七期；未实测下列项目。

| 仓库 | 累计 star | 日榜增星 | 用途与限制 |
| --- | ---: | ---: | --- |
| [Cinetic](https://github.com/Leonxlnx/cinetic) | 4,026 | +677 | **[MIT](https://github.com/Leonxlnx/cinetic/blob/main/LICENSE)**。[v3.0.0](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0) 新增 Studio 技能，可用脚本制作、剪辑和核对短片，并保留可编辑工程。内置本地渲染用 Python 3.10+ 和 FFmpeg；旧 Remotion 项目可继续使用旧技能，音乐和素材另有许可。 |
| [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) | 3,824 | +38 | 代码 **[Apache-2.0](https://github.com/NVIDIA/physicsnemo/blob/main/LICENSE.txt)**。给做流体、结构和天气仿真的团队提供 PyTorch 训练配方。已发布版 [v2.3.0](https://github.com/NVIDIA/physicsnemo/releases/tag/v2.3.0) 已能按不同点数分别处理外流场表面和体积数据；变更来自 11 月，不是今日发版。部分实验配方的默认设置需要一张 80 GB GPU，不能把示例精度或硬件要求推广到所有配方。 |

[上一期：第 057 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-18.md)
