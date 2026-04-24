# wiki-engine: Enhanced Claude + Obsidian Wiki Vault

## Quick Start

```bash
# 1. 复制到目标项目
cp -r .claude/ .mcp.json CLAUDE.md /path/to/your/project/

# 2. 在目标项目中创建 wiki 目录
cd /path/to/your/project
mkdir -p wiki/{sources,entities,concepts,domains,modules,components,decisions,dependencies,flows,questions,comparisons,meta}
mkdir -p .raw .raw/articles .raw/images
mkdir -p _attachments _templates

# 3. 初始化 QMD 索引
qmd collection add ./wiki --name wiki

# 4. 初始化 git（如果还没有）
git init
echo -e "wiki/\n.raw/\n.vault-meta/\n.qmd/" >> .gitignore
git add .claude/ .mcp.json CLAUDE.md .gitignore
git commit -m "feat: add wiki-engine knowledge base"
```

## Prerequisites

| 工具 | 安装 | 必须 |
|------|------|------|
| Claude Code | `npm i -g @anthropic-ai/claude-code` | ✅ |
| QMD | `npm i -g @tobilu/qmd` | ✅ |
| Obsidian CLI | Obsidian 1.12+ 中启用 CLI | 可选 |
| defuddle | `npm i -g defuddle` | 推荐（URL清洗） |
| Git | 系统包管理器 | ✅ |

## 三件套说明

### 1. claude-obsidian（核心）
知识库数据模型和工作流。提供 wiki/wiki-ingest/wiki-query/wiki-lint 四个核心技能。

### 2. obsidian-cli（增强搜索）
kepano 出品的 Obsidian CLI 集成。需要 Obsidian 1.12+ 运行中。
- `obsidian search query="keyword" limit=5`
- `obsidian read file="page-name"`
- `obsidian backlinks file="page-name"`
- `obsidian tags`

不可用时自动降级到 Grep + 文件读取。

### 3. QMD（语义搜索）
本地混合搜索引擎（BM25 + 向量 + 重排序），零网络依赖。
- `qmd query "question" -c wiki -n 5 --json`
- `qmd search "keyword" -c wiki`
- `qmd update` — 增量更新索引
- `qmd status` — 查看索引状态

首次使用向量搜索需下载模型（~1.6GB），但 BM25 纯文本搜索开箱即用。

## 搜索优先级

```
Tier 1: hot.md (~500 tokens)          → 缓存命中直接回答
Tier 2: QMD 语义搜索 (~200 tokens)     → 概念性/模糊问题
Tier 2: Obsidian CLI (~100 tokens)     → 精确关键词匹配
Tier 2: Grep 回退 (始终可用)           → QMD 和 CLI 都不可用时
Tier 3: 定向读页 (~300 tokens each)    → 只读最相关的 1-3 页
Tier 4: Backlinks (~100 tokens)        → Deep 模式发现关联
```

## Token 节省预估

| 场景 | 原始 claude-obsidian | wiki-engine | 节省 |
|------|---------------------|-------------|------|
| 简单查询（hot命中） | 3,000-5,000 | ~500 | 90% |
| 标准查询 | 3,000-5,000 | 1,500-2,000 | 50-60% |
| 深度查询 | 5,000-8,000 | 3,000-5,000 | 30-40% |

## 故障排查

| 问题 | 解决 |
|------|------|
| `qmd: command not found` | `npm i -g @tobilu/qmd` |
| `obsidian: command not found` | 正常，CLI 是可选的 |
| QMD 搜索无结果 | `qmd update` 重建索引 |
| QMD 向量搜索报错 | 首次需下载模型，或等下载完成 |
| Hooks 不触发 | 确认 `.claude/hooks.json` 在项目根目录 |

## 从 claude-obsidian 迁移

如果你已有 claude-obsidian 的 wiki/ 目录：

```bash
# 1. 备份
cp -r wiki/ wiki-backup/

# 2. 替换 .claude/ 目录
rm -rf .claude/
cp -r /path/to/wiki-engine/.claude/ .claude/

# 3. 更新配置
cp /path/to/wiki-engine/.mcp.json .
cp /path/to/wiki-engine/CLAUDE.md .

# 4. 初始化 QMD
qmd collection add ./wiki --name wiki
qmd update
```

wiki/ 目录的数据模型完全兼容，无需迁移。
