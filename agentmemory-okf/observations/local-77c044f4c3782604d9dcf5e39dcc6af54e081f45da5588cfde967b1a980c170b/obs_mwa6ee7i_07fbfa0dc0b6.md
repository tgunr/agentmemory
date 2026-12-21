---
type: file_write
title: git-workflows skill patched; references/submodules.md created
description: skill_manage applied 5 operations: 4 patches to git-workflows plus a new references/submodules.md file
resource: agentmemory://observation/obs_mwa6ee7i_07fbfa0dc0b6
tags: ["git submodules", "gitlinks", ".gitmodules", "skill_manage", "Hermes skill standards", "file_write"]
timestamp: 2026-11-10T04:14:15.915600+00:00
source: agentmemory
session_id: local-77c044f4c3782604d9dcf5e39dcc6af54e081f45da5588cfde967b1a980c170b
importance: 5
confidence: 1
---
# Summary

The git-workflows skill was updated via skill_manage to add comprehensive submodule triage, conversion, and de-submoduling guidance, including a new references/submodules.md file. The patches insert submodule references throughout the skill and add a dedicated section on diagnosing submodule sprawl, repairing mappings, and folding submodules back. Lint flags missing metadata and a missing trigger section as advisory conventions, not blockers.

## Facts
- 5 operations applied to the git-workflows skill; all succeeded
- 4 patch operations added references to references/submodules.md and expanded submodule diagnosis/convert/fold-in guidance
- 1 write_file operation created references/submodules.md with absorbed-vs-nested repo probing, gitlink/gitmodule repair rules, and bulk shell commands
- Lint warning: body references references/submodules.md which did not exist at patch time
- Lint warnings on submodules.md: missing frontmatter version/author/license, missing hermes.tags and hermes.related_skills, missing '## When to Use' section
- Submodule guidance covers .gitmodules, 160000 gitlinks, unpushed=0 gating, .git file vs directory, and SMB mount performance

## Concepts
- git submodules
- gitlinks
- .gitmodules
- skill_manage
- Hermes skill standards

## Files
- `git-workflows`
- `references/submodules.md`

_Importance: 5 · Confidence: 1_
