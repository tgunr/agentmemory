---
type: Error
title: Terminal command rejected for using & backgrounding
description: post_tool_call hook output
resource: agentmemory://observation/obs_mwza039k_d93b39ede5d3
tags: ["terminal backgrounding", "foreground command restriction", "imgtagplus server startup", "error"]
timestamp: 2026-11-27T17:49:21.416219+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A terminal call failed because it used & to background the imgtagplus server process within a foreground command. The environment requires explicit background=true for background jobs, so the server startup and health check were not executed. The command must be re-sent without & and with the background parameter.

## Facts
- Terminal command attempted to background imgtagplus server with & in a foreground call
- System requires terminal(command="<cmd>", background=true) instead of shell &
- Command aimed to start imgtagplus server on port 5002 and verify /health endpoint
- Working directory: /Users/davec/Desktop/DXF/imgtagplus; duration: 87ms
- task_id: 20261005_021022_78c10e; tool_call_id: call-277746f1-58e7-4212-b028-e097e505ca22

## Concepts
- terminal backgrounding
- foreground command restriction
- imgtagplus server startup

_Importance: 4 · Confidence: 1_
