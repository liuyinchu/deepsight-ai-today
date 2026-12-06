# AI 前沿札记

> 更新日期：2026-12-05（Asia/Shanghai） · 第 044 期
>
> 信息范围：12 月 4 日至 12 月 5 日早间，补看 12 月 3 日的两项发布与评测。查阅日期：2026-12-05。

## 本期关注：模型能装下、跑得快，和任务做得对，是三回事

Qwen4 开放权重，让百万 token 上下文有了可核对的部署方案；但缓存大小不等于整套显存开销。MiniMax M4 的数据分析实测也提醒：两代模型总分相同，不代表新模型不会在旧模型已经做对的任务上退步。

## 01｜Qwen4 开放权重：百万 token 的 8 GiB，只算缓存

通义团队 12 月 4 日发布采用 Apache-2.0 许可的 **Qwen4-35B-A3B** 权重，支持文字、图片和视频输入，原生上下文 **1,048,576 token**。模型卡列出主干 **350 亿参数、约 30 亿激活**，另加 **200 亿参数的 n-gram 嵌入表**与 **20 亿参数的多 token 预测模块**。激活规模影响每步计算，不能拿来估算全部权重的存储。

vLLM 的适配报告把部署开销拆开了：40 层中，30 层保存固定大小的状态，10 层稀疏注意力才保留 KV 缓存。它报告百万 token 下的 **NVFP4 KV 缓存约 8 GiB**；FP8 检查点仍包括约 **39.7 GB 的模型文件**和 **20.5 GB 的嵌入表**，后者放在锁页主机内存，三者不是一个口径。另一组 B300 测试使用 SPEED-Bench 提示，单请求 **514 输出 token/s**，四并发时每请求 **336 token/s**；它没有证明读满百万 token 后还能达到这一速度。

自部署要分开量首 token 等待、长文档找证据的正确率、不同并发下的生成速度，以及 CPU 内存和显存峰值。**能装下百万 token** 是容量指标，不是长文档分析质量。本期未安装或复测。

来源：[Qwen 发布记录](https://github.com/QwenLM/Qwen4) · [模型卡与权重](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [vLLM 12 月 4 日适配与测试](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)。

## 02｜MiniMax M4：答题时间缩短，总分一样，但错题换了

Plotly 12 月 3 日公布用 OpenRouter 做的数据分析测试：M4 和 M3.1 Flash 都通过 **41/43** 道题；每题耗时中位数由 **185 秒降至 50 秒**，实际整轮费用由 **4.09 美元降至 3.52 美元**。M4 在普通分析和数据质量题各多过一道，却在 **5 道隐藏模式题中错了两道**，旧模型这类题全过。对已有工作流而言，换模型前应该把这类低频但关键的题单列为回归测试。

这是合成风电数据、未公开题集及每模型一轮的结果，不代表生产任务。M4 本次约 **96% 输入 token 命中缓存**，所以单轮账单也不能按比例套到频繁变动的输入上。这里核对的是 API 测试；API 可调用与能下载检查点是两件事，不以本次跑分判定权重状态。

来源：[Plotly 12 月 3 日逐项测试与费用](https://plotly.com/blog/minimax-m4-plotly-data-analytics-bench/) · [MiniMax API 计价](https://platform.minimax.io/docs/pricing/overview)。

## 03｜Claude-Mem 17.2.4：搜得到旧记忆，不等于每次聊天都注入旧记忆

项目于 **12 月 4 日 19:34 UTC** 发布 GitHub 标签 **17.2.4**。对照 17.2.3，**#6759** 让按类型且按相关性排序的检索不再默认从 Chroma 排除 **90 天以前**的观察；显式日期过滤、按日期排序和自动上下文注入未按这项改动一起改。**#6769** 则是另一条路径：重建重放前检查已存在的 Chroma ID，与上期的新导入待索引修复不同。

作者的 LoCoMo 分组评测显示，只依赖较旧证据的题，前 10 条找到证据的比例由 **2.4% 到 55.7%**；只依赖近期证据的题则由 **67.8% 到 63.5%**。旧资料更容易被召回，不等于每类查询都更好。发稿核对时，默认自动更新清单仍指 **17.2.3**；GitHub 有新标签，不证明 npm 或已安装客户端已经升级。本期未复跑检索评测。

来源：[17.2.4 发行页](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.4) · [标签对照](https://github.com/thedotmack/claude-mem/compare/v17.2.3...v17.2.4) · [#6759 分组数据](https://github.com/thedotmack/claude-mem/pull/6759) · [#6769](https://github.com/thedotmack/claude-mem/pull/6769) · [默认自动更新清单](https://raw.githubusercontent.com/thedotmack/claude-mem/main/releases/promoted-release.json)。

## 04｜Molmo 3 会估计图像中的点深度，不等于获得测量级几何

Ai2 12 月 3 日发布 **4B、8B** 视觉语言模型 Molmo 3，和上期面向浏览器操作的 MolmoWeb 2 不是同一项目。作者的 Depth-Eval 在 **17 套数据**上计算点深度估计落入参考值 **1.25 倍容差**的比例再取平均：8B 得 **83.0**，Gemini 4 Argon 得 **62.0**；同表的 4B 为 **83.6**。这种容差相当于接受参考深度的约 **80%–125%**，不是测量仪器的误差精度，亦不衡量整幅图的三维重建。

模型权重标注 Apache-2.0；模型卡另指出，部分第三方训练数据有学术或非商业条件，不应把权重许可当作数据许可。对图像辅助标注，这类点级结果值得试；对 CAD 尺寸或实验量测，需要用有标定和真值的样本单独验证。

来源：[Ai2 发布与指标说明](https://allenai.org/blog/molmo3) · [8B 模型卡与许可](https://huggingface.co/allenai/Molmo3-8B)。

## 每日 GitHub AI 热点

12 月 5 日 **08:59（北京时间）**读取 [GitHub Trending 日榜](https://github.com/trending?since=daily)。累计 star 和「stars today」来自同一快照；日榜不是精确滚动 24 小时。以下核对了仓库说明与许可，未安装试跑。

| 项目 | 累计 star | 日榜增星 | 用途、许可与边界 |
| --- | ---: | ---: | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 339,539 | +694 | MIT 的工程流程技能集合，包含工单分诊、方案拆解等，可按团队标签配置。技能是工作说明，不是执行权限；先审阅再接入有写权限的工具。 |
| [OpenWorker](https://github.com/andrewyng/openworker) | 20,413 | +297 | MIT；桌面代理仍处公开 Beta，可自带模型或接 Ollama，部分命令可配置沙箱。运行在本机不代表所有凭证、调用和数据都留在本机。 |
| [OpenUI](https://github.com/thesysdev/openui) | 17,191 | +231 | MIT；为生成式界面定义结构化流式语言与 React、Vue 等渲染接入。先限制可用组件和涉及写入的动作，不把结构化输出当权限检查。 |
| [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 60,601 | +158 | Apache-2.0；为编程代理提供 Chrome 调试接口，适合性能排查。默认工具使用统计与 Chrome 本体设置独立；仅连接允许工具读取的浏览器实例。 |

## 还需要观察

比起再跑一遍总榜，更有用的是做三笔对照：用真实长文档重测 Qwen4 的首 token 延迟与证据定位，用低缓存任务复测 M4 的实际成本，以及给记忆检索各留一组近期和远期问题，确认提升没有集中在单一分组。
