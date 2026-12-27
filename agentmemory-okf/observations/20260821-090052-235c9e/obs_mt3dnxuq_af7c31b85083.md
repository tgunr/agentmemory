---
type: FileRead
title: Read electron-main.mjs: SSH profile inventory and registry enumeration
description: Bundled desktop main process around lines 26352-26401 of 27877
resource: agentmemory://observation/obs_mt3dnxuq_af7c31b85083
tags: ["SSH profile inventory", "registry agent sources enumeration", "desktop electron main process", "fileread"]
timestamp: 2026-08-21T20:04:08.350191+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

Inspected a section of the bundled desktop main process covering SSH remote profile probing and registry source enumeration. SSH connections are probed for profile inventory on demand and cached, while enumeration wraps each source in a 10-second timeout. This is generated dist output, so source-level edits should target the original source rather than this bundle.

## Facts
- File /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs, total 27877 lines, ~919KB
- probeSshProfileInventory opens an SSH connection via createSshProbeConnection using connection host/user/port/keyPath, lists remote Hermes profiles, caches them in sshRosterCache by connection.id, and closes SSH in finally
- Errors during profile inventory are logged via sshRememberLog with "[ssh] profile inventory failed for <id>"
- enumerateRegistryAgentSources uses perSourceTimeoutMs = 10000 and races work against a timeout rejecting "roster enumeration timed out"
- For SSH connections it calls probeSshProfileInventory then sets raw = { connection, profiles: null, error: "connect-on-demand" }

## Concepts
- SSH profile inventory
- registry agent sources enumeration
- desktop electron main process

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 3 · Confidence: 1_
