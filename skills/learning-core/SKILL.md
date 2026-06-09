---
name: learning-core
description: Shared protocol for the Chinese learning skill suite. Use when another learning-* skill needs the workspace contract, state machine, Markdown templates, source policy, note workflow rules, three-layer teaching protocol, project-learning contract, or validation checks. This skill is an internal dependency and should be loaded before implementing or validating learning-init, learning-router, learning-roadmap, learning-course, learning-note-expander, learning-review-teacher, or learning-project.
---

# Learning Core

Use this skill as the shared contract for the learning skill suite.

## Load Rules

Read only the reference needed for the active task:

- Workspace and required files: `references/workspace-contract.md`
- Trigger/stage routing: `references/state-machine.md`
- Source credibility and links: `references/source-policy.md`
- Course initialization and note workflow: `references/course-workflow.md`
- Brief-note expansion: `references/note-expander-contract.md`
- Three-layer teaching: `references/teaching-layers.md`
- Project learning: `references/project-learning-contract.md`
- Memory opt-in: `references/memory-opt-in-policy.md`
- Final validation: `references/validation-checks.md`

Use templates from `assets/templates/` when creating new files.

## Non-Negotiable Rules

- Default user-facing language is Simplified Chinese.
- Default output is local Markdown files.
- Do not bind the workflow to Obsidian, Codex, Claude Code, Gemini CLI, DeepSeek-TUI, Reasonix, Notion, or any specific agent.
- Do not create `LEARNING_MEMORY.md`.
- Do not write agent memory without explicit user approval.
- `CURRENT_STATE.md` is a folder handoff file, not agent memory.
- `index.md` indexes only real existing notes.
- `WORKFLOW.md` can be created during course initialization because it defines future note generation, not course progress.
