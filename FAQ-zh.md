# 常见问题

## 通用问题

### 我的数据会上传到任何地方吗？
不会。Memora 100% 本地运行。所有数据都保留在你的机器上 `~/.memora/`。没有云同步、遥测或分析。

### Memora 需要联网吗？
仅 Blackboard 功能需要（它会调用 LLM API）。所有其他功能完全离线工作。

### 如果我删除了 `~/.memora/` 会怎样？
Memora 会在下次启动时重新创建目录，并重新导入 AI 工具中可用的历史记录。但如果工具已经清理了自己的数据，hook 事件日志和部分对话历史可能会丢失。

### 我可以使用未列出的工具吗？
暂时不行。对更多工具的支持（Windsurf、Aider 等）已在计划中。

### 你们会支持 CodeBuddy、Trae、Qoder 或其他轻量级 AI 编辑器吗？

目前没有计划。Memora 是为使用重量级 AI 编程代理（Claude Code、Codex、Cursor、OpenCode）的开发者设计的——这些工具会产生长对话、复杂的决策链和丰富的上下文，丢失这些内容代价很高。

轻量级 AI 编辑器（代码补全、快速问答）不会产生需要跨 session 记忆管理的深度上下文。如果这些工具发展成完整的 Agent 体验，我们会重新考虑。

## 故障排除

### Memora 显示 "Waiting for first dialogue to be captured"
- 检查 hook 是否已安装：查看你的工具配置中的 hook 条目
- 尝试与你的 AI 工具进行一次对话，然后等待 15 秒自动同步
- 点击 Memora 标题栏中的刷新按钮

### macOS 提示 "Memora 无法打开，因为它来自身份不明的开发者"
右键点击应用 → 打开 → 打开。只需操作一次。我们正在进行 Apple 公证以消除此警告。

### 应用占用了太多磁盘空间
检查 `~/.memora/.git/` 的大小。如果异常大，运行：
```bash
rm -rf ~/.memora/.git
```
Memora 会在下次同步时重新创建一个干净的 Git 仓库。

### Blackboard 显示 "Configure LLM API key in Settings first"
前往设置 → LLM 提供商 → 添加，配置至少一个 API 密钥。

## 数据与隐私

### 我可以备份 Memora 数据吗？
可以。将 `~/.memora/` 复制到你的备份位置。`raw/` 目录包含原始对话记录（最有价值）。`memora.db` 是缓存，可以重建。

### 我可以将 `~/.memora/` 移到其他位置吗？
目前不行。数据目录硬编码为 `~/.memora/`。

### Memora 会修改我的项目文件吗？
仅当你显式使用 Continue V2（创建新目录）或 History Branching（创建新分支）时。Memora 永远不会修改你现有的项目代码。
