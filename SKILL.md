---
name: hermes-obsidian-sync
description: Bidirectional automatic sync between Hermes/OpenClaw and Obsidian with multi-instance collaboration support
version: 2.0.0
author: BOSS
tags: [obsidian, sync, knowledge-base, workflow, documentation, bidirectional]
---

# Hermes-Obsidian Bidirectional Sync Skill (Enhanced Version)

> **中文说明**：Hermes 与 Obsidian 双向自动同步增强版技能

## 1. Objective / 目标

Enable automatic bidirectional synchronization between Hermes (WeChat/Feishu/CLI) and OpenClaw instances with a shared Obsidian knowledge base, while supporting manual maintenance by users.

> **中文**：实现 Hermes（微信/飞书/CLI）与 OpenClaw 多实例对同一个 Obsidian 知识库的双向自动同步，同时支持用户手动维护。

## 2. Bidirectional Sync Mechanism / 双向同步机制

### 2.1 Hermes/OpenClaw → Obsidian (Automatic)
When Hermes or OpenClaw discovers and resolves an issue, it automatically syncs to Obsidian.

> **中文**：当 Hermes 或 OpenClaw 发现问题并解决后，自动同步到 Obsidian。

### 2.2 Obsidian → Hermes/OpenClaw (Automatic)
When a document in Obsidian is modified, the changes are automatically synced to relevant Hermes/OpenClaw instances.

> **中文**：当 Obsidian 中的文档被修改后，自动将变更同步给相关的 Hermes/OpenClaw 实例。

## 3. Modification Types / 修改类型

Every sync operation must specify a modification type:

| Type      | Description                    | Example Scenario                  |
|-----------|--------------------------------|-----------------------------------|
| Create    | Create a new document          | First time recording an issue     |
| Append    | Add new information            | Discovering a new solution        |
| Update    | Modify existing content        | Fixing errors or optimizing       |
| Deprecate | Mark content as outdated       | Solution no longer applicable     |

> **中文**：每次同步必须明确标注修改类型（新增/追加/更新/废弃）。

## 4. Change Log Format (Required) / 变更记录格式（必填）

Every modification must include the following record at the end of the document:

```markdown
## Change Log

- **Time**: 2026-06-03 14:30
- **Source**: WeChat Hermes / Feishu Hermes / CLI Hermes / OpenClaw / Manual
- **Type**: Create / Append / Update / Deprecate
- **Changes**: Brief description of what was modified
```

> **中文**：每次修改必须在文档末尾添加变更记录。

## 5. Conflict Resolution Strategy / 冲突解决策略

- Manual modifications made by users in Obsidian have the **highest priority**.
- Hermes and OpenClaw default to **Append mode** and will not overwrite existing content.
- When updating existing content, the "Update" type must be explicitly used.
- In case of conflicts, record them in the "Pending" section at the end of the document for manual resolution.

> **中文**：用户手动修改优先；Hermes/OpenClaw 默认追加模式；冲突记录到文档末尾待处理区。

## 6. Document Classification / 文档分类

| Type                | Directory              | Criteria                                      |
|---------------------|------------------------|-----------------------------------------------|
| Issues & Solutions  | 03-问题与解决/         | Problems encountered that need solving        |
| Usage Guides        | 02-使用指南/           | Instructions on how to do something           |
| Basic Configuration | 01-基础配置/           | Basic system/tool setup                       |
| Optimization        | 04-优化记录/           | Improvements on top of working state          |
| Backup & Recovery   | 05-备份恢复/           | Related to data backup                        |
| Quick Notes         | 99-附件/quick-notes/   | Temporary ideas and quick records             |

## 7. Document Template / 文档模板

A basic template is provided. Users may adjust sections as needed.

> **中文**：以下为基础模板，可根据实际情况调整。

```markdown
# [Issue Title]

## Problem Description
(Briefly describe the issue encountered)

## How to Identify
(Steps to confirm this is the issue)

## Solution
(Specific steps to resolve)

## Failure Handling
(Alternative actions if a step fails)

## Information Sources
(Official documentation, experience, etc.)

---
## Change Log
(Fill according to the required format)
```

## 8. Multi-Instance Collaboration / 多实例协作

- All instances (Hermes WeChat, Feishu, CLI + OpenClaw) are treated equally.
- Any instance can create or supplement documents.
- Collaboration is done through append + change log to avoid overwriting conflicts.

## 9. Sync Script Configuration (Important) / 同步脚本配置（重要）

Before using this skill, you **must** configure the absolute path of your synchronization script.

Replace the placeholder below with your actual script path:

```bash
{{OBSIDIAN_SYNC_SCRIPT_PATH}}
```

> **中文**：使用本 skill 前，必须将 `{{OBSIDIAN_SYNC_SCRIPT_PATH}}` 替换为你本地的同步脚本绝对路径。

## 10. Troubleshooting / 故障处理

If synchronization fails:
1. Verify that the script path is correct.
2. Try manually creating the document.
3. Inform the user of the result.

---
> **Version**: 2.0.0  
> **Update**: Added bidirectional sync, change logging, and conflict handling.
