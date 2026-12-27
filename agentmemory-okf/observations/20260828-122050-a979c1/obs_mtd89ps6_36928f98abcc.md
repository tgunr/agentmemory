---
type: FileRead
title: Multi-profile propagation reference for projects skill
description: Documents replicated projects.py copies and update procedure
resource: agentmemory://observation/obs_mtd89ps6_36928f98abcc
tags: ["multi-profile propagation", "projects skill", "stale copies", "dangling symlink", "HERMES_PROJECT_FILE", "fileread"]
timestamp: 2026-08-28T17:30:48.388093+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

Read the reference documenting that projects.py is duplicated across Hermes profiles and must be manually propagated. It specifies copy locations, the verification workflow, and gotchas involving stale copies, divergent forks, broken symlinks, and persistent test environment variables.

## Facts
- projects.py and the projects skill are replicated per profile, not shared; edits do not propagate automatically.
- Copies live at ~/.hermes/profiles/<name>/skills/productivity/projects/scripts/projects.py for ai, cc, default, develop, ollama, personal, pveroot, ranch, and shop.
- Profiles without the per-profile skill fall back to global ~/.hermes/skills/productivity/projects, which may not exist.
- Per-profile projects.yaml registries are independent.
- Propagation procedure: edit canonical cc copy, run python3 scripts/verify_projects.py, copy projects.py to all other profiles with the skill, create missing skills from cc, then rerun verifier.
- Overwrite only scripts/projects.py; do not overwrite SKILL.md or references unless intended.
- ai and develop have divergent SKILL.md files using a Desktop-sidebar/SQLite projects.db model; only append a hierarchy commands addendum there.
- A profile skills/productivity/projects path can be a dangling symlink, causing mkdir ENOENT; remove symlink before creating a real directory.
- HERMES_PROJECT_FILE can linger in the shell and redirect later real runs to a temp registry.
- verify_projects.py auto-discovers all profile copies via glob and leaves no temp traces.

## Concepts
- multi-profile propagation
- projects skill
- stale copies
- dangling symlink
- HERMES_PROJECT_FILE

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/references/multi-profile-propagation.md`

_Importance: 5 · Confidence: 1_
