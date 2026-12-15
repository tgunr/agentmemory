---
type: GraphFile
title: scripts/probe_acp.py
#!/usr/bin/env python3
“Probe whether a coding agent binary launches in ACP mode and is READY.

Usage:  python3 probe_acp.py <executable> [arg1 arg2 ...]

Performs the ACP `initialize` handshake over stdio and prints agentInfo + authMethods, then renders a READY / NEEDS-AUTH verdict. Set KILO_API_KEY (or any agent token) in the environment to test authenticated launch.

Ad-hoc diagnostic only -- not a test suite.”
description: AgentMemory graph node (file)
tags: ["file"]
timestamp: 2026-11-24T00:44:17.192Z
source: agentmemory
graph_id: gn_mwtz2aax_7e20c263d763
---
# Node

- **Type:** file
