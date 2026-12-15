---
type: CommandRun
title: List projects and explore /Volumes/projects
description: Querying SQLite database and listing filesystem directories
resource: agentmemory://observation/obs_mx7xdtjq_a38c6c2bc767
tags: ["SQLite database", "filesystem enumeration", "project metadata", "commandrun"]
timestamp: 2026-12-03T19:06:02.582924+00:00
source: agentmemory
session_id: local-cb212946d71af3d4dcf4524fda1a6e43f67f5c8d0f6b20c9393ef26e6d0f7289
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to retrieve a list of active projects from the local Hermes SQLite database and simultaneously listed the contents of the /Volumes/projects/ mount point. This provides a mapping between logical project slugs and their physical filesystem locations.

## Facts
- SQLite database located at ~/.hermes/projects.db contains project metadata.
- Projects include: ctc, dxf, designs, develop, equipment, factor, hermes, ideas, multiboard, openwarp, software, website, imgtagplus.
- /Volumes/projects/ contains various subdirectories such as 3D, Acrylic, B52, CNC, CTC, and others.

## Concepts
- SQLite database
- filesystem enumeration
- project metadata

## Files
- `~/.hermes/projects.db`
- `/Volumes/projects/`

_Importance: 3 · Confidence: 1_
