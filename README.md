# DeepInfer DAS

DeepInfer DAS 保存面向海光 DCU 部署的 DeepInfer 框架源码基线。使用配套 adapter 和模型插件，即可在原版 DeepInfer 上运行 DeepSeek-V4.1-Flash-Channel-FP8，无需修改框架代码。

| 组件 | 职责 |
| --- | --- |
| DeepInfer DAS | 提供固定版本的推理框架源码 |
| [adapter-das](https://github.com/HYGON-AI/adapter-das) | 适配设备、算子库和运行时接口 |
| [deepinfer-plugin-das](https://github.com/HYGON-AI/deepinfer-plugin-das) | 加载 Channel-FP8 权重，提供模型执行策略和启动示例 |

## 版本基线

当前框架基线为 DeepSeek-AI/DeepInfer 的 `a679bb86ce36e883a98a97733492b686e5b9a08e`。[上游提交](https://github.com/deepseek-ai/DeepInfer/commit/a679bb86ce36e883a98a97733492b686e5b9a08e)

跨节点部署需要 adapter 的外部 worker 支持。已验证组合使用基于 `release/sglang_v0.5.22` 的适配提交。[adapter 适配](https://github.com/HYGON-AI/adapter-das/pull/171) · [跨节点启动参数](https://github.com/HYGON-AI/deepinfer-plugin-das/blob/main/docs/installation.md#双机启动)

### HCU 运行环境

- 使用配套镜像里的 HCU DeepEP。跨节点启动依赖 adapter 固定的 DeepEP 构建，源码树中的 `vendor/DeepEP` 用于上游构建流程。
- 使用为 `774ce244` 构建的 HCU 原生扩展。需要重建时，从 `774ce244` 的干净 checkout 运行 adapter 的构建脚本。[构建脚本](https://github.com/maxiaobetter/adapter-das-fork/blob/c12108f43f3504dd62f380a6d567482dc70b4142/tools/build_deepinfer_extension.py)
- `DEEPINFER_*` 布尔配置使用 `0` / `1` 或 `false` / `true`。

## 快速开始

在配套镜像中使用本仓作为 DeepInfer 源码目录。准备已安装 adapter 的环境、匹配的原生扩展和 DeepSeek-V4.1-Flash-Channel-FP8 模型权重。[安装与镜像要求](https://github.com/HYGON-AI/deepinfer-plugin-das/blob/main/docs/installation.md)

从本仓根目录执行，替换模型路径后运行 Base 示例。

```bash
export PYTHONPATH="$(pwd)${PYTHONPATH:+:$PYTHONPATH}"
git clone https://github.com/HYGON-AI/deepinfer-plugin-das.git
cd deepinfer-plugin-das
python3 -m pip install -e . --no-deps

./examples/deepinfer/deepseek-v4.1-flash-channel-fp8/cp8-ep8/deepinfer-deepseek-v4.1-flash-channel-fp8-cp8-ep8-base.sh \
  --model-path /path/to/DeepSeek-V4.1-Flash-Channel-FP8 \
  --prompt "The capital of France is"
```

## 已验证功能

`a679bb8` 已在配套 adapter、模型插件和 HCU 运行环境下跑通以下功能。

- **Base** 完成真实文本生成。
- **DSpark** 完成真实文本生成，实际执行了草稿重放和验证。
- **DSpark + EPLB** 主模型和草稿模型均完成专家重排，重排后继续完成了新的生成请求。
- **Vision** 完成单图和双图问答。交换两张图的顺序后，同一问题的答案随第二张图变化。

其他模式的启动方式和图片输入示例见配套插件。[启动示例与 Vision 用法](https://github.com/HYGON-AI/deepinfer-plugin-das#readme)

## 上游文档与许可

上游原生平台的构建步骤、离线推理、评测说明和引用方式见 [DeepInfer 上游 README](https://github.com/deepseek-ai/DeepInfer/blob/a679bb86ce36e883a98a97733492b686e5b9a08e/README.md)。本仓沿用上游的 [Apache License 2.0](LICENSE)。

DeepInfer 由 DeepSeek-AI 开发，最初以 vLLM 为基础，并参考了 SGLang 和 TensorRT-LLM。原始致谢和引用见上游 README。
