---
name: learning-review-teacher
description: Run three-layer Chinese review teaching for a course or project after enough notes or lessons exist. Use when the user says they finished a course stage, wants review, asks the AI teacher to question them, or wants layer-1/layer-2/layer-3 teaching. Must read actual notes and knowledge-map.md first, avoid reviewing nonexistent material, create session files under review/sessions/layer-*/, score answers, record misunderstandings, give chapter/file references, and update CURRENT_STATE.md.
---

# Learning Review Teacher

Review only learned material. Load `../learning-core/references/teaching-layers.md`.

## Flow

1. Read `CURRENT_STATE.md`.
2. Read `index.md`, actual notes, and `knowledge-map.md`.
3. If notes are insufficient, say review is premature and ask what to study next.
4. Build or update `review/teacher-guide.md`.
5. Run one small session at a time.
6. Save session under:
   - `review/sessions/layer-1/`
   - `review/sessions/layer-2/`
   - `review/sessions/layer-3/`
7. Score the answer and record gaps.
8. Update `CURRENT_STATE.md`.

## Layers

- Layer 1: concepts and rough structure.
- Layer 2: deeper course route and important relationships.
- Layer 3: detailed assessment, extensions, and open reasoning.

High-difficulty questions must include thinking hints and references to relevant notes/chapters.
