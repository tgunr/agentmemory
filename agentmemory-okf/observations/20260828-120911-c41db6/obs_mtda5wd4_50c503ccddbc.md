---
type: FileRead
title: locateHermes resolves remote Hermes binary in remote-lifecycle.ts
description: Read lines 170-265 of electron remote lifecycle module
resource: agentmemory://observation/obs_mtda5wd4_50c503ccddbc
tags: ["remote executable discovery", "SSH command execution", "Hermes agent binary location", "exec wrapper resolution", "fileread"]
timestamp: 2026-08-28T18:23:49.526495+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Read the remote-lifecycle.ts source exposing Hermes remote binary discovery. locateHermes resolves an executable Hermes path on the remote host, with resolveLauncher now returning candidates directly rather than following exec wrappers, fixing version-check and capability-probe bugs tracked in issue #74411. The module also probes Hermes version and validates the remote platform against supported OSes.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/remote-lifecycle.ts
- locateHermes(ssh, remoteHermesPath) finds the Hermes executable on a remote SSH host
- resolveLauncher returns the candidate path directly instead of following exec wrappers (fixes github.com/NousResearch/hermes-agent/issues/74411)
- Old wrapper-following broke version checking (<python> --version) and capability probing (<python> serve --help)
- Auto-detect candidates: command -v hermes, ~/.local/bin/hermes, /usr/local/bin/hermes, ~/.hermes/hermes-agent/venv/bin/hermes
- Throws error with kind 'hermes-not-found' when no executable is located
- probeHermesVersion runs <hermesPath> --version 2>&1 and returns the first output line
- probeRemotePlatform runs uname -s; uname -m and validates against SUPPORTED_REMOTE_OS (Linux, macOS, Windows)

## Concepts
- remote executable discovery
- SSH command execution
- Hermes agent binary location
- exec wrapper resolution

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/remote-lifecycle.ts`

_Importance: 5 · Confidence: 1_
