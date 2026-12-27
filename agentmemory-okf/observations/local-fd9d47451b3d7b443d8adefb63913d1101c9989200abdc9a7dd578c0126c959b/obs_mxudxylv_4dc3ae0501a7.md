---
type: CommandRun
title: Check Node.js process resource usage via ps
description: Inspect PID 3266131 and its parent shell process
resource: agentmemory://observation/obs_mxudxylv_4dc3ae0501a7
tags: ["process monitoring", "ps command", "Node.js runtime", "commandrun"]
timestamp: 2026-12-19T12:20:31.987946+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

A terminal command inspected the resource usage of a Node.js process (PID 3266131) running dist/index.mjs under Linuxbrew Node 26.14.0. The process has consumed 27.8% CPU and 678980 KB RSS over 19 minutes 46 seconds, launched by a parent shell process. The command completed successfully with no errors.

## Facts
- PID 3266131 runs /home/linuxbrew/.linuxbrew/Cellar/node/26.14.0_2/bin/node dist/index.mjs with 27.8% CPU, 678980 KB RSS, and 19:46 elapsed time
- Parent PID 3266130 is sh -c launching the Node binary from the Linuxbrew Cellar path
- Terminal command exited with code 0 after 5997ms, producing no error

## Concepts
- process monitoring
- ps command
- Node.js runtime

## Files
- `dist/index.mjs`
- `/home/linuxbrew/.linuxbrew/Cellar/node/26.14.0_2/bin/node`

_Importance: 2 · Confidence: 1_
