---
type: FileRead
title: Read SKILL.md for troubleshooting documentation
description: Extracting debugging steps for Hermes cron and script errors
resource: agentmemory://observation/obs_mxommmh0_80ea0453807f
tags: ["Hermes cron", "profile retirement", "absolute path vs relative path", "agent-mode job failure", "working directory (cwd)", "fileread"]
timestamp: 2026-12-15T11:37:02.532785+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The agent read a portion of the SKILL.md documentation to understand how to resolve specific Hermes system errors. This includes troubleshooting retired profiles, script execution failures, and agent-mode job failures related to relative working directories.

## Facts
- Error code 127/No such file or directory often occurs when a script execs into a retired profile moved to ~/.hermes/_retired/.
- To fix retired profile scripts: recover from _retired, move to ~/.hermes/scripts/ with helper files, and avoid relative wrappers.
- Agent-mode jobs fail with `invalid_params field=cwd` if `workdir` is missing and `TERMINAL_CWD` in the Hermes env file is a relative path (e.g., '.').
- Fix for `cwd` error: Use `hermes cron edit <job_id> --workdir /absolute/path` instead of changing global env files.

## Concepts
- Hermes cron
- profile retirement
- absolute path vs relative path
- agent-mode job failure
- working directory (cwd)

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-cron/SKILL.md`

_Importance: 5 · Confidence: 1_
