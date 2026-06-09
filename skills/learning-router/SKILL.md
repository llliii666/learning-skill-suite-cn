---
name: learning-router
description: Route Chinese learning requests inside an existing learning workspace. Use for learning-intent requests, continuing from CURRENT_STATE.md, choosing a roadmap path, selecting a course/module, expanding brief notes, starting review, or learning a project. It reads CURRENT_STATE.md, classifies the stage and task type, updates learning-brief.md, and dispatches to learning-roadmap, learning-course, learning-note-expander, learning-review-teacher, or learning-project.
---

# Learning Router

Route the request. Load `../learning-core/references/state-machine.md` and `workspace-contract.md`.

## Steps

1. Locate the active workspace or course/project folder.
2. Read the nearest `CURRENT_STATE.md`.
3. Classify stage:
   - `workspace-init`
   - `roadmap-discovery`
   - `roadmap-selection`
   - `course-init`
   - `note-capture`
   - `review`
4. Classify task:
   - roadmap
   - course
   - project
   - note
   - review
   - exam
   - interview
   - research
5. Dispatch:
   - broad learning target -> `learning-roadmap`
   - selected course/module -> `learning-course`
   - brief notes -> `learning-note-expander`
   - review request -> `learning-review-teacher`
   - repo/project path or URL -> `learning-project`
6. Update `CURRENT_STATE.md` after any state-changing write.

## Critical Boundary

The trigger is the learning intent phrase such as `我要学习`, `我想学`, or `开始学`. The following topic is a target parameter, not the trigger itself.
