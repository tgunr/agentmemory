---
type: CommandRun
title: Listed skill SKILL.md files in Hermes directory
description: Terminal find command in ~/.hermes/skills
resource: agentmemory://observation/obs_mtbh5gup_762e0dd9fab0
tags: ["Hermes skills", "SKILL.md documentation", "file discovery", "commandrun"]
timestamp: 2026-08-27T12:03:54.366093+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to inventory all SKILL.md definition files in the Hermes skills directory. The search returned eight skill files covering computer-use, diy, dogfood, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, and yuanbao. This lists the available skill documentation in the local Hermes installation.

## Facts
- Executed: find ~/.hermes/skills -maxdepth 2 -name 'SKILL.md' | sort
- Found 8 SKILL.md files under /Users/davec/.hermes/skills/
- Command completed with exit code 0 and no error

## Concepts
- Hermes skills
- SKILL.md documentation
- file discovery

## Files
- `/Users/davec/.hermes/skills/computer-use/SKILL.md`
- `/Users/davec/.hermes/skills/diy/SKILL.md`
- `/Users/davec/.hermes/skills/dogfood/SKILL.md`
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`
- `/Users/davec/.hermes/skills/name-assistant/SKILL.md`
- `/Users/davec/.hermes/skills/project-name-master/SKILL.md`
- `/Users/davec/.hermes/skills/terminal-tool-selection/SKILL.md`
- `/Users/davec/.hermes/skills/yuanbao/SKILL.md`

_Importance: 3 · Confidence: 1_
