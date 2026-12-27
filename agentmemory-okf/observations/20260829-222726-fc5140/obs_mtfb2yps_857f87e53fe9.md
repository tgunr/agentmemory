---
type: file_edit
title: Patched hermes-slash-command-dispatch SKILL.md to add internal-error guidance
description: Skill 'hermes-slash-command-dispatch' updated with new internal-error section and reference link
resource: agentmemory://observation/obs_mtfb2yps_857f87e53fe9
tags: ["slash command dispatch", "internal error diagnosis", "command.dispatch handler crash", "subprocess timeout handling", "gateway restart via launchctl", "file_edit"]
timestamp: 2026-08-30T04:25:04.572956+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

The SKILL.md for hermes-slash-command-dispatch was patched to document a new failure mode: a bare "internal error" from the desktop slash box indicates a handler crash rather than a script bug. The added guidance covers reproducing the exact desktop path in-process, two confirmed crashes in the command.dispatch type: exec branch (a NameError from missing global helper and an unhandled subprocess.TimeoutExpired), and the requirement to kickstart the long-running gateway via launchctl rather than killing it.

## Facts
- Skill patched: hermes-slash-command-dispatch, SKILL.md file, 1 replacement applied successfully
- Added note: bare "internal error" from slash box = handler crash, not script bug; reproduce via in-process command.dispatch call with session_id ""
- Two confirmed crashes in type: exec branch of command.dispatch (tui_gateway/methods_tools.py): (A) NameError '_substitute_quick_command_args' not defined — handler rebound onto server.py globals, import helper explicitly inside handler; (B) subprocess.TimeoutExpired — subprocess.run timeout=30 had no try/except, cold Ollama load blew past 30s; wrap and raise to 120s (patch applied 2026-08-29)
- Gateway is long-running; patched methods_tools.py needs launchctl kickstart of ai.hermes.gateway to take effect; do not kill gateway yourself
- Added reference link to references/internal-error.md
- Existing retained note: do NOT write $1 $2 $3 in config; dispatcher only expands $1 and $@; use "$@" for multi-arg slash commands

## Concepts
- slash command dispatch
- internal error diagnosis
- command.dispatch handler crash
- subprocess timeout handling
- gateway restart via launchctl

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
