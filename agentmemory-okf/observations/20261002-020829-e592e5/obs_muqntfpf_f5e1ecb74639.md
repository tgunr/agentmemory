---
type: CommandRun
title: Created two cc-profile Hermes projects for 3D printing shop
description: Project registration for /Volumes/projects/3D and SharpWheel subfolder
resource: agentmemory://observation/obs_muqntfpf_f5e1ecb74639
tags: ["Hermes project management", "profile cc", "commandrun"]
timestamp: 2026-10-02T07:46:45.311789+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

Two Hermes projects were registered under the cc profile for the 3D printing shop workspace, one covering the whole 3D directory and one scoped to the SharpWheel subfolder. SQLite verification confirmed both records persisted with expected ids, slugs, names, and primary paths.

## Facts
- Created project "shop_3d-prints" (id p_49e576ff) with primary path /Volumes/projects/3D under profile cc
- Created project "shop_3d-prints-sharpwheel" (id p_927cd57e) with primary path /Volumes/projects/3D/SharpWheel under profile cc
- Verified both projects exist in ~/.hermes/profiles/cc/projects.db with correct slugs and primary paths

## Concepts
- Hermes project management
- profile cc

## Files
- `~/.hermes/profiles/cc/projects.db`

_Importance: 4 · Confidence: 1_
