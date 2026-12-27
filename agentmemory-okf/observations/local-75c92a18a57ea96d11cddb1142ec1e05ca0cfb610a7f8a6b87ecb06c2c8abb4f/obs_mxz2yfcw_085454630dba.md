---
type: CommandRun
title: Hermes MCP server docmost disabled
description: Ran hermes mcp disable docmost and checked agent.log for plugin registration
resource: agentmemory://observation/obs_mxz2yfcw_085454630dba
tags: ["MCP server", "hermes CLI", "plugin registry", "commandrun"]
timestamp: 2026-12-22T19:11:48.800218+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The Hermes CLI disabled the 'docmost' MCP server successfully. The command ran from ~/.hermes, waited 8 seconds, then grepped agent.log for reconcile and plugin registration events. Logs confirm docmost was disabled and multiple web/environment providers were registered.

## Facts
- Successfully disabled 'docmost' MCP server via hermes CLI
- Command executed in ~/.hermes directory with exit code 0
- Plugin registrations logged: web-tavily, web-xai, cua-spaces, web-search-plus
- Command duration: 13289ms, no error
- Task ID: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f

## Concepts
- MCP server
- hermes CLI
- plugin registry

## Files
- `~/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
