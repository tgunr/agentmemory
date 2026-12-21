---
type: CommandRun
title: Verified file sync and mount type of ~/sources
description: Ran diff between ~/sources/hermes-knowledge and ~/.hermes copies, plus mount inspection
resource: agentmemory://observation/obs_muuvynjb_b09c367a7fb0
tags: ["file comparison", "symlink", "SMB mount", "smbfs", "commandrun"]
timestamp: 2026-10-05T06:45:50.373521+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

Executed a terminal command to compare model-selection-routing files between the sources directory and the .hermes skills directory, and to inspect the mount type of ~/sources. The diffs produced no output, indicating the files are identical. The mount inspection revealed ~/sources is a symlink to a Samba network share mounted at /Volumes/alpha.

## Facts
- diff -q between ~/sources/hermes-knowledge/.../router.py and ~/.hermes/.../router.py returned no differences
- diff -q between ~/sources/hermes-knowledge/.../models.yaml and ~/.hermes/.../models.yaml returned no differences
- ~/sources is a symlink to /Volumes/alpha/sources (lrwxr-xr-x, 22 bytes)
- /Volumes/alpha is mounted via smbfs (Samba) from //davec@SAMBA/alpha, mounted by davec

## Concepts
- file comparison
- symlink
- SMB mount
- smbfs

## Files
- `~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/models.yaml`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/models.yaml`
- `~/sources`

_Importance: 4 · Confidence: 1_
