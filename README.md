# Hermes Karpathy Knowledge Base

Karpathy 式自动建 Obsidian 知识库 — Hermes Agent 自定义 Skill。

## 功能

- **内容摄入**：将文本/URL/PDF 自动拆分、解析为原子知识节点
- **双向链接**：以 Obsidian wikilink 格式存储，自动维护双向引用
- **冲突检测**：发现知识冲突时标注 `Conflicting viewpoints`
- **问答**：仅基于本地 wiki 内容回答，不依赖通用 AI 知识
- **双 Vault 支持**：Nov（通用知识）+ STUDY（学术笔记）两套结构

## 安装

```bash
mkdir -p ~/.hermes/skills/karpathy-knowledge-base
cp SKILL.md ~/.hermes/skills/karpathy-knowledge-base/SKILL.md
```

> ⚠️ 本技能包含个人目录结构（Obsidian vault 路径、项目根路径等），使用前请替换为你自己的路径。

## 触发方式

用户说"知识库模式" / 保存内容到 wiki / 从知识库提问时启用。
