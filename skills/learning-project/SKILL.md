---
name: learning-project
description: Create a project-learning folder for a GitHub repository, local project path, framework, SDK, CLI, or codebase. Use when the user wants to learn a project or provides a repo/path. Must first explain the files to create, ask whether to write inside the project as learning/ or inside the unified workspace as projects/<slug>/, reuse project-teacher when available for evidence-grounded inspection, then create source-map.md, learning-map.md, file-priority.md, sources.md, lessons/, exercises/, review/, and CURRENT_STATE.md.
---

# Learning Project

Project learning stays in the same learning system. Load `../learning-core/references/project-learning-contract.md`.

## Before Writing

Explain planned files:

- `source-map.md`
- `learning-map.md`
- `file-priority.md`
- `sources.md`
- `lessons/`
- `exercises/`
- `review/`

Ask where to save:

- inside project: `<project-root>/learning/`
- unified workspace: `<learning-workspace>/projects/<project-slug>/`

## Flow

1. Inspect README, docs, examples, manifests, entrypoints, tests, and key configs.
2. Reuse `project-teacher` if available.
3. Write evidence-grounded `source-map.md`.
4. Write `learning-map.md`.
5. Write `file-priority.md`.
6. Create lessons and exercises.
7. Create three-layer review placeholders.
8. Update `CURRENT_STATE.md`.

## Three Layers

- Layer 1: project overview, motivation, file map, core concepts, what to ignore.
- Layer 2: entry flow, key modules, data/control flow, abstractions.
- Layer 3: modification tasks, debugging, extensions, engineering tradeoffs.
