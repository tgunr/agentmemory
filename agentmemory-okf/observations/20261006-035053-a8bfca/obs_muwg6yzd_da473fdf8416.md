---
type: CommandRun
title: Git commit: XMP sidecar naming fix with legacy migration
description: Branch feature/classification, commit 1654df0
resource: agentmemory://observation/obs_muwg6yzd_da473fdf8416
tags: ["XMP sidecar", "legacy migration fallback", "file naming convention", "commandrun"]
timestamp: 2026-10-06T08:59:56.950483+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 7
confidence: 1
---
# Summary

Committed a fix changing XMP sidecar naming to use the full filename (e.g., panel.png.xmp) instead of stem-only (panel.xmp), preventing assets differing only by extension from sharing one sidecar. Includes read-time fallback to legacy stem-only sidecars and merge-on-write migration, plus updated tests and a new AGENTS.md context file.

## Facts
- Commit hash 1654df0 on branch feature/classification
- 20 files changed, 448 insertions(+), 39 deletions(-)
- New file AGENTS.md created (agent context file)
- Sidecars now named from full filename: panel.png writes panel.png.xmp instead of panel.xmp
- resolve_xmp_path falls back to legacy <stem>.xmp on read when canonical sidecar absent
- write_xmp merges legacy tags during migration
- Tests updated with new coverage for independence and fallback

## Concepts
- XMP sidecar
- legacy migration fallback
- file naming convention

## Files
- `AGENTS.md`

_Importance: 7 · Confidence: 1_
