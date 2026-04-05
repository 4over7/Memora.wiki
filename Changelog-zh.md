# 更新日志

## [0.2.22] — 2026-04-06

### 新增 — Beacon（AI 编程的灵动岛）
- 菜单栏上方的浮动面板，像素螃蟹吉祥物
- 授权双通道：Beacon 和终端同时显示 Allow/Deny
- 按键转发 `CGEvent.postToPid()` — 不切换焦点
- 可配置的权限规则（按来源+工具）
- 凹弧形状 — 面板从屏幕边缘"生长"
- 上下文感知状态机（收缩/展开/通知）
- 点击展开态 → 在 Memora 中打开项目

### 修复
- 通知自动消失竞态条件
- 启动时清理残留请求文件
- AXObserver 即时窗口切换检测

## [0.1.5] — 2026-04-01

### 新增
- **Continue V2**：跨工具工作区创建——git clone + MEMORA_CONTEXT.md，包含完整对话历史、git log 和项目文件
- **Drift Awareness**：Blackboard 中的计划与实际工作对比面板，带用户裁决按钮（OK / 回头再看 / 采纳）
- **Context-Linked Commits**：Hook 检测 AI session 期间的 commit 并将其与对话关联；关联的 commit 显示 💬 图标
- **新手引导**：6 步交互式引导，带聚光灯覆盖层，可通过 ? 按钮重新播放
- **国际化**：英文 + 中文语言支持，可在设置中切换
- **滚动条 commit 标记**：橙色迷你地图显示 Git commit 位置
- **自动 Git 保护**：每次同步时自动提交 ~/.memora/ 数据
- **美观的 DMG 安装器**：拖拽到 Applications 的布局

### 修复
- 滚动条标记使用估算的像素高度以实现准确定位
- 版本显示完整 Git hash
- Clone 模式添加浏览按钮用于文件夹选择
- 上下文菜单项添加副标题描述
- 从 Git 保护中排除 *.db（之前导致磁盘膨胀）

## [0.1.2] — 2026-03-31

### 新增
- 双轨时间线（对话 + Git commit）
- Blackboard（AI 驱动的项目分析）
- History Branching（Worktree 和 Clone 模式）
- 消息级 Continue（导出为 Markdown）
- 六层知识模型（L1-L6）
- 多提供商 LLM 支持（12+ 提供商）
- 跨对话和 commit 的全文搜索
- 代码签名 + DMG 打包

## [0.1.0] — 2026-03-29

### 新增
- 首次发布
- Flutter + Rust 架构
- Hook 驱动的对话捕获
- Claude Code、Codex、OpenCode、Cursor 支持
