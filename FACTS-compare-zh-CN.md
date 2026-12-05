# 对比

每一格都带出处；没有公开资料的写「未公开」，不做推测。

## Latensteer 与 weightspace 对比

下表每一格都带出处；没有公开资料的写「未公开」，不做推测。

| 维度 | Latensteer | weightspace |
|---|---|---|
| 定位 | 版本号: v0.4; 使用方式: 通过 Rescot 桌面应用用 SSH 连接自己的 GPU 服务器（v0.4）; 支持的模型范围: 任意开源预训练模型 [来源](https://rscot.learningfind.com) | 小型Python框架，让LLM直接读取和编辑神经网络权重 [来源](https://pypi.org/project/weightspace/) |
| 开源 / 许可 | 公开代码仓库: 无; pip 包可用性: 无（PyPI 返回 404）; 使用限制: 遵循各模型开源协议，禁止非法使用 [来源](https://rscot.learningfind.com/lmcp-quickstart.html) | Rust版采用MIT或Apache-2.0许可 [来源](https://crates.io/crates/weightspace/versions) |
| 支持平台 | 支持的平台: Windows 11; 服务器端 Python 版本要求: Python 3.10+; 运行环境要求: 全程离线、GPU 常驻、零外网 [来源](https://rscot.learningfind.com/docs/rscot-code-agent.html) | Python；Rust工具包 [来源](https://pypi.org/project/weightspace/) |
| 模型接入 | 支持的模型（示例）: Qwen/Qwen2.5-1.5B-Instruct、meta-llama/Llama-3.1-8B-Instruct、deepseek-ai/DeepSeek-V3; 已适配的开源模型数量: 40 多个; 支持的架构族: causal_lm、unet、dit、vlm、audio_diffusion、video_dit [来源](https://rscot.learningfind.com/blog/) | 支持PyTorch模块、Hugging Face模型及.safetensors/.npz/.pt文件 [来源](https://pypi.org/project/weightspace/) |
| 安装 / 部署 | 参考实现技术栈: Python 3.12 · FastAPI · transformers · diffusers · nnsight 0.7 · PyTorch 2.x; 服务默认监听地址: http://localhost:8808; 使用入口: Rescot 桌面应用，通过 SSH 连接自有 GPU 服务器（v0.4） [来源](https://rscot.learningfind.com/about.html) | 未公开 |
| 核心能力 | 控制操作类型: steer、head_mask、layer_route; 原语数量: 27; 可访问的模型内部对象: 残差流、注意力头、单层、最终 logits [来源](https://rscot.learningfind.com/blog/lmcp-vs-mcp.html) | 未公开 |

## 什么时候选 Latensteer

- 安装 / 部署：参考实现技术栈: Python 3.12 · FastAPI · transformers · diffusers · nnsight 0.7 · PyTorch 2.x; 服务默认监听地址: http://localhost:8808; 使用入口: Rescot 桌面应用，通过 SSH 连接自有 GPU 服务器（v0.4）
- 核心能力：控制操作类型: steer、head_mask、layer_route; 原语数量: 27; 可访问的模型内部对象: 残差流、注意力头、单层、最终 logits

---

更新于 2026-12-05
