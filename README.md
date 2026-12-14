# DeepInfer DAS

DeepInfer DAS 是 HYGON-AI 面向海光 HCU 生态维护的 DeepInfer 推理框架源码仓库，为 DeepSeek-V4.1-Flash 的框架适配与应用集成提供统一的源码基线。

在海光 HCU 上集成 DeepInfer 时，本仓库提供模型加载、推理引擎和模型执行代码，需与以下两个仓库按同一上游基线配套使用：

- [adapter-das](https://github.com/HYGON-AI/adapter-das)：负责对接海光设备、算子库、原生扩展与运行时接口；
- [deepinfer-plugin-das](https://github.com/HYGON-AI/deepinfer-plugin-das)：提供 Channel-FP8 量化模型插件、部署配置与推理示例。

当前源码基线为 DeepSeek-AI/DeepInfer 的 `main` 分支提交 [`5393484`](https://github.com/deepseek-ai/DeepInfer/commit/5393484725695547dbe5e84f28688ea5b11ea762)，沿用上游的 [Apache-2.0](LICENSE)。

Modified by Hygon Information Technology Co., Ltd.
