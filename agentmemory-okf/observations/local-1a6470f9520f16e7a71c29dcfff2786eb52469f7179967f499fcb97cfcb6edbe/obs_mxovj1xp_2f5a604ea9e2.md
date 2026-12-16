---
type: CommandRun
title: List workspace directories
description: Identifying available workspace locations on the system
resource: agentmemory://observation/obs_mxovj1xp_2f5a604ea9e2
tags: ["filesystem exploration", "workspace directory", "Hermes profiles", "commandrun"]
timestamp: 2026-12-15T15:46:12.493258+00:00
source: agentmemory
session_id: local-1a6470f9520f16e7a71c29dcfff2786eb52469f7179967f499fcb97cfcb6edbe
importance: 2
confidence: 1
---
# Summary

The agent executed a command to locate all possible workspace directories across the user's home directory and Hermes profile configurations. This establishes the filesystem context for where project files might be located.

## Facts
- /Users/davec/workspace exists
- Hermes profiles include default, free, and systems workspaces
- Workspace paths found: /Users/davec/.hermes/profiles/default/workspace, /Users/davec/.hermes/profiles/free/workspace, /Users/davec/.hermes/profiles/systems/workspace

## Concepts
- filesystem exploration
- workspace directory
- Hermes profiles

## Files
- `/Users/davec/workspace`
- `/Users/davec/.hermes/profiles/default/workspace`
- `/Users/davec/.hermes/profiles/free/workspace`
- `/Users/davec/.hermes/profiles/systems/workspace`

_Importance: 2 · Confidence: 1_
