---
type: workflow
title: "<course> 笔记扩展工作流"
tags: [workflow, study-note-expander]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# 笔记扩展工作流

## 输入

用户提供课程/视频简短速记、关键词或章节片段。

## 输出

```text
concepts/<章节号>-<中文标题>.md
```

## 流程

```text
① 识别速记知识点
  -> ② 判断章节/主题归属
  -> ③ 查询必要来源
  -> ④ 扩展成完整笔记
  -> ⑤ 更新 index.md
  -> ⑥ 更新 knowledge-map.md
  -> ⑦ 更新 learning-log.md
  -> ⑧ 更新 CURRENT_STATE.md
  -> ⑨ 验证
```

## 规则

- 不把未生成章节写入 `index.md`。
- 不把未学习内容写成已掌握知识。
- 内容太少时先生成骨架或询问补充。
