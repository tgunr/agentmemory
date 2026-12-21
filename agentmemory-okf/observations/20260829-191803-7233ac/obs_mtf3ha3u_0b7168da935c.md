---
type: CommandRun
title: Inspect Hermes config.yaml and develop MCP server state
description: Terminal diagnostic: symlink check, open file descriptors, develop profile mcp_servers
resource: agentmemory://observation/obs_mtf3ha3u_0b7168da935c
tags: ["Hermes config.yaml symlink check", "MCP servers develop profile", "lsof open file descriptors", "commandrun"]
timestamp: 2026-08-30T00:52:15.589227+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

Ran a terminal diagnostic to verify whether ~/.hermes/config.yaml is a symlink, which config files the Hermes desktop app has open (PID 30804, none found), and to enumerate the develop profile's mcp_servers block. The root config is a regular file, no config files are currently open by the desktop process, and in the develop profile context7 exists but is disabled while agentmemory, redmine, and Homebrew are enabled.

## Facts
- /Users/davec/.hermes/config.yaml is a regular file (not symlink), mode -rw-------, 27365 bytes, owned by davec:staff
- Hermes desktop app PID is 30804, but lsof shows no config.yaml or profiles/ files currently open by it
- Develop profile mcp_servers enabled servers: agentmemory, redmine, Homebrew
- context7 is present in develop profile mcp_servers but is not enabled

## Concepts
- Hermes config.yaml symlink check
- MCP servers develop profile
- lsof open file descriptors

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 4 · Confidence: 1_
