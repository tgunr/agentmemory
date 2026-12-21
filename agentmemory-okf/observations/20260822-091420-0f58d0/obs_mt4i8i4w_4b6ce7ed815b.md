---
type: discovery
title: /optimize slash command dispatch mechanics and $1 substitution bug
description: references/dispatch.md skill view output
resource: agentmemory://observation/obs_mt4i8i4w_4b6ce7ed815b
tags: ["slash command dispatch", "skill scanner", "quick_commands exec", "shlex.quote argument substitution", "discovery"]
timestamp: 2026-08-22T14:59:52.396263+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 7
confidence: 1
---
# Summary

Observed documentation explaining how /optimize is dispatched through the skill scanner and quick_commands fallback, including two pitfalls: removing the skill directory hides the command from the scanner, and $1 is never substituted with the user's prompt in exec_cmd paths. The fix requires patching gateway/run.py and cli.py to inject shlex.quote(user_args) for $1/$@ placeholders.

## Facts
- /optimize is dispatched via two paths: skill scanner (primary) at ~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md with name: optimize, and quick_commands (backup) in config.yaml
- The shared engine script is ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py, used by both classify and optimize skills
- Commit 1c18b85 (2026-08-13) deleted the optimize/ skill directory, causing /optimize to vanish from the slash command catalog because the scanner requires a skill directory with SKILL.md and matching name: field
- quick_commands entry alone is necessary but not sufficient for scanner visibility
- $1/$@ placeholders in quick_commands type: exec are not substituted with user args; gateway/run.py and cli.py run exec_cmd verbatim via create_subprocess_shell / subprocess.run(shell=True)
- Fix: substitute $1 and $@ with shlex.quote(user_args) before running exec_cmd in both gateway/run.py and cli.py

## Concepts
- slash command dispatch
- skill scanner
- quick_commands exec
- shlex.quote argument substitution

## Files
- `references/dispatch.md`
- `gateway/run.py`
- `cli.py`
- `~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 7 · Confidence: 1_
