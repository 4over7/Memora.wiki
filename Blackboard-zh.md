# Blackboard

AI 驱动的项目分析面板。

## 展示内容

Blackboard 使用 LLM 基于你的对话历史和 Git commit 生成结构化的项目分析：

- **摘要**：一段话的项目状态概述
- **成果**：近期完成的工作（来自 Git commit）
- **讨论**：正在讨论的活跃话题（来自对话）
- **未落地的想法**：提到但尚未实现的想法

## 使用方法

1. 在任意项目上点击 **Blackboard**
2. 等待 LLM 分析（需要在设置中配置 API 密钥）
3. 结果会被缓存——有新数据可用时会显示横幅提示

## LLM 配置

Blackboard 需要 LLM API 密钥。前往 **设置 → LLM 提供商** 添加。

支持的提供商：Anthropic (Claude)、OpenAI、DeepSeek、Groq、DashScope、Zhipu、Moonshot、MiniMax、Volcengine、Ollama（本地），或任何 OpenAI 兼容的 API。
