---
type: file_edit
title: Add disk layout convention for child projects under parent projects/
description: Updated projects/SKILL.md to separate real child projects from parent scaffolding.
resource: agentmemory://observation/obs_mtd7aony_dc19a95618f1
tags: ["disk layout convention", "project scaffolding", "child project organization", "CLI parent/path caveat", "Markdown skill documentation", "file_edit"]
timestamp: 2026-08-28T17:03:33.978832+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 6
confidence: 1
---
# Summary

The skill documentation now codifies separating real child projects from a parent's generic scaffolding by placing them in a projects/ subfolder. It also records the path caveat and verification steps, reducing risk of mixed or overwritten project data. This keeps the parent workspace clean and clarifies CLI usage.

## Facts
- Patch adds a 'Disk Layout Convention' section to /Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md.
- When a parent has generic scaffolding such as design/, materials/, molds/, casts/, or photos/ plus its own AGENTS.md/notes, real child-project folders must be placed under a dedicated projects/ subfolder instead of the parent root.
- Example layout: parent AGENTS.md and notes/; parent design/ molds/ materials/ casts/ photos/; parent projects/ containing child-a/, child-b/, and child-c/.
- Create a child with path set to parent/projects/name; the --parent and --path options do not compose, per the Pitfalls caveat.
- After creation, confirm with tree and ls the parent directory that no real work was left at the parent root.
- Moving to an existing target folder remains refused to avoid clobbering existing work; pass --path to an explicit free location.

## Concepts
- disk layout convention
- project scaffolding
- child project organization
- CLI parent/path caveat
- Markdown skill documentation

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`

_Importance: 6 · Confidence: 1_
