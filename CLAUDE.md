# wiki-engine — Claude + Obsidian Wiki Vault (Enhanced)

基于 [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) 改造，整合了三套工具：

| 组件 | 来源 | 作用 |
|------|------|------|
| **claude-obsidian** | AgriciDaniel | Wiki 数据模型、ingest/query/lint 工作流、hooks 自动化 |
| **obsidian-cli** | kepano/obsidian-skills | Obsidian CLI 搜索/读取/反向链接（需 Obsidian 1.12+） |
| **QMD** | @tobi/qmd | 本地语义搜索引擎，BM25 + 向量搜索 + 重排序 |

## 核心改进：Token 消耗降低 50-60%

| 操作 | 改造前 | 改造后 |
|------|--------|--------|
| 单次查询 | 3,000-5,000 tokens | 1,500-2,000 tokens |
| 搜索策略 | Grep 全量扫描 | hot.md → QMD 语义 → CLI 精查 → 定向读页 |
| Ingest 查重 | 手动 index 检查 | QMD 自动语义查重 |

## 目录结构

```
wiki-engine/
├── .claude/                  # Claude Code 配置
│   ├── hooks.json            # SessionStart + PostToolUse 自动化
│   ├── skills/               # 技能文件
│   │   ├── wiki/             # Wiki 核心操作（原 claude-obsidian）
│   │   ├── wiki-ingest/      # 源文件摄入（已增强 QMD 查重）
│   │   ├── wiki-query/       # 知识查询（已重写搜索策略）
│   │   ├── wiki-lint/        # 健康检查
│   │   ├── obsidian-cli/     # Obsidian CLI 集成（新增）
│   │   ├── obsidian-markdown/ # Markdown 语法标准
│   │   ├── obsidian-bases/   # 页面模板
│   │   ├── json-canvas/      # Canvas 格式（新增）
│   │   ├── defuddle/         # URL 清洗
│   │   ├── canvas/           # 可视化层
│   │   ├── autoresearch/     # 自动研究
│   │   └── save/             # 对话存档
│   └── commands/
│       └── wiki.md           # /wiki 命令入口
├── .mcp.json                 # QMD MCP 服务器配置
├── wiki/                     # 知识库（.gitignore 排除）
│   ├── hot.md                # 热缓存（~500 词，每次会话自动加载）
│   ├── index.md              # 主索引
│   ├── overview.md           # 大局概览
│   ├── log.md                # 操作日志
│   ├── sources/              # 源文件摘要
│   ├── entities/             # 实体页
│   ├── concepts/             # 概念页
│   ├── domains/              # 领域页
│   ├── modules/              # 模块页
│   ├── components/           # 组件页
│   ├── decisions/            # 技术决策页
│   ├── dependencies/         # 依赖页
│   ├── flows/                # 流程页
│   ├── questions/            # 问答页
│   ├── comparisons/          # 对比分析页
│   ├── meta/                 # 元数据页
│   └── sources/              # 源文件摘要
├── .raw/                     # 原始源文件（不可变，.gitignore 排除）
├── _templates/               # Obsidian 模板
├── _attachments/             # 图片和附件
├── CLAUDE.md                 # 本文件
├── WIKI.md                   # Wiki 数据模型参考文档
└── SETUP.md                  # 安装和配置指南
```

## 使用方法

### 1. 初始化知识库
```bash
# 复制到你的代码仓库
cp -r ~/Projects/wiki-engine/.claude /path/to/your/project/
cp ~/Projects/wiki-engine/.mcp.json /path/to/your/project/
cp ~/Projects/wiki-engine/CLAUDE.md /path/to/your/project/

# 在项目中初始化 QMD
cd /path/to/your/project
qmd collection add ./wiki --name wiki
```

### 2. 摄入知识
```
"ingest .raw/architecture-doc.md"
"ingest https://example.com/article"
"batch ingest .raw/*.md"
```

### 3. 查询知识
```
"ECS 架构在我们的项目里怎么用的？"     # 自动走 Standard 模式
"query quick: 渲染管线用的什么方案？"    # Quick 模式
"query deep: 对比我们考虑过的 ECS 方案" # Deep 模式
```

### 4. 维护
```
"lint the wiki"          # 健康检查
"/save"                  # 保存当前对话
"/autoresearch 游戏引擎"  # 自动研究
```

## 搜索工具可用性

| 工具 | 依赖 | 状态 |
|------|------|------|
| hot.md 缓存 | wiki/hot.md 文件 | 始终可用 |
| QMD 语义搜索 | `npm i -g @tobilu/qmd` | SessionStart 自动检测 |
| Obsidian CLI | Obsidian 1.12+ 运行中 | SessionStart 自动检测 |
| Grep 回退 | 无 | 始终可用 |

所有工具不可用时自动降级到 Grep + 文件读取模式。

## Hooks 自动化

| Hook | 触发 | 动作 |
|------|------|------|
| SessionStart | 会话开始 | 加载 hot.md + 检测 QMD/CLI 可用性 |
| PostCompact | 上下文压缩 | 重新加载 hot.md |
| PostToolUse | 写入文件 | git auto-commit + QMD 索引更新 |
| Stop | 会话结束 | 提示更新 hot.md |

## Cross-Project Access

从其他 Claude Code 项目引用此知识库，在该项目的 CLAUDE.md 中添加：

```markdown
## Wiki Knowledge Base
Path: /path/to/wiki-engine

When you need context not already in this project:
1. Read wiki/hot.md first (recent context, ~500 words)
2. If not enough, use QMD: qmd query "topic" -c wiki -n 5
3. If QMD unavailable, read wiki/index.md
4. Only then read individual wiki pages
```

## Plugin Skills

| Skill | Trigger | Description |
|-------|---------|-------------|
| `/wiki` | Setup, scaffold, route | 初始化和状态检查 |
| `ingest [source]` | 摄入指令 | 单文件或批量源文件摄入 |
| `query: [question]` | 查询指令 | 从知识库回答问题（三级搜索） |
| `lint the wiki` | 维护指令 | 健康检查 |
| `/save` | 存档指令 | 保存对话为结构化笔记 |
| `/autoresearch [topic]` | 研究指令 | 自动搜索→获取→综合→归档 |
| `/canvas` | 可视化指令 | 添加图片/文档到 Canvas |
