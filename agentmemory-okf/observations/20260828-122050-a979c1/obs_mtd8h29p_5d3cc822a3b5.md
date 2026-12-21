---
type: file_write
title: Wrote /tmp/final_check.sh verification script for projects skill
description: Bash script validating SKILL.md, scripts, /pu config, and verify harness
resource: agentmemory://observation/obs_mtd8h29p_5d3cc822a3b5
tags: ["Hermes skills", "cmd_use subcommand", "quick_commands configuration", "verification script", "bash scripting", "file_write"]
timestamp: 2026-08-28T17:36:31.162920+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

Created a final verification script that confirms the new `use` subcommand is documented in the projects SKILL.md, implemented as cmd_use in the main and all per-profile copies of projects.py, that the /pu quick command is configured, and that the verify_projects.py harness passes. This is the last validation step before declaring the projects skill change complete.

## Facts
- Created /tmp/final_check.sh (718 bytes), dirs_created true, verified true
- Script uses set -e and unsets HERMES_PROJECT_FILE
- Check 1: grep for "use <name>" in ~/.hermes/profiles/cc/skills/productivity/projects/SKILL.md
- Check 2: loops over ~/.hermes/skills/productivity/projects/scripts/projects.py and ~/.hermes/profiles/*/skills/productivity/projects/scripts/projects.py confirming "def cmd_use" in all 10 scripts
- Check 3: runs `hermes config get quick_commands.pu`
- Check 4: runs python3 ~/.hermes/profiles/cc/skills/productivity/projects/scripts/verify_projects.py
- Lint skipped: no linter for .sh files; resolved path /private/tmp/final_check.sh

## Concepts
- Hermes skills
- cmd_use subcommand
- quick_commands configuration
- verification script
- bash scripting

## Files
- `/tmp/final_check.sh`
- `/Users/Shared/.hermes/profiles/cc/skills/productivity/projects/SKILL.md`
- `/Users/Shared/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 4 · Confidence: 1_
