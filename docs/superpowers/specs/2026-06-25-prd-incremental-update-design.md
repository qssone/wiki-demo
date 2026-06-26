# Design: PRD 增量更新 wiki 工作流

Date: 2026-06-25

## Goal

用现有 LLM Wiki 体系整理上百份 PRD 文档。PRD 持续增量更新，旧 wiki 页面可能过时。目标是通过增强 ingest 工作流，让 wiki 始终反映最新 PRD 状态，并在变更时标注来源追溯。

## Constraints

- 保持现有 wiki 目录结构不变（overview/architecture/operations/indexing-logging/cli-tools）
- PRD 文档通过 Obsidian Web Clipper 导入到 `raw/`
- 时间戳从 Web Clipper 生成的 YAML frontmatter 中提取
- wiki 页面按功能模块自动组织，LLM 自动识别功能点
- 冲突处理：新文档覆盖旧内容，在独立变更历史区块中记录

## Design

### 1. CLAUDE.md Schema 增强

在现有 CLAUDE.md 中新增以下约定：

**Frontmatter 提取规则：**
- 从 raw 文件 frontmatter 读取 `date-created`、`modified`、`tags`、`source` 字段
- `date-created` 作为 wiki 页面的创建/更新时间基准
- `tags` 用于功能模块识别（如 `feature/auth`、`feature/search`）

**功能页面命名：**
- 功能模块名从 `tags` 中提取（去掉 `feature/` 前缀）
- 页面路径：`wiki/features/<module-name>.md`
- 例如 `feature/auth` → `wiki/features/auth.md`

### 2. 功能页面格式

```yaml
---
tags:
  - wiki/feature/<module-name>
  - feature
created: <date-from-frontmatter>
sources:
  - <raw-filename> (<date>) [current]
  - <raw-filename> (<date>) [superseded]
---

# <Feature Name>

<综合内容，跨多个 PRD 合并>

## Change History

| Date | Source | Action |
|------|--------|--------|
| YYYY-MM-DD | <raw-filename> | <brief description> |
```

### 3. Ingest 工作流

```
1. 读取 raw 文件，提取 frontmatter（date-created, tags, source）
2. 从 tags 识别功能模块名 → 确定目标 wiki 页面路径
3. 如果页面不存在：
   a. 创建页面，写入 frontmatter 和正文
   b. 在 Change History 表追加首行
4. 如果页面已存在：
   a. 读取旧页面的 sources frontmatter
   b. 更新正文中与新 PRD 冲突的部分
   c. 将旧 current 标记改为 superseded
   d. 将新 source 标记为 current
   e. 在 Change History 表追加一行
5. 更新 wiki/_index.md
6. 追加 wiki/_log.md 条目
```

### 4. 变更追溯

- 每个功能页面底部的 `## Change History` 表格记录所有变更
- `sources` frontmatter 列出所有贡献过的 raw 文件及状态
- `wiki/_log.md` 记录 ingest 操作的宏观时间线
- 新旧冲突时，旧 source 标记为 `[superseded]`，新 source 标记为 `[current]`

## Out of Scope

- 不引入新的 wiki 顶层目录（保持现有 5 个概念分类）
- 不实现自动去重或相似 PRD 合并
- 不实现多版本并行查看（superseded 内容仅保留引用，不保留正文）
