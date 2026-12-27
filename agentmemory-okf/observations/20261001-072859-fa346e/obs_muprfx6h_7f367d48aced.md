---
type: Search
title: No Cura-style post-processing framework in PrusaSlicer
description: git grep for 'PostProcessing' and 'class Script' returned no matches in src/
resource: agentmemory://observation/obs_muprfx6h_7f367d48aced
tags: ["post-processing framework", "PrusaSlicer", "Cura", "Script base class", "search"]
timestamp: 2026-10-01T16:40:27.061741+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A search of the PrusaSlicer source tree for Cura-style post-processing artifacts (a 'PostProcessing' directory and a 'Script' base class) found nothing. This indicates PrusaSlicer does not share Cura's plugin/script-based post-processing framework.

## Facts
- Repository examined: /tmp/PS (PrusaSlicer)
- git grep -rln 'PostProcessing' -- 'src/' returned no files
- git grep -rn 'class Script' -- 'src/PostProcessing/*' returned no matches
- Conclusion: PrusaSlicer lacks Cura's post-processing Script framework

## Concepts
- post-processing framework
- PrusaSlicer
- Cura
- Script base class

## Files
- `src/`

_Importance: 4 · Confidence: 1_
