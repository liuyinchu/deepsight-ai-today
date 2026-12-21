# AI 前沿札记

> 更新日期：2026-12-21（Asia/Shanghai） · 第 060 期
>
> 信息范围：12 月 20 日 09:00 至 12 月 21 日 09:00（北京时间）；较早的发布单独标注。来源于 12 月 21 日核对。

## 本期速览

- **MIT 的 CAD 与机器人案例库开始显式标注争议结果。** 这次新增 12 个案例，共 1,124 个。做工程选型时，可以先筛有代码的案例，把有演示和能复现分开。
- **INTELLECT-4 把两种精度的公开权重互相链接。** 想自建长任务模型，可以选 MXFP8 或 BF16；每步激活 130 亿参数，并不意味着只需装 130 亿参数。
- **72 小时回看｜Seedance 2.6 在 BytePlus 可调用。** 从 2.5 迁移要留意：30 秒和 4K 并非首次新增，480p 和草稿模式反而不再可用。

## 01｜MIT 更新 CAD 与机器人案例库：可编辑模型、公开演示、真机验证是三件事

MIT CSAIL 的计算设计与制造组在北京时间 12 月 20 日 13:36 更新公开综述：新增 12 个案例，目录由 1,112 个增至 1,124 个，关联公开帖子由 2,557 条增至 2,602 条。这次更有价值的改动是为 4 个曾被公开质疑的结果加标记，并在案例查看器给出争议细节。它是可继续追溯的证据目录，不是 1,124 次独立复现。

对做机械设计或实验装置的人，案例库适合找能下载的模型和复现起点，不适合直接替代验收。作者在综述中区分了可编辑的 CAD 草图与经过公差、可制造性验证的零件，也区分了离线生成控制器与在真机上实时选动作。看到不错的演示，下一步应查有没有原始模型、尺寸约束、运行环境和失败记录。四项争议有标记，不代表其余案例都通过了这些检查。

来源：[12 月 20 日修订记录](https://github.com/MIT-CDFG/Survey-AI-for-3D-modeling-Robotics/commit/e340f83d1496fd19b4426bdd4ec6fe81d537ee7d) · [MIT 在线案例库与综述](https://mit-cdfg.github.io/Survey-AI-for-3D-modeling-Robotics/)。

## 02｜INTELLECT-4 公开两种精度：适不适合长任务，要把模型和运行框架一起看

Prime Intellect 的公告标注 12 月 18 日。两种权重在 Hugging Face 的公开提交可追溯至北京时间 12 月 19 日 11:58；12 月 20 日 03:03，模型卡更新了 BF16 与 MXFP8 的互链。本期补记这次发布。模型从 DeepSeek-V4-Flash 基座继续训练，总参数 2,840 亿、每步激活约 130 亿，标称上下文为 100 万 token。发布方的运行框架可在长任务中持续使用同一 Python 环境，也会压缩上下文继续执行。想自建的人现在能下载 MIT 许可的权重，但激活参数决定的并不是权重驻留量；官方 vLLM 示例用四路张量并行，也不是最低显存承诺。

发布方的表格显示，和同一基座出发的 DeepSeek-V4-Flash-0731 相比，INTELLECT-4 的 DeepSWE 1.1 是 58.0 对 54.4，但 Terminal-Bench 2.1 是 81.0 对 82.7。各模型使用的运行框架不尽相同，表格还取作者公布值与自测值中的较高者。因此，这些数字可用来选试跑任务，不能隔离出权重本身的提升。若要比较自建成本，更值得用固定的工作流记录完成率、总 token 数和机器占用，而非只比较激活参数。

来源：[Prime Intellect 发布与对照表](https://www.primeintellect.ai/blog/intellect-4) · [MXFP8 模型卡修订](https://huggingface.co/PrimeIntellect/INTELLECT-4/commit/443d0b7be99c37a3fd7a7bbdce1fb29ccb8c3a57) · [BF16 权重](https://huggingface.co/PrimeIntellect/INTELLECT-4-BF16)。

## 03｜72 小时回看｜Seedance 2.6：从 2.5 换模型前，先检查 480p 草稿流程

按 12 月 19 日更新的 BytePlus ModelArk 文档，字节跳动的 Dreamina-Seedance-2.6 标准版已经开放在线试用和 API，模型 ID 为 `dreamina-seedance-2-6-261215`；2.6 Flash 仍标注为即将开放。这里说的是 BytePlus 的服务状态，并不等于所有渠道的套餐、价格和可用性一致。

官方对照表显示，2.5 和 2.6 都可单次生成 4–30 秒，两者都支持 4K；不要把这些当成 2.6 独有升级。更容易影响现有流程的是：2.6 最低为 720p，不支持 2.5 的 480p 草稿模式；两代 1080p 和 4K 都使用 10-bit HEVC。用 480p 先排镜头、再按草稿任务 ID 出成片的脚本，不能只换模型名；对旧浏览器或交付系统，也应先核查已有的 HEVC 播放链路。官方称 2.6 改进了快速运动和指令跟随，本期未实测这些质量变化。

来源：[BytePlus 发布列表](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/model-release-announcement) · [2.6 与 2.5 官方教程和规格](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6)。

## 每日 GitHub AI 热点

12 月 21 日约 09:01（北京时间）采样 [GitHub Trending 日榜](https://github.com/trending?since=daily)，对照第 053–059 期。以下为页面累计 star 和「stars today」，不是滚动 24 小时，也不代表采用率。本期未运行这些工具。

| 仓库 | 累计 star | 日榜增星 | 适用人群与限制 |
| --- | ---: | ---: | --- |
| [AG-UI](https://github.com/ag-ui-protocol/ag-ui) | 23,347 | +57 | [MIT](https://github.com/ag-ui-protocol/ag-ui/blob/main/LICENSE)。北京时间 12 月 21 日 07:47 [发布](https://github.com/ag-ui-protocol/ag-ui/releases/tag/release/2026-12-20) 的 TypeScript LangGraph 适配器 0.0.50 会明确报告已确认的取消；未确认停止且输出尚未收尾的断流则报错。前端不能再把每次 `RUN_FINISHED` 都当成功，应检查取消结果字段。 |
| [Knolo](https://github.com/HiveForensics-AI/knolo-core) | 821 | +327 | [Apache-2.0](https://github.com/HiveForensics-AI/knolo-core/blob/main/LICENSE)。把知识库打包成可固定版本、可在另一台机器挂载的文件，适合需要核对代理用了哪份资料的团队。项目的 [Cortex 文档](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/cortex/README.md) 区分证据检索的可追溯记录与结论正确性；它不代跑模型，也不替人判断来源。 |
| [DwarfStar / ds4](https://github.com/antirez/ds4) | 25,047 | +202 | [MIT 代码](https://github.com/antirez/ds4/blob/main/LICENSE)，模型权重条款另查。72 小时回看：北京时间 12 月 18 日 21:03 的 [主分支提交](https://github.com/antirez/ds4/commit/e87db232f5a69b99e62ae00e659d3d18ff6b69d3) 扩展了 Mistral 5 Nano/Flash 在 Metal、CUDA 与 ROCm 上的推理。与第 058 期讨论的 API 不同，这条是本地运行路径；它不是通用 GGUF 加载器，要用项目配套权重。 |

[上一期：第 059 期](https://github.com/liuyinchu/deepsight-ai-today/blob/main/archive/2026-12-20.md)
