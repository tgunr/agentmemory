---
type: file_edit
title: Update project-new skill guidelines
description: Refining project creation protocols and cloud migration rules
resource: agentmemory://observation/obs_mwz8vm1a_dc0960ab86f5
tags: ["project scaffolding", "cloud migration safety", "stateful project creation", "file_edit"]
timestamp: 2026-11-27T17:17:52.846624+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 6
confidence: 1
---
# Summary

The 'project-new' skill guidelines were patched to increase precision in project scaffolding and prevent silent cloud migrations. This ensures the system waits for all necessary parameters before executing filesystem operations.

## Facts
- Added requirement for scaffold preference to be collected during clarify calls.
- Enforced strict adherence to scaffold=no, preventing creation of work/, assets/, and notes/ directories.
- Mandated explicit user consent before migrating projects to/from iCloud or Nextcloud.

## Concepts
- project scaffolding
- cloud migration safety
- stateful project creation

_Importance: 6 · Confidence: 1_
