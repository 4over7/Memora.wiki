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

### 新增 — 核心功能
- **Continue V2**：跨工具工作区创建——git clone + MEMORA_CONTEXT.md，包含完整对话历史、git log 和项目文件
- **Drift Awareness**：Blackboard 中的计划与实际工作对比面板，带用户裁决按钮
- **Context-Linked Commits**：Hook 检测 AI session 期间的 commit 并关联到对话
- **新手引导**：6 步交互式引导，带聚光灯覆盖层
- **国际化**：英文 + 中文语言支持
- **自动 Git 保护**：每次同步时自动提交 ~/.memora/ 数据
- 设置：Hook 重装按钮

### 改进
- Blackboard 视图切换：Insights | vs Plan
- 前进/后退 commit 导航按钮
- 搜索：关键词高亮、摘要片段、结果计数
- Session 时间线：右键 commit 可 Recall/Branch
- Branch 对话框：Clone 模式添加浏览按钮
- Drift 读取策略文件全文；Continue 上下文扩展到 50 commits + 10 sessions
- 响应式 Blackboard 卡片，fullSizeContentView 标题栏

### 修复
- 通知自动消失竞态条件
- 启动时清理残留请求文件
- AXObserver 即时窗口切换检测
- commit-link 处理移到 git sync 之后（防止关联丢失）
- Drift 裁决取消正确持久化到 DB
- 分支过滤器显示空状态而非静默回退
- 从 Git 保护中排除 *.db（之前导致磁盘膨胀）
- flutter analyze 0 issues, flutter test 52/52 pass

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
