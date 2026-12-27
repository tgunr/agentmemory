---
type: CommandRun
title: Failed Hermes launch due to backgrounding syntax error
description: Terminal tool rejected & backgrounding in foreground command
resource: agentmemory://observation/obs_mtdavh3d_563c16dfcea1
tags: ["terminal background process execution", "macOS app bundle binary launch", "shell backgrounding restriction", "commandrun"]
timestamp: 2026-08-28T18:43:42.790048+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

An attempt to launch the Hermes macOS application binary directly from the terminal failed because the command used shell backgrounding (&) which the terminal tool does not permit in foreground mode. The tool returned an error instructing to use the background=true parameter instead, with notify_on_complete=true for bounded jobs, followed by health checks in subsequent terminal calls. The Hermes binary resides in the app bundle at /Applications/Hermes.app/Contents/MacOS and was intended to run with a custom ssh wrapper on PATH.

## Facts
- Attempted to launch /Applications/Hermes.app/Contents/MacOS/Hermes binary directly via terminal
- Command used nohup with & backgrounding and redirected output to /tmp/hermes-app.log
- PATH was set to include /tmp/sshbin for wrapper ssh before launching Hermes
- Terminal tool returned error: foreground command uses & backgrounding, must use background=true parameter
- Error instructs to re-send without &, add notify_on_complete=true, then run health checks in follow-up calls
- Command exit_code was -1 with status error and empty output

## Concepts
- terminal background process execution
- macOS app bundle binary launch
- shell backgrounding restriction

## Files
- `/Applications/Hermes.app/Contents/MacOS/Hermes`
- `/tmp/hermes-app.log`
- `/tmp/ssh-wrap.log`
- `/tmp/sshbin`

_Importance: 3 · Confidence: 1_
