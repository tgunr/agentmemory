---
type: CommandRun
title: Updated BTT touch bar trigger via MCP run_javascript
description: POST to local MCP server executed JavaScript to rename a BetterTouchTool trigger
resource: agentmemory://observation/obs_mtmzkcqp_4708d8518b42
tags: ["MCP (Model Context Protocol)", "BetterTouchTool automation", "JavaScript execution via MCP", "commandrun"]
timestamp: 2026-09-04T13:24:49.915222+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command was sent to a local MCP server on port 64832 to execute JavaScript via the run_javascript tool. The script called ai.update_btt_trigger to rename BetterTouchTool trigger 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5, setting its button name to TESTVISIBLE. The operation succeeded, returning the updated trigger UUID with no error.

## Facts
- MCP endpoint: http://127.0.0.1:64832/mcp
- Called tools/call with method run_javascript
- Updated BTT trigger UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Set BTTTouchBarButtonName to TESTVISIBLE
- Result confirmed updatedTrigger: 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5, isError: false
- Exit code 0, no error returned

## Concepts
- MCP (Model Context Protocol)
- BetterTouchTool automation
- JavaScript execution via MCP

_Importance: 5 · Confidence: 1_
