---
type: FileRead
title: Skill reference: /optimize dispatch paths and cleanup pitfall
description: Documentation for how /optimize is exposed and why removing its skill directory broke scanner registration
resource: agentmemory://observation/obs_mt32n4ll_ab3a81d344f5
tags: ["slash command dispatch", "skill scanner", "quick_commands", "Hermes skills", "Python script invocation", "fileread"]
timestamp: 2026-08-21T14:55:34.662469+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 7
confidence: 1
---
# Summary

The reference explains the dual dispatch paths for /optimize and the implementation shared with the classify skill. It documents a past cleanup that removed the skill directory and broke scanner visibility, making the directory a required part of keeping /optimize in the command catalog.

## Facts
- /optimize is available through the skill scanner and a quick_commands fallback.
- The optimize skill is at ~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md with name: optimize; agent.skill_commands.scan_skill_commands() registers it as /optimize.
- config.yaml defines quick_commands.optimize to run python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1" with type exec.
- The implementation engine is classify/scripts/optimize.py, shared by the classify and optimize skills; the SKILL.md is the slash-command surface.
- Verification includes running the script directly with a prompt, checking /optimize in scan_skill_commands(), and checking the chat catalog via the Hermes gateway and /commands.
- On 2026-08-13 commit 1c18b85 deleted the optimize skill directory as redundant cleanup; the scanner stopped registering /optimize and it vanished from the slash command catalog.
- Scanner visibility requires an optimize SKILL.md with a matching name and an existing directory under ~/.hermes/skills/; quick_commands is necessary but not sufficient.

## Concepts
- slash command dispatch
- skill scanner
- quick_commands
- Hermes skills
- Python script invocation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/references/dispatch.md`

_Importance: 7 · Confidence: 1_
