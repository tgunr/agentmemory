---
type: Error
title: skill_view failed: skill 'mlx-community' not found
description: post_tool_call hook for skill_view tool
resource: agentmemory://observation/obs_mt9w59lh_3a4a44b4775d
tags: ["skill_view", "skill lookup", "skill not found", "error"]
timestamp: 2026-08-26T09:28:06.867144+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

The skill_view tool was called to view the 'mlx-community' skill, but that skill does not exist. The response returned an error listing all currently available skills and suggested using skills_list to discover them.

## Facts
- Tool skill_view was invoked with input name "mlx-community"
- Call failed with error: "Skill 'mlx-community' not found."
- 20 available skills were listed, including agents-sdk, cloudflare, computer-use, diy, dogfood, durable-objects, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, apple-notes, bettertouchtool, macos-computer-use, macos-integrations, popclip-extensions
- Hint returned: "Use skills_list to see all available skills"

## Concepts
- skill_view
- skill lookup
- skill not found

_Importance: 2 · Confidence: 1_
