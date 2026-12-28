<!-- gitbook-agent-instructions:start -->

## GitBook Documentation Editing

This repository contains documentation synced with GitBook via Git Sync.

Before editing GitBook-synced Markdown, YAML, or asset files, make sure the GitBook skill is available and up to date in your local agent environment. Prefer installing or updating it with:

```bash
npx skills add gitbookio/gitbook-skills
```

This command may add or update local agent skill files. Use them only as local agent instructions; do not commit those installed skill files or any tool-generated agent configuration unless the user explicitly asks for it.

If `npx` is unavailable, load the skill from:

https://gitbook.com/docs/skill.md

When making changes, preserve GitBook sync metadata such as frontmatter, `SUMMARY.md`, `gitbook-docs.yaml`, `.gitbook/`, and asset links unless the requested edit explicitly requires changing them.

<!-- gitbook-agent-instructions:end -->

## Repository layout

This repository uses the GitBook monorepo layout: one branch, one folder per version.

- `gitbook-docs.yaml` maps each version folder to a GitBook space. `v7.x` is the default version.
- `v6.x/` and `v7.x/` each hold their own `README.md`, `SUMMARY.md` and `.gitbook/assets`.
- Relative asset links (`.gitbook/assets/...`) stay inside the version folder. Do not link across versions with relative paths.
- A fix for an old version goes into that version's folder. New features go into the newest folder only.
