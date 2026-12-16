# Init 工作流

创建并注册一个新的知识库。

## 用法

```
/wiki init              # 语言未指定 → ja（日本語）
/wiki init en           # 指定语言
/wiki init --lang zh    # 同上（也支持 --lang=zh、lang=zh）
```

支持的语言：`ja`（日本語，默认）、`zh`（中文）、`en`（English）。

## 工作流程

### 1. 确定语言

使用路由结果中的 `init.lang` 作为本知识库的语言（下文记为 `<lang>`）：

- `init.lang_specified: true` → 用户通过参数指定了语言，直接使用
- `init.lang_specified: false` → 用户未指定，使用默认值 `ja`
- 自然语言触发时，如果用户在请求中明确说出了语言（如「英語で作って」「用中文」），以用户的说法为准；没有明确说出则使用 `ja`

**不要**通过 AskUserQuestion 询问语言。

### 2. 收集信息

使用 AskUserQuestion 询问以下信息。问题和选项文本使用用户当前对话的语言显示（下例为原文，执行时按需翻译）：

```json
{
  "questions": [
    {
      "question": "知识库根目录路径？（将在此路径下创建 raw/ 和 wiki/ 子目录）",
      "header": "路径",
      "multiSelect": false,
      "options": [
        {"label": "当前目录", "description": "使用当前工作目录作为知识库根目录"},
        {"label": "自定义路径", "description": "指定一个绝对路径"}
      ]
    },
    {
      "question": "给知识库起个名称（用于多库切换时显示）",
      "header": "名称",
      "multiSelect": false,
      "options": [
        {"label": "AI 研究", "description": ""},
        {"label": "读书笔记", "description": ""},
        {"label": "工作知识库", "description": ""}
      ]
    }
  ]
}
```

### 3. 生成知识库 ID

从名称生成 slug 作为 ID（如 "AI 研究" → "ai-research"、"読書メモ" → "reading-notes"）。如果 registries.json 中已存在该 ID，提示用户修改。

### 4. 创建目录结构

在目标路径下创建：

```bash
mkdir -p <path>/raw/assets
mkdir -p <path>/wiki/sources
mkdir -p <path>/wiki/entities
mkdir -p <path>/wiki/concepts
mkdir -p <path>/wiki/analyses
```

### 5. 初始化 wiki 核心文件

创建以下文件（如果不存在）。文件内的说明文字使用 `<lang>` 撰写，模板中的 `{{键}}` 按下方「语言文本表」替换。YYYY-MM-DD 替换为当天日期。

**以下部分不随语言变化**（其他 workflow 和 `scripts/lint.py` 依赖这些固定文本）：
- `index.md` 的 `# Wiki Index` 和分类标题 `## Sources` / `## Entities` / `## Concepts` / `## Analyses`
- `log.md` 的 `# Wiki Log` 和条目格式 `## [YYYY-MM-DD] init | ...`
- `overview.md` 的 `title: Overview`
- `conventions.md` 的 `## Query` / `## Ingest` / `## Lint`
- frontmatter 的字段名和 `type` 值

#### 语言文本表

| 键 | ja | zh | en |
|----|----|----|----|
| `index_note` | このファイルは LLM が自動で管理する wiki の目次です。全ページをカテゴリ別に整理し、1 ページ 1 行の要約を載せます。<br>LLM はクエリに答えるとき、関連ページを探すために最初にこのファイルを読みます。 | 此文件由 LLM 自动维护，是 wiki 的内容目录。按类别组织所有页面，每页一行摘要。<br>LLM 在回答查询时优先阅读此文件以定位相关页面。 | This file is maintained automatically by the LLM as the wiki's table of contents. Pages are grouped by category, one summary line per page.<br>The LLM reads this file first when answering queries to locate relevant pages. |
| `overview_desc` | Wiki の全体像と現在のナレッジグラフの要約 | Wiki 总览与当前知识图谱摘要 | Wiki overview and current knowledge graph summary |
| `conventions_title` | 利用ルール | 使用约定 | Conventions |
| `conventions_desc` | このナレッジベースの操作に関するユーザーの好み | 用户对本知识库的操作偏好 | User preferences for operating this knowledge base |
| `log_note` | 操作ログ。すべての wiki 操作を新しい順に記録します。 | 操作日志，按时间倒序记录所有 wiki 操作。 | Operation log. All wiki operations are recorded newest first. |
| `log_init_title` | ナレッジベースの初期化 | 知识库初始化 | Knowledge base initialized |
| `log_init_items` | - ディレクトリ構成を作成<br>- index.md、log.md、overview.md、conventions.md を初期化 | - 创建知识库目录结构<br>- 初始化 index.md、log.md、overview.md、conventions.md | - Created directory structure<br>- Initialized index.md, log.md, overview.md, conventions.md |
| `overview_alias` | 概要 | 总览 | Overview |
| `overview_h1` | ナレッジベースの概要 | 知识库总览 | Knowledge Base Overview |
| `stats` | 統計 | 统计 | Statistics |
| `stats_header` | 指標 \| 件数 | 指标 \| 数量 | Metric \| Count |
| `stats_rows` | 元素材 / 素材の要約 / エンティティページ / 概念ページ / 分析ページ | 原始素材 / 素材摘要 / 实体页面 / 概念页面 / 分析页面 | Raw sources / Source summaries / Entity pages / Concept pages / Analysis pages |
| `graph_summary` | ナレッジグラフの要約 | 知识图谱摘要 | Knowledge Graph Summary |
| `graph_empty` | （まだ内容はありません。素材を取り込むと自動で更新されます） | （尚无内容，收录素材后自动更新） | (No content yet. Updated automatically after ingesting sources.) |
| `recent` | 最近のアクティビティ | 近期活动 | Recent Activity |
| `conventions_alias` | ルール | 约定 | Conventions |
| `conventions_note` | このページには、このナレッジベースの操作に関するユーザーの好みとルールを記録します。LLM はすべての操作の前にこのページを読みます。 | 此页面记录用户对本知识库操作的偏好和约定。LLM 在执行任何操作前应先读取此页面。 | This page records the user's preferences and conventions for this knowledge base. The LLM reads it before every operation. |
| `general` | 共通 | 通用 | General |
| `none` | （なし） | （暂无） | (None) |

