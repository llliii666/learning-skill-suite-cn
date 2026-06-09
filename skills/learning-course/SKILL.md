---
name: learning-course
description: Initialize or manage a course learning folder for Chinese learners. Use when the user chooses or names a course/module such as computer networks, operating systems, computer organization, databases, math, or a course from a selected roadmap. It creates a course shell with CURRENT_STATE.md, learning-brief.md, WORKFLOW.md, index.md, knowledge-map.md placeholder, learning-log.md, concepts/, and review/; it must not prefill index.md with nonexistent notes or generate a study plan unless explicitly requested.
---

# Learning Course

Create or manage a course folder. Load `../learning-core/references/course-workflow.md` and `workspace-contract.md`.

## Modes

### Course Initialization

Use when the user only chooses a course or asks to add one.

Create:

- `CURRENT_STATE.md`
- `learning-brief.md`
- `WORKFLOW.md`
- `index.md`
- `knowledge-map.md`
- `learning-log.md`
- `concepts/`
- `review/teacher-guide.md`
- `review/sessions/layer-1/`
- `review/sessions/layer-2/`
- `review/sessions/layer-3/`

Then report:

```text
课程笔记结构已准备好。之后你可以发送视频速记或章节关键词，我会默认按 WORKFLOW.md 扩展和补全为完整章节笔记。
```

### Study Planning

Only create `study-plan.md` if the user explicitly asks for how to learn the course.

## Hard Boundaries

- `index.md` only lists real notes that exist.
- `knowledge-map.md` remains a placeholder until notes exist or the user explicitly asks for planning.
- `review/teacher-guide.md` remains a placeholder until review starts.
- `WORKFLOW.md` is required at initialization because it defines future note expansion.
