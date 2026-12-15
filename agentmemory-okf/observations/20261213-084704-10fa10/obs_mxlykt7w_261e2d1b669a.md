---
type: CommandRun
title: Inspect Hermes Agent Environment
description: Checking version, installation paths, and build metadata
resource: agentmemory://observation/obs_mxlykt7w_261e2d1b669a
tags: ["Hermes Agent", "environment inspection", "macOS symlinks", "commandrun"]
timestamp: 2026-12-13T14:48:14.828629+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command to verify the Hermes Agent version, its installation structure, and the underlying build environment. This confirms the agent is running on Python 3.14.9 and identifies the symlink path for the desktop application.

## Facts
- Hermes Agent version: v0.22.5+3100.g97b7187
- Installation directory: /Users/davec/.hermes/hermes-agent
- Python version: 3.14.9
- OpenAI SDK version: 2.54.0
- /Applications/Hermes.app is a symlink to /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Build timestamp: 2026-09-24T14:43:17.528874+00:00

## Concepts
- Hermes Agent
- environment inspection
- macOS symlinks

## Files
- `/Applications/Hermes.app`
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/desktop-build-stamp.json`

_Importance: 3 · Confidence: 1_
