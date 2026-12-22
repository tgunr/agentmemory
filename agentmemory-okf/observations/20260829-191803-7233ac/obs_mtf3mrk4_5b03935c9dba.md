---
type: CommandRun
title: Inspect MCP server status across hermes profiles
description: Terminal command listing enabled servers, gateway HERMES_HOME, and running MCP processes
resource: agentmemory://observation/obs_mtf3mrk4_5b03935c9dba
tags: ["MCP server", "hermes profiles", "desktop-commander", "Canva MCP", "commandrun"]
timestamp: 2026-08-30T00:56:31.488012+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The command inspected which MCP servers are enabled in the default, ai, cc, and develop hermes profiles, confirmed the gateway launch environment, and listed live MCP server processes. It found desktop-commander enabled in ai and cc with a running process, while Canva is neither enabled nor running in any profile. The develop profile has only context7 enabled.

## Facts
- default profile: 12 enabled servers; does not include Canva or desktop-commander
- ai profile: 19 enabled servers including desktop-commander; does not include Canva
- cc profile: 17 enabled servers including desktop-commander; does not include Canva
- develop profile: only context7 enabled
- Gateway launched with HERMES_HOME=/Users/davec/.hermes
- desktop-commander process is running (PID 36629 via npx); no Canva process observed

## Concepts
- MCP server
- hermes profiles
- desktop-commander
- Canva MCP

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 4 · Confidence: 1_
