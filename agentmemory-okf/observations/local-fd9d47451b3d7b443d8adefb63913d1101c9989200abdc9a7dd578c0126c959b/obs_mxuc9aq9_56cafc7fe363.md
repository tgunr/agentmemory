---
type: CommandRun
title: Extracted AGENTMEMORY_SECRET from agentmemory-mcp process
description: post_tool_call hook captured terminal command output
resource: agentmemory://observation/obs_mxuc9aq9_56cafc7fe363
tags: ["environment variable extraction", "process inspection", "secret management", "commandrun"]
timestamp: 2026-12-19T11:33:21.681492+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 6
confidence: 1
---
# Summary

A post_tool_call hook recorded a terminal command that found the running agentmemory-mcp Node process and extracted its AGENTMEMORY_SECRET environment variable into plaintext via od. The command completed successfully (exit code 0, 85 ms). The actual secret value is omitted from this compressed observation to avoid credential exposure.

## Facts
- Terminal command executed on user device to locate and print AGENTMEMORY_SECRET from node /opt/homebrew/bin/agentmemory-mcp process
- Command used pgrep, ps, tr, grep, cut, and od to extract and display the environment variable
- Command exit code was 0 with no error
- Command duration was 85 ms
- tool_call_id: call_9e2016d9fdbcb62e50ab831b
- Secret value was retrieved but stripped from this record per security policy

## Concepts
- environment variable extraction
- process inspection
- secret management

## Files
- `/opt/homebrew/bin/agentmemory-mcp`

_Importance: 6 · Confidence: 1_
