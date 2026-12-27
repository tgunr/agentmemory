---
type: CommandRun
title: Verify Hermes release build and SSH master connections
description: Terminal health check for Hermes process and SSH multiplexing
resource: agentmemory://observation/obs_mtdb2gbd_c7cf2460452b
tags: ["SSH multiplexing / ControlMaster", "Hermes desktop app release build verification", "プロセス生存確認 / process health check", "commandrun"]
timestamp: 2026-08-28T18:49:08.374886+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The command confirmed that the running Hermes process (PID 7432) is the release build from ~/.hermes/hermes-agent/... rather than the /Applications debug build. Both SSH master connections (pro and pve) were verified as still alive via ControlPath sockets, with PIDs 10214 and 10190 respectively.

## Facts
- Hermes process PID 7432 is running from release build path: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- pgrep for /Applications debug build returned empty (MAIN PID=), confirming the running instance is not the debug build
- Pro SSH master to davec@192.168.88.128 is running (pid=10214) via ControlPath /Users/davec/.hermes/desktop-ssh/eb36952b009b3866.sock
- PVE SSH master to davec@10.1.2.1 is running (pid=10190) via ControlPath /Users/davec/.hermes/desktop-ssh/b7f3532a6f57432d.sock
- All checks completed with exit code 0

## Concepts
- SSH multiplexing / ControlMaster
- Hermes desktop app release build verification
- プロセス生存確認 / process health check

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/desktop-ssh/eb36952b009b3866.sock`
- `/Users/davec/.hermes/desktop-ssh/b7f3532a6f57432d.sock`

_Importance: 4 · Confidence: 1_
