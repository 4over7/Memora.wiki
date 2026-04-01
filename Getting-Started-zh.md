# 快速开始

## 系统要求

- macOS（Apple Silicon / M1+）
- 已安装一个或多个支持的 AI 编程工具

## 安装

1. 从 [Releases](https://github.com/4over7/Memora/releases) 下载最新的 DMG 文件
2. 打开 DMG
3. 将 **Memora** 拖入 **Applications**（应用程序）文件夹
4. 启动 Memora

## 首次启动

### Hook 安装

首次启动时，Memora 会检测已安装的 AI 工具，并请求安装 hook：

- **Claude Code**：在 `~/.claude/settings.json` 中添加 shell 命令 hook
- **Codex CLI**：在 `~/.codex/hooks.json` 中添加 hook
- **OpenCode**：安装 TypeScript 插件

这些 hook 会在你的编程会话期间在后台运行，将对话记录捕获到 `~/.memora/raw/`。

> 你可以跳过 hook 安装，稍后再添加，但在安装 hook 之前 Memora 不会捕获新的对话。

### 交互式引导

一个 6 步引导教程会介绍主要界面区域。你可以随时点击右上角的 **?** 按钮重新播放。

### 数据位置

所有 Memora 数据都存储在本地 `~/.memora/`：

```
~/.memora/
├── events.jsonl    # Hook 事件日志
├── raw/            # 原始对话记录
│   ├── claude-code/
│   ├── codex/
│   └── ...
├── memora.db       # SQLite 索引（删除后可从 raw/ 重建）
└── .git/           # 自动版本化备份
```

## 自动同步

Memora 每 15 秒同步一次：
1. 读取新的 hook 事件
2. 导入对话记录
3. 从所有项目同步 Git commit
4. 将数据变更自动提交到 `~/.memora/.git/`
