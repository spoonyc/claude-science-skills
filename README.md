# Claude Science Skills

A personal Claude Science marketplace mirroring the 215 skills installed in
Claude Code:

- `claude-science-skills`: 214 skills bundled in this repository.
- `gorden-ppt-skill`: fetched from the
  [author's repository](https://github.com/GordenSun/GordenPPTSkill) to respect
  its redistribution terms and keep this marketplace below the Claude Science
  import size limit.

## Import

In Claude Science, open **Settings → Skills → Import from GitHub**, enter
`https://github.com/spoonyc/claude-science-skills`, preview the marketplace, and
import both entries.

## Packaging notes

Generated dependencies, VCS metadata, caches, and local environment files are
not bundled. Two optional asset libraries in `ppt-master` are also omitted:

- `references/ai-image-comparison`
- `templates/icons`

Install a skill's declared runtime dependencies when its workflow requires
them.
