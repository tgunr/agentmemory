---
type: CommandRun
title: Git show latest commit: XMP sidecar naming fix
description: Commit 1654df0 on imgtagplus main branch
resource: agentmemory://observation/obs_muwg74ad_00289642cbf6
tags: ["XMP sidecar", "legacy migration", "file naming", "backward compatibility", "commandrun"]
timestamp: 2026-10-06T09:00:03.826968+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 6
confidence: 1
---
# Summary

Latest commit changes XMP sidecar naming to use the full filename including extension, preventing collisions between assets that share a stem but differ in extension. Read path retains backward compatibility by falling back to legacy stem-only sidecars, and write path merges legacy tags for migration. AGENTS.md and CLASSIFICATION docs were also added/updated.

## Facts
- Commit 1654df07f68febc95c7c8ee493a84a56f046f72d by Dave Carlton, dated 2026-10-06 03:59:56 -0500
- Sidecars now named from full filename: panel.png writes panel.png.xmp instead of panel.xmp
- Assets differing only by extension no longer share one sidecar
- resolve_xmp_path falls back to legacy stem-only sidecar on read when canonical sidecar absent
- write_xmp merges legacy tags during migration
- Tests updated with new coverage for independence and fallback
- AGENTS.md added as agent context file
- docs/CLASSIFICATION.md updated
- Working tree clean (git status --short produced no output)

## Concepts
- XMP sidecar
- legacy migration
- file naming
- backward compatibility

## Files
- `AGENTS.md`
- `docs/CLASSIFICATION.md`

_Importance: 6 · Confidence: 1_
