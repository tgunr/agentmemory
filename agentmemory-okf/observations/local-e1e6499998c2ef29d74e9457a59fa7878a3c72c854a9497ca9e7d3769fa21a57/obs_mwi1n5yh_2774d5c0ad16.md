---
type: CommandRun
title: Remote diagnostic of Hermes installation and git state
description: SSH command to check git history and application versioning
resource: agentmemory://observation/obs_mwi1n5yh_2774d5c0ad16
tags: ["git history", "macOS application bundle", "asar file", "remote diagnostics", "commandrun"]
timestamp: 2026-11-15T16:23:16.445983+00:00
source: agentmemory
session_id: local-e1e6499998c2ef29d74e9457a59fa7878a3c72c854a9497ca9e7d3769fa21a57
importance: 4
confidence: 1
---
# Summary

The agent executed a remote SSH command to audit the state of the Hermes agent repository and the installed macOS application. This provides a baseline for versioning and repository synchronization between the local and remote environments.

## Facts
- Current git branch at ~/.hermes/hermes-agent is not explicitly named but shows recent commits.
- Latest commit: b200f5bc60e (2026-11-03) - plugin-catalog: re-pin claude-subscription-directsdk.
- Hermes app version reported via Info.plist: 0.0.0.
- app.asar modification time: Nov 5 00:22.

## Concepts
- git history
- macOS application bundle
- asar file
- remote diagnostics

## Files
- `~/.hermes/hermes-agent`
- `/Applications/Hermes.app/Contents/Info.plist`
- `/Applications/Hermes.app/Contents/Resources/app.asar`

_Importance: 4 · Confidence: 1_
