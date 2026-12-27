---
type: CommandRun
title: DXF skill creation failed — description exceeds 60-char limit
description: skill_manage create on 'dxf-vector-files' rejected; batch rolled back
resource: agentmemory://observation/obs_muiwcmvu_c93af5e4f289
tags: ["skill management", "DXF", "ezdxf", "CAD vector files", "description length limit", "batch rollback", "commandrun"]
timestamp: 2026-09-26T21:23:28.598618+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

A skill_manage create operation for the dxf-vector-files skill was rejected because the YAML frontmatter description was 156 characters, exceeding the 60-character system-prompt budget. The entire batch was rolled back with no skills created. The skill body contains detailed guidance on inspecting, recoloring, and transforming DXF vector drawings with ezdxf, including entity surveying, per-entity colorization, preview rendering, and non-destructive output rules.

## Facts
- Skill name: dxf-vector-files, category: software-development, version: 1.0.0
- Description was 156 characters; new skills must fit a 60-character system-prompt budget (one sentence, trigger first, ends with period)
- Error: batch aborted, all touched skills rolled back, failed_index: 0, completed_before_failure: 0
- Skill author: hermes-curator, license: MIT, tags: [dxf, ezdxf, cad, vector, colorize, preview]
- Related skills: openscad-printable, openscad-cad
- Chat uploads of DXF land in /Users/davec/.hermes/images/ under an image extension regardless of true file type

## Concepts
- skill management
- DXF
- ezdxf
- CAD vector files
- description length limit
- batch rollback

## Files
- `/Users/davec/.hermes/images/`

_Importance: 5 · Confidence: 1_
