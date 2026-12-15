# AI 前沿札记

> 更新日期：2026-12-15（Asia/Shanghai） · 第 054 期
>
> 信息范围：12 月 14 日 09:00 至 12 月 15 日 09:00（北京时间）。查阅日期：2026-12-15。

## 本期速览

- **DeepSeek 同一 API 换到新版 Flash，价格不变。** 已接入 `deepseek-flash` 的应用不用换模型 ID；本地部署也能下载 MIT 权重，但不等于轻量部署。
- **Gemini 把收件箱提醒做进个人助手。** 它能在同一对话给出日程和邮件摘要；全新 Agent 首批只向四个国家符合条件的用户免费开放。
- **Seed3D 可以只重做一个部件，再原位装回。** 对商品建模和仿真制作者，这比单纯提高贴图分辨率更省返工。即梦可用，火山引擎 API 尚未在本次公告中上线。

## 01｜DeepSeek 更新 Flash：不用换接口，但生产任务值得重测

DeepSeek 12 月 14 日发布 **V4.1-Flash-1214**，网页、App 和 API 均切到新版。API 调用方式和价格不变，继续用 `deepseek-flash`。对已经接入的团队，这也是一次无需改配置就会发生的行为变化：平均延迟不一定能代表长任务，重跑几项日常工作流时，最好分别比较完成率和等待最久的那批任务。

官方模型卡里，**Terminal-Bench 4.1 从上一版的 39.2 升至 61.1**；新版编码代理的评测使用 Claude Code 作为运行框架。项目方将部分提速归因于并行调用工具、减少串行等待，且称总输出长度与上一版接近。这是厂商的基准结果，不是独立复测，也不能当作其他框架或所有请求都以同样比例提速的依据。

模型仓库与权重按 **MIT** 发布。按仓库文件清单，权重文件合计约 **510 GB**（十进制），这是下载体积，不是推理所需显存；不要把 API 名称里的 Flash 理解成能直接在普通笔记本运行。

来源：[DeepSeek API 更新公告](https://api-docs.deepseek.com/updates/#deepseek-v41-flash-1214-update) · [官方模型卡与对照评测](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) · [权重文件清单](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/tree/main)。

## 02｜Gemini 个人助手：从等你提问，走到主动提醒

Google 12 月 14 日宣布推出面向个人的新 **Gemini Agent**。它把聊天、计划和后台任务放在一个持续对话里；连接用户所选的 Google 应用后，可以把收件箱要事、日程冲突和优先事项汇成晨间摘要，发现紧急来信时也可主动提醒。值得关注的不是又能起草一封邮件，而是你**不用先知道该去找哪封邮件**。Google 说发送消息、完成购买等重要动作仍有确认环节，不能理解为授权一次后可任意代发或购买。

全新 Agent 从美国、加拿大、澳大利亚和韩国向符合条件的用户免费分批推出，覆盖移动端、网页和桌面端，入口是 **Agent** 标签。另有一项独立更新：Android 和 iOS 的 **Gemini Live** 在原本支持 Live 的地区以 70 多种语言陆续增加语音交办、共享屏幕或相机等能力。Live 的推广范围**不等于**个人 Agent 已在同一范围开放。这也不同于 12 月 9 日宣布的企业 Workspace 接入。

来源：[Google 发布公告：个人 Agent、权限及地区](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) · [企业 Workspace 上次公告](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)（用于区分）。

## 03｜Seed3D 3.0：局部可修，不必整件重做

字节跳动 Seed 于 12 月 14 日发布 **Seed3D 3.0**。从单张参考图拓展到 **1–6 张多视角图**；几何有五档，最高 4K，纹理提供 4K 或 8K。上一代已有先拆分再补全，这次新增**选定部件精修**：例如只调整一个机械外壳，其他部件的几何保留；被修改部件保留其相对坐标，可以放回原位。三维建模师能因此把返工限制在局部，不需要赌整件重生后其他细节还对不对。

官方仿真演示不是模型直接交付物理参数：生成之后，还需校准尺寸，再添加质量、摩擦、碰撞体和关节。高分辨率不等于网格适合实时游戏，官方也承认规整低面数网格还要改进。现在可在即梦网页版试用；火山引擎 API 是后续安排，本次公告未给上线时间或价格。

来源：[Seed 官方技术说明、对照与仿真例子](https://seed.bytedance.com/zh/blog/introducing-seed3d-3-0-finer-detail-more-control) · [项目演示](https://seed.bytedance.com/zh/seed3d_3_0)。

## 每日 GitHub AI 热点

12 月 15 日 **09:01（北京时间）**采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)；累计 star 与「stars today」取自同一屏，后者不等于精确滚动 24 小时。下列是有实际用途或实质变化的上榜项目，不是采用或安全背书。

| 项目 | 累计 star | 日榜增星 | 用途、版本与边界 |
| --- | ---: | ---: | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | 104,208 | +1,514 | **[Apache-2.0](https://github.com/heygen-com/hyperframes/blob/main/LICENSE)**。把 HTML、CSS 和媒体渲染成 MP4，适合用脚本反复出字幕片、图解或相同模板的视频。本地 CLI 要 Node.js 22.19+ 和 FFmpeg；12 月 14 日的 [v0.10.44](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.44) 修复预览无响应时可能卡住渲染的问题。开源渲染器的许可不覆盖第三方素材。 |
| [Context Mode](https://github.com/mksglu/context-mode) | 40,326 | +1,527 | 日榜增星从第 051 期采样的 +468 升到本期 +1,527，是本期回访依据，而不是同一 24 小时窗口。对长工具输出做本地 SQLite 索引、按需取回；[v2.2.20](https://github.com/mksglu/context-mode/releases/tag/v2.2.20) 调整旧项目清理，按文件活动时间保留仍在用的存储。[Elastic License 2.0](https://github.com/mksglu/context-mode/blob/main/LICENSE) 限制对外提供托管服务；本地插件与托管服务需分别评估。 |

[上一期：2026-12-14 · 第 053 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-14.md)
