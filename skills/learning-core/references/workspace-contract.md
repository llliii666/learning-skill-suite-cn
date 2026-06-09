# Workspace Contract

Default workspace:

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

Route folder:

```text
routes/<route-slug>/
  CURRENT_STATE.md
  learning-brief.md
  roadmap.md
  selected-path.md
  sources.md
  projects.md
  progress.md
```

Course folder:

```text
courses/<course-slug>/
  CURRENT_STATE.md
  learning-brief.md
  WORKFLOW.md
  index.md
  knowledge-map.md
  sources.md
  learning-log.md
  concepts/
  review/
    teacher-guide.md
    sessions/
      layer-1/
      layer-2/
      layer-3/
```

Project folder:

```text
projects/<project-slug>/
  CURRENT_STATE.md
  learning-brief.md
  source-map.md
  learning-map.md
  file-priority.md
  sources.md
  lessons/
  exercises/
  review/
    teacher-guide.md
    sessions/
      layer-1/
      layer-2/
      layer-3/
```

Rules:

- Folder slugs use English or ASCII-safe names.
- Chapter/topic note filenames may use Chinese.
- `CURRENT_STATE.md` is required for cross-dialog handoff.
- `index.md` indexes only real files.
- Update logs and state after every write.
