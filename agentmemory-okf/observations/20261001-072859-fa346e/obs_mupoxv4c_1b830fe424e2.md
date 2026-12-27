---
type: CommandRun
title: Inspected Emboss directory for hole/even-odd handling
description: No matching even-odd/hole patterns found in C++ sources
resource: agentmemory://observation/obs_mupoxv4c_1b830fe424e2
tags: ["even-odd fill rule", "hole handling", "commandrun"]
timestamp: 2026-10-01T15:30:25.353471+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 2
confidence: 1
---
# Summary

The command checked the Slic3r/Biz/Emboss directory and searched its C++ files for even-odd or hole-related handling. No matching patterns were reported, so either the directory is absent/empty or the relevant logic is elsewhere.

## Facts
- Command ran in /tmp/PS.
- ls output for src/slic3r-biz/src/Slic3r/Biz/Emboss/ was suppressed.
- grep for evenodd, even_odd, fill-rule, fill_rule, or hole in *.cpp returned no matches.

## Concepts
- even-odd fill rule
- hole handling

## Files
- `src/slic3r-biz/src/Slic3r/Biz/Emboss/`

_Importance: 2 · Confidence: 1_
