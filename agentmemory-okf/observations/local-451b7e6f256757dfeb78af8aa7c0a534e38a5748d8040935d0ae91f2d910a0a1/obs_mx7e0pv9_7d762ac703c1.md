---
type: Error
title: Failed to create 'xtool-material-merge' skill
description: Frontmatter validation error during skill creation
resource: agentmemory://observation/obs_mx7e0pv9_7d762ac703c1
tags: ["YAML frontmatter", "xTool Studio .mxs", "skill creation", "material merging", "error"]
timestamp: 2026-12-03T10:03:58.581320+00:00
source: agentmemory
session_id: local-451b7e6f256757dfeb78af8aa7c0a534e38a5748d8040935d0ae91f2d910a0a1
importance: 5
confidence: 1
---
# Summary

An attempt to create a new skill called 'xtool-material-merge' failed because the required 'name' field was missing from the content's frontmatter. This resulted in a batch abort and a rollback of all touched skills.

## Facts
- Operation: create on 'xtool-material-merge'
- Error message: Frontmatter must include 'name' field.
- The tool input attempted to define a skill for merging xTool Studio .mxs material exports.
- The provided content contained a description but lacked the required 'name' field in its YAML frontmatter.

## Concepts
- YAML frontmatter
- xTool Studio .mxs
- skill creation
- material merging

## Files
- `xtool-material-merge`

_Importance: 5 · Confidence: 1_
