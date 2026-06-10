---
name: karpathy-knowledge-base
description: Karpathy style auto-building Obsidian knowledge base — ingest content, split into knowledge nodes, maintain bidirectional links, detect conflicts, and answer questions from local wiki.
---

# Karpathy LLM Knowledge Base Builder

An automated knowledge base that lives in an Obsidian vault. Every piece of content is parsed, split into atomic knowledge nodes, and stored with bidirectional wikilinks.

## Trigger Conditions

Use this skill when:
- The user says "知识库模式" / "knowledge base mode"
- The user wants to save content (text, URL, PDF) into their local wiki
- The user asks a question prefixed with "知识库" or "wiki"
- The user says "帮我整理" (help me organize) about some information
- The user says "把/向仓库/知识库...放/存/写入" (save content to a specific vault path)
- The user wants to save a skill or workflow as structured knowledge

## Project Structure

```
/mnt/d/hermes-agent-main/hermes-agent-main/
├── raw/           # Original input data (text, URL dumps, PDF extracts)
├── output/        # Generated exports (graphs, summaries, reports)
├── prompts/       # Processing scripts / Prompt templates
├── schema.md      # Knowledge base schema rules
└── wiki/          # Symlink → /mnt/e/ObsidianSync/Nov (Obsidian vault)
    ├── index.md   # Auto-generated index page
    ├── schema.md  # Schema quick reference
    └── TODO.md    # TODO tracking
```

Wiki vault path: `/mnt/e/ObsidianSync/Nov`
Config file: `/mnt/d/hermes-agent-main/hermes-agent-main/schema.md`

## Workflow Modes

### Mode 1: Content Ingestion (add new knowledge)

When user provides text, a URL, or a PDF path:

1. **Save raw input** — Write original content to `raw/<timestamp>-<slug>.md`
2. **Parse content** — Read and understand the material
3. **Split into knowledge nodes** — Identify distinct concepts. Each node = one .md file. Prefer splitting over stacking.
4. **Check for existing knowledge** — Search wiki/ for existing files on the same topic. If found:
   - New info supplements existing → update the file, add "Updated: YYYY-MM-DD" in YAML frontmatter
   - New info contradicts existing → preserve both sides, add `> [!NOTE] Conflicting viewpoints` block
   - Exact duplicate → skip creation
5. **Write knowledge files** to wiki/ with Obsidian-compatible format:

```markdown
---
created: YYYY-MM-DD
tags: [tag1, tag2]
sources:
  - type: url|text|pdf
    url: "..."
---

# Title

## Abstract

One-sentence summary.

## Key Concepts

- **Concept**: Brief definition

## Content

Body text in Markdown.

## Related Links

- [[RelatedNote1]]
- [[RelatedNote2]]

## Source References

- [Source Title](URL)
```

6. **Add bidirectional links** — Open each referenced wiki file and add a backlink if missing
7. **Update index.md** — Add the new entry to the relevant category section
8. **Report** — Tell the user what was created, updated, and linked

### Mode 2: Question Answering (query mode)

When user asks a question:

