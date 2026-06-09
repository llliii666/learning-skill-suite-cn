# State Machine

Triggers:

- Explicit: "初始化学习工作区", "开始使用学习 skill", "进入学习笔记流程"
- Passive: "我要学习...", "我想学...", "开始学...", "帮我学...", "我准备学习..."

The learning-intent phrase is the trigger. The topic after it is the target parameter.

Stages:

```text
workspace-init
  -> roadmap-discovery
  -> roadmap-selection
  -> course-init
  -> note-capture
  -> review
```

Stage rules:

- `workspace-init`: explain structure, ask path, create workspace.
- `roadmap-discovery`: search sources and present candidate paths.
- `roadmap-selection`: write `selected-path.md`, then ask which course/module to start.
- `course-init`: create course shell and `WORKFLOW.md`, then prepare to receive brief notes.
- `note-capture`: expand brief notes and update course files.
- `review`: run three-layer review over actual notes only.

Always update `CURRENT_STATE.md` after a stage change.
