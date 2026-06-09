---
name: learning-note-expander
description: Expand brief Chinese learning notes, video notes, keyword notes, or chapter fragments into complete Markdown concept notes inside an initialized course folder. Use when the user provides terse notes like "1.1 计算机网络作用 信息时代 网络连接 资源共享" or asks to整理/扩展/补全课程笔记. Must read the course WORKFLOW.md first, create or update concepts/<chapter>-<Chinese-title>.md, update index.md with only real notes, update knowledge-map.md from learned notes only, update learning-log.md and CURRENT_STATE.md, and validate structure.
---

# Learning Note Expander

Expand brief notes. Load the course `WORKFLOW.md` first. If missing, use `../learning-core/references/note-expander-contract.md`.

## Flow

1. Read `CURRENT_STATE.md`, `WORKFLOW.md`, `index.md`, and `sources.md` when present.
2. Extract keywords, concepts, protocol names, chapter id, and uncertainty.
3. Decide whether to create one note, update an existing note, or ask to split.
4. Use sources for unfamiliar/current claims.
5. Write `concepts/<chapter>-<Chinese-title>.md`.
6. Update `index.md` with only the real file created/updated.
7. Update `knowledge-map.md` using only actual notes.
8. Append to `learning-log.md`.
9. Update `CURRENT_STATE.md`.
10. Validate all touched links and frontmatter.

## Note Quality

Include:

- frontmatter
- core concept
- knowledge structure
- key mechanisms
- confusion table
- real-world application
- extension section
- section summary

Do not over-expand a 1-3 word note into a full chapter unless enough context exists.
