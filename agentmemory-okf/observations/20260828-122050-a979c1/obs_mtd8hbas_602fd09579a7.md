---
type: CommandRun
title: Final verification of `projects.py use` command across all skill profiles
description: 126/126 checks passed; all 10 script copies plus /pu config verified
resource: agentmemory://observation/obs_mtd8hbas_602fd09579a7
tags: ["Hermes skills", "skill profile replication", "CLI subcommand implementation (cmd_use)", "command shortcut config (/pu)", "verification harness", "commandrun"]
timestamp: 2026-08-28T17:36:42.865939+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 6
confidence: 1
---
# Summary

The final check script confirmed the new `use` subcommand is fully rolled out: SKILL.md documents it, all 10 duplicated copies of projects.py in the personal skill directory and 9 profile skill directories define `cmd_use`, and the /pu shortcut config invokes it correctly. The verification harness reported 126/126 checks passing, so the feature rollout is complete and consistent across profiles.

## Facts
- Ran `bash /tmp/final_check.sh`, exit code 0
- SKILL.md documents the 'use' subcommand — OK
- All 10 script copies contain `cmd_use` (OK): ~/.hermes/skills/productivity/projects/scripts/projects.py and the same path under profiles ai, cc, default, develop, ollama, personal, ranch, shop, systems
- /pu config is present with type: exec and command: `python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use "$1"`
- Final verify harness: VERIFICATION: 126/126 checks passed across 9 script(s)
- No errors reported (error: null)

## Concepts
- Hermes skills
- skill profile replication
- CLI subcommand implementation (cmd_use)
- command shortcut config (/pu)
- verification harness

## Files
- `/tmp/final_check.sh`
- `/Users/davec/.hermes/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/ai/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/default/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/develop/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/ollama/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/personal/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/ranch/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/shop/skills/productivity/projects/scripts/projects.py`
- `/Users/davec/.hermes/profiles/systems/skills/productivity/projects/scripts/projects.py`

_Importance: 6 · Confidence: 1_
