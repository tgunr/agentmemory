---
type: discovery
title: BTT action 206 schema: Run Shell Script / Execute Shell Script
description: Lookup of BetterTouchTool native action definition and bundled reference for shell script tasks
resource: agentmemory://observation/obs_mwzawwjw_1d3da293b5d6
tags: ["BetterTouchTool", "BTT action schema", "shell script action", "BTTShellTaskActionConfig", "MCP tool lookup", "action configuration contract", "discovery"]
timestamp: 2026-11-27T18:14:52.364871+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

The agent queried the BetterTouchTool MCP lookup tool for action definition 206 to learn how to programmatically configure a shell script action. The native schema was only partially covered and returned no field metadata, so the bundled reference supplied the authoritative parameter names and the required "launchPath:::parameters:::-:::environmentVars" config string format. This is the key contract needed to generate valid BTT shell script actions in JSON.

## Facts
- Action ID 206 is named "Run Shell Script / Execute Shell Script / Task / Terminal Command" in BetterTouchTool
- Native configuration schema coverage is "partial": fields, scalarFields and ignoredActionDataKeys are all empty, meaning no reviewed top-level JSON contracts are known for this action (empty does not mean no parameters)
- Bundled action reference parameters: BTTPredefinedActionType = 206 (required selector)
- BTTShellTaskActionScript = script content to run
- BTTShellTaskActionConfig = "launchPath:::parameters:::-:::environmentVars" format, e.g. "/bin/bash:::-c:::-:::"
- BTTShellTaskActionConfig is REQUIRED — the action does nothing without it; environment vars are optional and formatted as KEY=value lines separated by newlines
- Example JSON: {"BTTPredefinedActionType": 206, "BTTShellTaskActionScript": "#!/bin/bash\necho 'Hello World'", "BTTShellTaskActionConfig": "/bin/bash:::-c:::-:::"}
- Schema notes: never turn an editor identifier into a JSON key; runtimeDefault differs from formDefault and validation inserts neither; optionsComplete=false means choices are examples not a closed enum
- Dependency note: conditions in the same non-empty alternativeGroup are OR alternatives, all other conditions are AND; conditions may refer to editor state rather than JSON properties
- Tool call succeeded in 33 ms with no error

## Concepts
- BetterTouchTool
- BTT action schema
- shell script action
- BTTShellTaskActionConfig
- MCP tool lookup
- action configuration contract

_Importance: 4 · Confidence: 1_
