---
type: CommandRun
title: Extracted remote Hermes home probe logic from Electron main script
description: Terminal command listing ~/.hermes profiles and reading /tmp/old-electron-main.mjs
resource: agentmemory://observation/obs_mvuhaktf_99b07424ad46
tags: ["Hermes profiles", "SSH remote home resolution", "Electron main process", "remote update marker", "assertRemoteInstallUpdateClear", "probeRemoteHermesHome", "commandrun"]
timestamp: 2026-10-30T04:34:54.816362+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 5
confidence: 1
---
# Summary

The command confirmed both ai and cc Hermes profile directories exist and contain an "ai" entry, then extracted remote-home resolution and update-clear logic from an old Electron main script. The code shows SSH-based remote Hermes installation management where home is probed via ${HERMES_HOME:-$HOME/.hermes}, updates are gated by a marker probe, and profile listing happens under ${home}/profiles.

## Facts
- ~/.hermes/profiles/ai/profiles contains a single entry named "ai"
- ~/.hermes/profiles/cc/profiles contains a single entry named "ai"
- /tmp/old-electron-main.mjs defines async function probeRemoteHermesHome(ssh) which resolves ${HERMES_HOME:-$HOME/.hermes} remotely via SSH exec
- probeRemoteHermesHome throws an error with kind "transient-transport-error" on failure
- assertRemoteInstallUpdateClear(ssh, hermesHome) runs REMOTE_UPDATE_MARKER_PROBE and requires observation "CLEAR", otherwise throws with kind "update-in-progress"
- listRemoteHermesProfiles(ssh) calls probeRemoteHermesHome then lists ${home}/profiles on the remote host

## Concepts
- Hermes profiles
- SSH remote home resolution
- Electron main process
- remote update marker
- assertRemoteInstallUpdateClear
- probeRemoteHermesHome

## Files
- `/tmp/old-electron-main.mjs`
- `~/.hermes/profiles/ai/profiles`
- `~/.hermes/profiles/cc/profiles`

_Importance: 5 · Confidence: 1_