1. **Search wiki/** for relevant content using grep/search_files
2. **Answer based only on wiki content** — do NOT use outside knowledge or general AI knowledge
3. If content is found, cite the source files with wikilinks
4. If content is NOT found:
   - Add entry to [[TODO]]: "Need to cover: <topic>"
   - Tell the user: "Not found in the knowledge base. Added to TODO list."
   - Ask if they want to provide source material on this topic

### Mode 3: Maintenance

When user asks for maintenance:

1. **Conflict check** — Scan wiki/ for files with "Conflicting viewpoints" or contradictory info
2. **Duplicate merge** — Find concepts covered in multiple files, merge into one, add redirect in old file: `This content has moved to [[TargetFile]]`
3. **Update index.md** — Regenerate from scratch based on current wiki content
4. **Review TODO.md** — Show pending items
5. **Knowledge graph page** — Optionally generate a MOC (Map of Content) page

## Knowledge Node Format Rules

- **Title**: H1 with the concept name (Chinese or English matching source)
- **Abstract**: One sentence, max 200 chars
- **Key Concepts**: Bullet list of term:definition pairs
- **Related Links**: `[[Wikilink]]` format only — no file extensions
- **Sources**: Always include url or identify source type
- **Tags**: YAML array in frontmatter, snake_case or lowercase
- **Uncertainty**: `> [!TODO] Pending confirmation: <reason>` for anything uncertain

## Index Page Format

Each entry in index.md should be:
```markdown
- **[[KnowledgeNode]]** — One-line summary `[tag1, tag2]`
```

Grouped by category/tag with H2 headings.

## File-Discovery Helper

Use these commands in scripts or terminal for wiki operations:

```bash
WIKI="/mnt/e/ObsidianSync/Nov"

# Search knowledge base
STUDY=\"/mnt/e/ObsidianSync/STUDY\"

# Search knowledge base (Nov vault)
grep -rli \"keyword\" \"$WIKI\" --include=\"*.md\" | grep -v \"index.md\\|TODO.md\"
# Search study notes (STUDY vault)
grep -rli \"keyword\" \"$STUDY\" --include=\"*.md\"

# List all knowledge nodes (exclude meta files)
find "$WIKI" -name "*.md" -not -name "index.md" -not -name "TODO.md" -not -name "schema.md" | sort

# Count nodes
find "$WIKI" -name "*.md" -not -name "index.md" -not -name "TODO.md" -not -name "schema.md" | wc -l
```

## STUDY Vault (Academic Notes)

There is a second vault at `/mnt/e/ObsidianSync/STUDY/` for class/academic notes, organized differently:

**Structure:** `Subject/chapter_number. Chapter Name/`

Example: `数据库系统原理/7. 第七章 数据库设计/`

### STUDY Vault Workflow (no project root, no symlinks)

When user provides content for a STUDY vault path:

1. **Determine target directory** from user's path (e.g., `/mnt/e/ObsidianSync/STUDY/数据库系统原理/7. 第七章 数据库设计/`)
2. **Check existing files** in the target chapter directory — match the existing numbering pattern
3. **Split into atomic knowledge nodes** following the chapter's section numbering
   - File naming: `{section_num} {Topic}.md` (e.g., `7.4.3 E-R向关系模型转换.md`)
   - Create an `Assets/` subdirectory alongside the .md files
4. **Write files** with this format:
   ```markdown
   ---
   created: YYYY-MM-DD
   tags: [subject_keyword, topic_keyword, ...]
   sources:
     - type: ppt|text|url
       title: "Source Title"
   ---
   
   # {Section Number} {Title}
   
   ## Abstract
   
   One-sentence summary.
   
   ## Content
   
   Body text with callouts (> [!INFO], > [!WARNING], > [!EXAMPLE]), tables, and LaTeX math ($...$).
   
   ## Related Links
   
   - [[7.4.3 E-R向关系模型转换]]  (within-chapter references use section number prefix)
   - [[6.2.5 第三范式(3NF)]]      (cross-chapter references in same subject)
   ```
5. **No index.md** — STUDY vault doesn't use a managed index; wikilinks serve as the navigation graph
6. **Wikilinks can cross chapters** within the same subject (e.g., Chapter 6 nodes linking to Chapter 7)
7. **YAML frontmatter** must include: `created`, `tags`, `sources.type` (typically `ppt` for class slides)
8. **Numbering convention**: Match the existing file numbering in the chapter directory. If existing files use `7.1`, `7.2` etc., use the same pattern. The section number in the title should match.

## Pitfalls

1. **Cross-chapter search**: When answering questions in STUDY vault mode, search ALL chapters — don't assume the answer only lives in the chapter the user is currently studying. Example: ALTER TABLE syntax in `3.4.1 表修改.md` was missed because only Chapter 5 was searched.
2. **`实验/` directory**: Practical cheatsheets live alongside chapter directories under the subject root. When patching gaps found in theory notes, also update the corresponding practical cheatsheet.

## Important Notes

- The `wiki/` directory is a symlink to the actual Obsidian vault. All writes go there.
- Never write to `raw/` files that aren't the current input — raw/ is write-once storage.
- When splitting content, think like Karpathy: atomic, composable, well-linked knowledge units.
- If a single piece of content has 5+ distinct concepts, split into 5+ files.
- Use Chinese for note titles/content if the source is Chinese, English if English source.
- **Two vaults exist**: Nov (`/mnt/e/ObsidianSync/Nov`) for general knowledge, STUDY (`/mnt/e/ObsidianSync/STUDY`) for academic class notes. Each has a different structure — check the file paths before writing.
