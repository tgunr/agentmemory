---
type: CommandRun
title: Fetched BetterTouchTool script examples via MCP run_javascript
description: POST to local MCP server http://127.0.0.1:64832/mcp with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmzbpqy_6199e3cc4f76
tags: ["MCP protocol", "BetterTouchTool JavaScript automation", "ai.web_fetch", "documentation scraping", "commandrun"]
timestamp: 2026-09-04T13:18:06.868533+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command was issued to a local MCP server to execute JavaScript that fetched the BetterTouchTool script-examples documentation page. The response contained automation code examples (volume control, shell script execution, listing running apps) confirming the page content was successfully retrieved for reference.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called tools/call method run_javascript on local MCP server at http://127.0.0.1:64832/mcp
- JavaScript used ai.web_fetch to retrieve https://docs.folivora.ai/docs/json/script-examples
- Returned approximately 6000 characters of BetterTouchTool documentation including JS examples: Set volume, Shell Script, Get Running Apps
- Documentation copyright 2026 folivora.AI GmbH
- Response id 237, jsonrpc 2.0, isError false

## Concepts
- MCP protocol
- BetterTouchTool JavaScript automation
- ai.web_fetch
- documentation scraping

## Files
- `http://127.0.0.1:64832/mcp`
- `https://docs.folivora.ai/docs/json/script-examples`

_Importance: 5 · Confidence: 1_
