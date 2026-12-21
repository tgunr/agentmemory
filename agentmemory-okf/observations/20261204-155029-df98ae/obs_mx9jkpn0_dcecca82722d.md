---
type: file_write
title: Created svg-cut-screen CNC/CAM skill via skill_manage
description: Skill created successfully with advisory lint warnings only
resource: agentmemory://observation/obs_mx9jkpn0_dcecca82722d
tags: ["SVG CNC cut screening", "skill_manage", "frontmatter metadata", "Shapely contour validation", "file_write"]
timestamp: 2026-12-04T22:15:01.836525+00:00
source: agentmemory
session_id: 20261204_155029_df98ae
importance: 5
confidence: 1
---
# Summary

A new CNC/CAM skill named svg-cut-screen was created through skill_manage. It defines screening rules for SVG artwork intended for CNC or laser cutting, including geometry parsing, contour validation, XML content inspection, peer matching, and manifest verification. The write succeeded, but five advisory lint warnings were emitted about missing metadata conventions and a missing 'When to Use' section; these do not block the operation.

## Facts
- Tool: skill_manage, action: create, category: cnc-cam, name: svg-cut-screen
- Result: success true, operations_applied: 1, no errors
- Skill covers SVG geometry parsing (svgelements), Shapely closed-contour checks, raw XML red-flag inspection, raster peer matching by exact case-sensitive stem, and manifest SHA256 re-verification
- Lint warnings (advisory, not blockers): missing frontmatter version, author, license; missing metadata.hermes.tags and related_skills; missing '## When to Use' section
- Tool call ID: call_aa6b749bf35a4ea08cb0895e4d085717; task ID: sa-1-fa14f4a4

## Concepts
- SVG CNC cut screening
- skill_manage
- frontmatter metadata
- Shapely contour validation

## Files
- `svg-cut-screen`

_Importance: 5 · Confidence: 1_
