# Validation Checks

Run the relevant checks before reporting completion.

Workspace:

- required directories exist
- `CURRENT_STATE.md` exists
- `_meta/source-policy.md` exists

Course:

- `WORKFLOW.md` exists
- `index.md` only links real notes
- `knowledge-map.md` does not claim unlearned content
- `learning-log.md` updated
- `review/teacher-guide.md` placeholder unless review started

Note:

- frontmatter has type/title/tags/created/updated/sources
- note file exists and is non-empty
- index link points to existing note
- state updated

Sources:

- url
- type
- credibility
- used_for
- checked_at

Project:

- source map is evidence-grounded
- storage mode was confirmed
- no uninspected behavior is claimed
