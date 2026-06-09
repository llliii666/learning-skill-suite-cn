# Learning Skill Suite CN

一套面向中文学习者的 Markdown-first 学习 skill 套件。

它帮助 AI Agent 把“我要学习……”这类模糊学习目标，转化为可持续维护的学习工作区：先建立目录和状态，再搜索路线、选择路径、创建课程笔记结构、扩展速记笔记，最后进入分层复习。

## 适合什么场景

- “我要学习 AI，偏应用”
- “我想学计算机网络”
- “开始学操作系统”
- “这是我看视频时记的速记，帮我整理”
- “我学完这些笔记了，开始复习”
- “帮我学习这个 GitHub 项目”

## 核心特点

- **中文学习者优先**：说明、笔记、授课、评分默认使用简体中文。
- **Markdown-first**：默认生成本地 Markdown 文件，适合 GitHub、Obsidian、VS Code、Notion 导入和各种本地 Agent。
- **不绑定平台**：Codex、Claude Code、Gemini CLI、DeepSeek-TUI、Reasonix 等都可以读取同一套文件结构。
- **状态可接力**：`CURRENT_STATE.md` 让新窗口或新 Agent 快速知道当前学习进度。
- **速记可扩展**：`WORKFLOW.md` 规定如何把简短视频笔记扩展成完整章节笔记。
- **来源可信**：路线、课程和项目推荐要求保留 `sources.md`，记录链接、可信度和检查日期。
- **复习分层**：三层教学从概念结构到知识路线，再到细致考察和拓展。

## 包含的 skills

```text
skills/
  learning-core/
  learning-init/
  learning-router/
  learning-roadmap/
  learning-course/
  learning-note-expander/
  learning-review-teacher/
  learning-project/
```

## 工作区结构

默认学习工作区：

```text
learning-workspace/
  README.md
  CURRENT_STATE.md
  _meta/
    workspace-schema.md
    source-policy.md
    artifact-manifest.md
  routes/
  courses/
  projects/
```

课程目录示例：

```text
courses/computer-networks/
  CURRENT_STATE.md
  learning-brief.md
  WORKFLOW.md
  index.md
  knowledge-map.md
  sources.md
  learning-log.md
  concepts/
  review/
```

## 关键原则

- `index.md` 只索引真实存在的笔记，不预填不存在的章节。
- `knowledge-map.md` 默认从已生成笔记中提炼，不把未学内容写成已掌握。
- `WORKFLOW.md` 可在课程初始化时创建，因为它只是未来笔记生成规则。
- `CURRENT_STATE.md` 是目录状态文件，不是 Agent 记忆文件。
- 不创建 `LEARNING_MEMORY.md`。
- 写入任何 Agent 记忆前必须先询问用户。

## 使用方式

把本仓库的 `skills/` 目录安装到你的 Agent skill 目录，或让 Agent 读取对应 `SKILL.md`。

首次使用时可以说：

```text
我要学习 AI，偏应用
```

Agent 应当：

1. 识别“我要学习”为学习触发。
2. 识别“AI，偏应用”为目标。
3. 初始化或复用学习工作区。
4. 搜索候选学习路径。
5. 等你选择路径后再创建课程或项目结构。

## 发布状态

当前版本是最小可用发布包，重点覆盖：

- 工作区初始化
- 路由与状态机
- 课程壳创建
- 速记扩展工作流
- 来源记录规范
- 项目学习结构
- 三层复习协议

后续可继续增加验证脚本、更多模板和针对不同 Agent 的安装说明。
