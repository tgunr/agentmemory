---
type: file_edit
title: Bump DXF version to ensure color persistence
description: Updating dxf-colorize to handle AC1015/R2000 color limitations
resource: agentmemory://observation/obs_mumm8yiy_bdbab9bb8977
tags: ["DXF versioning", "ezdxf", "DXF group code 420", "AC1018", "AC1015", "file_edit"]
timestamp: 2026-09-29T11:51:45.607188+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 6
confidence: 1
---
# Summary

The script was modified to automatically upgrade the DXF version to AC1018 if an older version is detected. This prevents ezdxf from silently stripping true color information during the save process.

## Facts
- True color (DXF group code 420) is dropped by ezdxf on R2000 (AC1015) and older files.
- Upgrading dxfversion to 'AC1018' (R2004) preserves per-entity colors without changing geometry.
- The fix checks if doc.dxfversion is less than 'AC1018' before bumping.

## Concepts
- DXF versioning
- ezdxf
- DXF group code 420
- AC1018
- AC1015

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 6 · Confidence: 1_
