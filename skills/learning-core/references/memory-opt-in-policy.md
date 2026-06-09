# Memory Opt-In Policy

Do not silently write agent memory.

Never create `LEARNING_MEMORY.md` inside the learning workspace.

If memory persistence is useful, ask first:

```text
是否需要把以下偏好写入你当前 Agent 的记忆系统？

- 默认使用中文输出
- 默认生成 Markdown 文件
- 课程/项目目录使用英文 slug
- 章节笔记文件使用中文标题
- 路线搜索必须保留可信来源链接
- 复习采用三层教学

不写入也可以正常使用。
```

Before writing memory, show:

- exact content
- target memory file/system
- that skipping is safe

If the user declines, continue without memory.
