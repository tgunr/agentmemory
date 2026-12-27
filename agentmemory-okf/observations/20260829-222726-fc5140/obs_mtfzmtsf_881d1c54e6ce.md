---
type: file_edit
title: Updated optimize SKILL procedure for script-driven apply
description: Modified the autonomous-ai-agents optimize skill to delegate save and prompt logic to optimize.py
resource: agentmemory://observation/obs_mtfzmtsf_881d1c54e6ce
tags: ["autonomous AI agents skill", "optimize prompt workflow", "MCP server enable/disable apply", "permanent server enforcement", "profile config precedence", "file_edit"]
timestamp: 2026-08-30T15:52:22.090798+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 7
confidence: 1
---
# Summary

The optimize skill documentation was updated so the agent does not reimplement suggestion handling. The new procedure relies on optimize.py to save the latest suggestion and ask for acceptance, with a permanent-agentmemory rule and active-profile config resolution preventing silent or invalid applies.

## Facts
- Replaced the manual show/ask/apply steps in /Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md with instructions to use optimize.py's built-in save and prompt behavior.
- optimize.py saves the prompt and suggestion to profiles/<active>/.optimize_last.json so the suggestion survives the producing session; interactive shells ask apply/modify/reject, while non-interactive chat slash boxes print and save the suggestion for a follow-up apply.
- Apply paths remain gated behind accept: interactive apply lets the script write flags, and chat-box follow-ups use optimize.py --apply-last; --last only shows the saved suggestion and --apply classifies and applies in one go.
- The skill enforces a permanent-server rule: agentmemory is the only permanent server, and apply_classify.py uses PERMANENT_SERVERS with agentmemory force-enabled and excluded from the disable sweep; other servers must not be added unless the user promotes them.
- apply_classify.py resolves MCP config to the active profile's config.yaml rather than root ~/.hermes/config.yaml because the desktop MCP panel reads profile config; precedence is HERMES_PROFILE, HERMES_HOME-in-profile, profiles/<default>/config.yaml, then root fallback.

## Concepts
- autonomous AI agents skill
- optimize prompt workflow
- MCP server enable/disable apply
- permanent server enforcement
- profile config precedence

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 7 · Confidence: 1_