（表中的 `<br>` 表示换行，`/` 分隔的项依次对应表格各行。）

#### `<path>/wiki/index.md`

```markdown
# Wiki Index

> {{index_note}}

## Overview

- [Overview](overview.md) — {{overview_desc}}
- [{{conventions_title}}](conventions.md) — {{conventions_desc}}

## Sources

## Entities

## Concepts

## Analyses
```

#### `<path>/wiki/log.md`

```markdown
# Wiki Log

> {{log_note}}

## [YYYY-MM-DD] init | {{log_init_title}}

{{log_init_items}}
```

#### `<path>/wiki/overview.md`

```markdown
---
title: Overview
aliases: [{{overview_alias}}]
type: overview
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [overview]
---

# {{overview_h1}}

## {{stats}}

| {{stats_header}} |
|------|------|
| {{stats_rows[0]}} | 0 |
| {{stats_rows[1]}} | 0 |
| {{stats_rows[2]}} | 0 |
| {{stats_rows[3]}} | 0 |
| {{stats_rows[4]}} | 0 |

## {{graph_summary}}

{{graph_empty}}

## {{recent}}

- [YYYY-MM-DD] {{log_init_title}}
```

#### `<path>/wiki/conventions.md`

```markdown
---
title: {{conventions_title}}
aliases: [{{conventions_alias}}]
type: conventions
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [meta]
---

# {{conventions_title}}

> {{conventions_note}}

## Query

{{none}}

## Ingest

{{none}}

## Lint

{{none}}

## {{general}}

{{none}}
```

### 6. 注册到 registries.json

读取 skill 目录下的 `registries.json`，添加新条目：

```json
{
  "default": "<new-id>",
  "registries": {
    "<new-id>": {
      "name": "用户输入的名称",
      "path": "/absolute/path/to/kb",
      "language": "<lang>",
      "created": "YYYY-MM-DD"
    }
  }
}
```

将 `default` 设为新创建的知识库 ID。`language` 必须写入（不可省略）。

### 7. 处理已存在目录

如果目标路径已存在且包含 `raw/` 和 `wiki/` 子目录：

```json
{
  "questions": [{
    "question": "目标路径已存在知识库结构（包含 raw/ 和 wiki/）。如何处理？",
    "header": "已有目录",
    "multiSelect": false,
    "options": [
      {"label": "直接注册", "description": "跳过创建，仅将已有知识库注册到配置中"},
      {"label": "覆盖初始化", "description": "重新创建 wiki 核心文件（raw/ 保留不动）"},
      {"label": "取消", "description": "不做任何操作"}
    ]
  }]
}
```

### 8. 输出结果

使用 `<lang>` 输出。未指定语言时，附上一行说明默认使用了 ja，以及如何指定其他语言。

```
✅ 知识库已创建并注册

  名称: <name>
  路径: <path>
  语言: <lang>
  ID:   <id>

  目录结构:
    <path>/raw/          ← 将素材放入此目录
    <path>/wiki/         ← LLM 维护的知识库

  下一步:
    1. 将素材文件放入 <path>/raw/
    2. 执行 /wiki ingest 开始收录

  （未指定语言，已使用默认的 ja。其他语言请用 /wiki init en 或 /wiki init zh）
```
