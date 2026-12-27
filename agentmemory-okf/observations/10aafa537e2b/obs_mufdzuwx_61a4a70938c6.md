---
type: file_edit
title: Updated shell mode documentation for multi-surface support
description: Modified cli.md to reflect shell mode working in WebUI, Desktop, and Dashboard
resource: agentmemory://observation/obs_mufdzuwx_61a4a70938c6
tags: ["shell mode", "gateway interception", "documentation update", "file_edit"]
timestamp: 2026-09-24T10:26:20.860952+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A documentation patch updated the shell mode section in cli.md to reflect that shell mode now works across all Hermes surfaces rather than being CLI-only. The gateway now intercepts ! messages in WebUI, Desktop, and Dashboard before they reach the agent and runs them locally, returning output inline. Cron and messaging platforms continue to ignore shell mode.

## Facts
- File edited: /Users/davec/.hermes/hermes-agent/website/docs/user-guide/cli.md
- Changed "Shell mode is CLI-only" to "Shell mode works across all Hermes surfaces"
- CLI shell mode handled by input interceptor; WebUI/Desktop/Dashboard gateway intercepts ! messages before agent
- Cron and messaging platforms still ignore shell mode

## Concepts
- shell mode
- gateway interception
- documentation update

## Files
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/cli.md`

_Importance: 4 · Confidence: 1_
