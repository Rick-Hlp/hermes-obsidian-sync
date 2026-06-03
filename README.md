# Hermes-Obsidian Bidirectional Sync Skill

> **中文**：Hermes 与 Obsidian 双向自动同步技能

A enhanced skill for automatic bidirectional synchronization between Hermes (WeChat/Feishu/CLI) and OpenClaw with a shared Obsidian knowledge base.

> **中文**：一个增强版技能，实现 Hermes（微信、飞书、CLI）与 OpenClaw 对 Obsidian 知识库的双向自动同步。

## Features / 功能亮点

- **Bidirectional Sync** — Automatic sync in both directions (Hermes/OpenClaw ↔ Obsidian)
- **Multi-Instance Support** — Works with multiple Hermes and OpenClaw instances
- **Change Logging** — Mandatory change records for every modification
- **Conflict Handling** — Simple and practical conflict resolution strategy
- **Document Classification** — Clear categorization system for different types of content

> **中文**：支持双向自动同步、多实例协作、变更记录、冲突处理和文档分类。

## Requirements / 使用前提

Before using this skill, you need to:

1. Prepare your Obsidian vault
2. Have a synchronization script ready
3. Replace `{{OBSIDIAN_SYNC_SCRIPT_PATH}}` in the skill with your actual script path

> **中文**：使用前需准备 Obsidian 仓库和同步脚本，并将占位符替换为实际路径。

## Quick Start / 快速开始

1. Copy `SKILL.md` into your Hermes skills directory
2. Configure the sync script path
3. Restart Hermes or reload skills

> **中文**：将 `SKILL.md` 复制到 Hermes skills 目录，配置同步脚本路径后重启或重载技能即可。

## Version / 版本

- Current Version: `2.0.0`
- Update: Added bidirectional sync, change logging, and conflict handling

> **中文**：当前版本 2.0.0，新增双向同步、变更记录和冲突处理机制。

## License / 许可

This skill is provided as-is for personal and team use.

> **中文**：本技能按原样提供，供个人和团队使用。
