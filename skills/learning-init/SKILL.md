---
name: learning-init
description: Initialize a Markdown-first learning workspace for Chinese learners. Use on explicit requests like "初始化学习工作区", "开始使用学习 skill", "帮我建立学习目录", and passive learning-intent requests like "我要学习...", "我想学...", "开始学...", "帮我学...", or "我准备学习..." when no existing learning workspace is confirmed. Introduce the file structure, ask where to create or reuse the workspace, optionally ask whether to write preferences to the current agent memory system, then create the workspace and CURRENT_STATE.md.
---

# Learning Init

Initialize the learning workspace. Load `../learning-core/references/workspace-contract.md`, `state-machine.md`, and `memory-opt-in-policy.md` first.

## Flow

1. Explain the suite briefly:
   - route research
   - course learning
   - project learning
   - brief-note expansion
   - three-layer review
2. Show the top-level structure to be created.
3. Ask the user for the workspace path or an existing workspace path.
4. Ask whether to store preferences in the current agent memory system. Show the exact content and target before writing. Skip cleanly if the user declines.
5. Create the minimal workspace files from templates:
   - `README.md`
   - `CURRENT_STATE.md`
   - `_meta/workspace-schema.md`
   - `_meta/source-policy.md`
   - `_meta/artifact-manifest.md`
   - `routes/`
   - `courses/`
   - `projects/`
6. If the original request contained a learning target, continue to the router or roadmap step without asking the user to repeat it.

## Initial Explanation

Use concise Chinese:

```text
这套学习 skill 会把学习过程整理成 Markdown 文件，支持路线研究、课程学习、项目学习、速记扩展和三层复习。

我会创建或复用一个学习工作区，结构大致是：

learning-workspace/
  CURRENT_STATE.md
  _meta/
  routes/
  courses/
  projects/

请提供要创建或复用的路径。
```

## Validation

After creation, verify directories and required files exist, then update `CURRENT_STATE.md`.
