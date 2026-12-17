---
type: file_edit
title: Update DXF colorization knowledge base
description: Adding critical DXF version compatibility notes to SKILL.md
resource: agentmemory://observation/obs_mumm8yjh_2e0c68fa3257
tags: ["ezdxf", "DXF versioning", "AC1018", "true color group code 420", "file_edit"]
timestamp: 2026-09-29T11:51:45.626426+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

The documentation was updated to include a critical workaround for ezdxf colorization issues. Users must bump the DXF version to AC1018 to prevent per-entity colors from being silently dropped in older file formats.

## Facts
- DXF R2000 (AC1015) and older do not support true color (group code 420).
- ezdxf silently drops per-entity colors on older versions, resulting in black outlines.
- Resolution: Set `doc.dxfversion = 'AC1018'` before coloring for older sources.

## Concepts
- ezdxf
- DXF versioning
- AC1018
- true color group code 420

## Files
- `/Users/davec/.hermes/skills/dxf-colorize/SKILL.md`

_Importance: 5 · Confidence: 1_
