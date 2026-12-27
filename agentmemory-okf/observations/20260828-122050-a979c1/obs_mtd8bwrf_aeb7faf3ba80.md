---
type: CommandRun
title: verify_projects.py full verification run
description: All 126 checks passed across 9 scripts
resource: agentmemory://observation/obs_mtd8bwrf_aeb7faf3ba80
tags: ["project verification", "integration tests", "commandrun"]
timestamp: 2026-08-28T17:32:30.743918+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 6
confidence: 1
---
# Summary

The full project verification script ran successfully with all 126 checks passing across 9 scripts, covering three projects (ranch, shop, systems) and validating folder structure, guard logic, relocation, and YAML export datetime handling.

## Facts
- Command: unset HERMES_PROJECT_FILE; python3 ~/.hermes/profiles/cc/skills/productivity/projects/scripts/verify_projects.py
- Exit code: 0
- Result: 126/126 checks passed across 9 script(s)
- Verified projects include ranch, shop, systems with checks for coins folder, tree uv+coins, tree legend, cycle/self-parent/missing-parent guards, relocated path, folder migration, and export yaml datetime

## Concepts
- project verification
- integration tests

## Files
- `~/.hermes/profiles/cc/skills/productivity/projects/scripts/verify_projects.py`

_Importance: 6 · Confidence: 1_
