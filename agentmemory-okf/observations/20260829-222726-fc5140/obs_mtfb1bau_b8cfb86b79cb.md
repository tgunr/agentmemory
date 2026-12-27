---
type: FileRead
title: Read optimize skill dispatch reference
description: How /optimize surfaces via skill scanner and quick_commands
resource: agentmemory://observation/obs_mtfb1bau_b8cfb86b79cb
tags: ["slash command dispatch", "skill scanner", "quick_commands", "shlex.quote", "exec_cmd substitution", "fileread"]
timestamp: 2026-08-30T04:23:47.569098+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

Read the dispatch reference for the optimize skill. It documents dual dispatch (skill scanner plus quick_commands), a past incident where deleting the skill dir removed /optimize from the scanner, and a $1 substitution bug in quick_commands exec dispatch fixed by shlex.quote injection in gateway/run.py and cli.py.

## Facts
- /optimize available via two parallel paths: skill scanner (primary) and quick_commands (backup)
- Skill at ~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md with name: optimize registers /optimize in scanner
- config.yaml quick_commands.optimize points to python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"
- Engine script shared between classify and optimize skills at classify/scripts/optimize.py
- On 2026-08-13 commit 1c18b85 deleted optimize/ skill dir as redundant, causing /optimize to vanish from scanner
- Slash command requires SKILL.md with matching name field AND directory existence in ~/.hermes/skills/
- quick_commands type exec does not substitute $1 placeholder; sys.argv empty, script gets no prompt
- Root cause: gateway/run.py (async) and cli.py (sync) run exec_cmd verbatim without injecting user args
- Fix: substitute $1 and $@ with shlex.quote(user_args) before running exec_cmd in both dispatch paths
- Files patched: gateway/run.py and cli.py

## Concepts
- slash command dispatch
- skill scanner
- quick_commands
- shlex.quote
- exec_cmd substitution

## Files
- `references/dispatch.md`

_Importance: 6 · Confidence: 1_
