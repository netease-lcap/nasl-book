# Query 片段知识（query）

## 概述

`query/` 目录存放**片段提示词**（snippet prompts），在构建时编译为 `apps/spec-server/src/prompts/implement-query.json`，供 AI 在代码生成阶段按需动态加载。

与 `parts/` 内嵌到 system prompt 不同，query 中的知识**不会**一直占用上下文——只在 AI 判断需要时才通过 `LoadKnowledge` 工具加载，从而节省 token 并提高精准度。

## 文件命名规范

```
{Concepts}-{pureName}.md
```

- **Concepts**：大驼峰拼接的 concept 名称，表示该知识适用的场景。通过大驼峰切词得到 `supportConcepts` 数组。
- **pureName**：知识片段的唯一 key，在 `implement-query.json` 中作为键名。

### 支持的 Concept

| Concept  | 含义       | 场景                         |
| -------- | ---------- | ---------------------------- |
| `Logic`  | 服务端逻辑 | 生成/修复 Logic 代码时可加载 |
| `View`   | 前端页面   | 生成/修复 View 代码时可加载  |
| `Entity` | 实体相关   | 预留，如实体方法等           |

### 命名示例

| 文件名                            | supportConcepts       | 说明                     |
| --------------------------------- | --------------------- | ------------------------ |
| `View-useCalendar.md`             | `["View"]`            | 仅页面生成时可用         |
| `Logic-useBackendDependencies.md` | `["Logic"]`           | 仅逻辑生成时可用         |
| `LogicView-useTreeHierarchy.md`   | `["Logic", "View"]`   | 逻辑和页面生成时均可用   |
| `EntityLogic-xxx.md`              | `["Entity", "Logic"]` | 实体和逻辑均可用（示例） |

## 文件格式

每个 `.md` 文件需包含 YAML frontmatter 中的 `description` 字段：

```markdown
---
description: 简短描述该知识片段的内容
---

### 标题

正文内容...
```

- `description`：会出现在 AI 工具的参数描述中，帮助 AI 决定是否加载。请写清楚、简洁。
- 正文（去掉 frontmatter 后的内容）��作为 `body` 字段，是 AI 实际加载到上下文中的知识内容。

## 使用场景

### 1. 动态加载（letAILoadKnowledge）

在 `genViewByWorkflow` / `genLogicByWorkflow` 中，会先让 AI 判断需要哪些知识，然后通过 `queryImplementKnowledge` 加载到 loader 中：

```ts
const knowledgeKeys = await letAILoadKnowledge();
if (knowledgeKeys) addKnowledgeByKeysInLoader(knowledgeKeys);
```

### 2. Wave Agent 工具（LoadKnowledge）

在 Wave Agent 模式下，AI 可通过 `LoadKnowledge` 工具的 `query_knowledge` 参数按需加载：

```json
{ "query_knowledge": { "useTreeHierarchy": true, "useCalendar": true } }
```

### 3. 静态引用（makeMemoryLoader）

某些知识在 review 阶段会**无条件**加载（如依赖信息）：

```ts
// makeViewMemoryLoader.ts
queryImplementKnowledge(loader, 'useFrontendDependencies');

// makeLogicMemoryLoader.ts
queryImplementKnowledge(loader, 'useBackendDependencies');
```

### 4. 模板中的提示引用

在 nasl-book / sub-agents 模板中，可引用 query 的 `instruction` 字段作为提示：

```markdown
<%= query['useTreeHierarchy'].instruction %>
```

这会生成类似：`**提醒**：更多...，需要**调用【LoadKnowledge】工具，传入{ useTreeHierarchy: true }加载【相关知识】**。`

## 构建

```bash
# 在 apps/a-nasl-book 目录下
node src/build.cjs
```

构建产物：

- `apps/spec-server/src/prompts/implement-query.json` — 所有 query 的编译输出
- `apps/spec-server/template/nasl-book/queryKnowledge/` — 复制到模板目录供 Agent 浏览

## 新增 Query 的步骤

1. 在 `apps/a-nasl-book/query/` 下创建 `{Concepts}-{pureName}.md` 文件
2. 添加 YAML frontmatter 的 `description` 字段
3. 编写正文内容
4. 运行 `node src/build.cjs` 验证构建通过
5. （可选）在相关模板（如 `genView.md`、`genLogic.md`、`K008-frontend-view.md`）中添加 `<%= query['pureName'].instruction %>` 提示

## 注意事项

- `*.bak` 后缀的文件不会被构建，用于标记尚未迁移的草稿
- 同一个 `pureName` 不允许出现在多个文件中（会报错）
- `supportConcepts` 决定了在不同场景下 AI 能看到哪些知识选项：
  - 页面生成传 `Set(['View', 'Logic'])` 或 `Set(['View'])`
  - 逻辑生成传 `Set(['Logic'])`
