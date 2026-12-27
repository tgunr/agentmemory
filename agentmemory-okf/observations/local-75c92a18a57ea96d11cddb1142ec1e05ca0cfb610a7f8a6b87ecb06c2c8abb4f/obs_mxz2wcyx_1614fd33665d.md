---
type: CommandRun
title: MCP docmost server connected and 11 tools registered
description: Searched ~/.hermes logs/agent.log for MCP/reconcile entries around 13:07-13:19
resource: agentmemory://observation/obs_mxz2wcyx_1614fd33665d
tags: ["MCP server connection", "MCP tool registration", "profile reconcile", "docmost", "ログ解析", "commandrun"]
timestamp: 2026-12-22T19:10:12.393055+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes agent logs for MCP and reconcile activity between 13:07 and 13:19. The logs show the docmost MCP server connected via stdio, recovered from an initial discover rejection by falling back to legacy initialize, registered 11 tools, and was added to the default profile during reconciliation.

## Facts
- MCP server 'docmost' connect at 2026-12-22 13:07:01; server/discover rejected (Method not found), fell back to legacy initialize under protocol=auto
- 11 tools registered from docmost: get_workspace, list_spaces, list_groups, list_pages, get_page, create_page, update_page, move_page, delete_page, delete_pages, search
- Profile reconcile result: removed=[], added=['docmost']
- Log files present: logs/agent.log, agent.log.1, agent.log.2, agent.log.3
- Command exit code 0, no error

## Concepts
- MCP server connection
- MCP tool registration
- profile reconcile
- docmost
- ログ解析

## Files
- `~/.hermes/logs/agent.log`
- `~/.hermes/logs/agent.log.1`
- `~/.hermes/logs/agent.log.2`
- `~/.hermes/logs/agent.log.3`

_Importance: 5 · Confidence: 1_
