---
type: CommandRun
title: Checked running processes for warp-oss, cargo bundle, script/run
description: ps aux grep in OpenWarp repo context; only warp-oss app and Hermes agent shells matched
resource: agentmemory://observation/obs_mucgppft_df0061953390
tags: ["process inspection", "ps aux", "OpenWarp", "warp-oss", "background process management", "Hermes agent remote shell / SSH ControlMaster", "commandrun"]
timestamp: 2026-09-22T09:19:07.522177+00:00
source: agentmemory
session_id: 20260922_040220_927462
importance: 3
confidence: 1
---
# Summary

Ran a ps aux filter to check for running cargo bundle, script/run, and warp-oss processes during OpenWarp work. The only real match was the installed OpenWarp desktop app (warp-oss PID 38912), plus Hermes agent wrapper shells executing a background-process liveness check; no bundling or run-script processes were active. This confirms no stale dev processes were left behind and that the background process tracked via /tmp/hermes_bg_proc_080c9cb9dad4.pid may have exited.

## Facts
- Command: ps aux | rg -i "cargo bundle|script/run|warp-oss|warp " | rg -v rg (timeout 120)
- warp-oss is running: PID 38912, /Applications/OpenWarp.app/Contents/MacOS/warp-oss, started 4:17AM, 741664 KB RSS (~2.2% mem), state R
- No "cargo bundle" or "script/run" processes matched the filter
- Other matches were Hermes agent wrapper shells: zsh -c / bash -c with snapshot /tmp/hermes-snap-f1f90646c154.sh
- Agent runs work in /Users/davec/Work/openwarp (builtin cd -- /Users/davec/Work/openwarp)
- Hermes uses SSH ControlMaster via ~/.ssh/id_rsa to davec@192.168.88.7 with ControlPersist=300 and socket under /var/folders/.../hermes-ssh/
- Background process tracking files: /tmp/hermes_bg_proc_080c9cb9dad4.pid and /tmp/hermes_bg_proc_0e0a8fb9a475.log (tail output being polled, offset O=460)
- Environment exported to child shells includes AI_AGENT, HERMES_AGENT, GIT_PAGER=cat, PAGER=cat

## Concepts
- process inspection
- ps aux
- OpenWarp
- warp-oss
- background process management
- Hermes agent remote shell / SSH ControlMaster

## Files
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`
- `/tmp/hermes_bg_proc_080c9cb9dad4.pid`
- `/tmp/hermes_bg_proc_0e0a8fb9a475.log`
- `/tmp/hermes-snap-f1f90646c154.sh`
- `/Users/davec/Work/openwarp`

_Importance: 3 · Confidence: 1_
