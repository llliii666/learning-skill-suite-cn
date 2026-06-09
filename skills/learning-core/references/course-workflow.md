# Course Workflow

Course initialization is not course planning.

If the user only chooses or adds a course, create an empty shell:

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

Hard boundaries:

- `index.md` is an index of real notes only.
- `knowledge-map.md` is generated from real notes or explicit planning requests.
- `review/teacher-guide.md` remains a placeholder until review.
- `study-plan.md` is created only when the user asks how to learn the course.
- `WORKFLOW.md` is created at initialization because it defines future note generation.

Course initialization final message:

```text
课程笔记结构已准备好。之后你可以发送视频速记或章节关键词，我会默认按 WORKFLOW.md 扩展和补全为完整章节笔记。
```
