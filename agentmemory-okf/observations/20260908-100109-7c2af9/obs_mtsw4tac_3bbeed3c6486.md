---
type: Error
title: Code execution failed: skills_list command not found
description: Attempt to list MCP tools via subprocess
resource: agentmemory://observation/obs_mtsw4tac_3bbeed3c6486
tags: ["MCP tools", "subprocess execution", "CLI tool discovery", "FileNotFoundError", "error"]
timestamp: 2026-09-08T16:35:23.070519+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 4
confidence: 1
---
# Summary

An attempt was made to discover available MCP tools by executing 'skills_list' and 'mcp test' via Python's subprocess module. The execution failed because the 'skills_list' executable is not present in the system PATH.

## Facts
- The command 'skills_list' failed with FileNotFoundError [Errno 2]
- The environment attempted to use subprocess.run to call external CLI tools
- Python version 3.13.2 is being used in the execution environment

## Concepts
- MCP tools
- subprocess execution
- CLI tool discovery
- FileNotFoundError

_Importance: 4 · Confidence: 1_
