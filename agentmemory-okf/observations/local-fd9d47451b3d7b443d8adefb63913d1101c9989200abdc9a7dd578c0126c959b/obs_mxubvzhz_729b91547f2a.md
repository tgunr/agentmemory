---
type: CommandRun
title: Inspected agentmemory MCP shim processes and environment
description: Diagnostic shell command checked running shims, parent process, and AGENTMEMORY_URL/SECRET values
resource: agentmemory://observation/obs_mxubvzhz_729b91547f2a
tags: ["MCP shim", "agentmemory", "process inspection", "environment variables", "pgrep", "ps", "commandrun"]
timestamp: 2026-12-19T11:23:00.599258+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A post-tool diagnostic command enumerated running agentmemory MCP shims and their parent process and environment. It confirmed the shims are active and point to a local MCP endpoint, with credentials only visible as a hash. This helps verify MCP server process health and configuration.

## Facts
- Four agentmemory standalone shim processes were running with PIDs 38220, 38229, 38295, and 38474.
- The parent process tree included PIDs 20875 and 20852, started Fri Dec 18 09:46:12 2026 via a Hermes Python interpreter at /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3.
- Shim environment contained AGENTMEMORY_URL=http://10.1.2.1:3111 on 4 instances and AGENTMEMORY_SECRET with hash 059293d6 on 3 instances; the actual secret was masked.

## Concepts
- MCP shim
- agentmemory
- process inspection
- environment variables
- pgrep
- ps

_Importance: 4 · Confidence: 1_
