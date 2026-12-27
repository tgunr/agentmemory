---
type: CommandRun
title: Found desktop directories in hermes-agent
description: Searched ~/.hermes/hermes-agent for desktop-related directories
resource: agentmemory://observation/obs_mt4i5ocn_f18230c96cab
tags: ["directory search", "hermes-agent", "desktop update", "commandrun"]
timestamp: 2026-08-22T14:57:40.483504+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to locate desktop-related directories within the hermes-agent installation. It discovered two directories: scripts/desktop-update and apps/desktop, but no top-level desktop directory exists at ~/.hermes/hermes-agent/desktop.

## Facts
- Command searched for directories matching '*desktop*' under ~/.hermes/hermes-agent with maxdepth 2
- Found directory: /Users/davec/.hermes/hermes-agent/scripts/desktop-update
- Found directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- Path ~/.hermes/hermes-agent/desktop does not exist (no output from ls)

## Concepts
- directory search
- hermes-agent
- desktop update

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/desktop-update`
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 3 · Confidence: 1_
