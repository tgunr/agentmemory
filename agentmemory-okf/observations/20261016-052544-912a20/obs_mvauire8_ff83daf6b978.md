---
type: CommandRun
title: Test zsh -ilc stdin behavior: no hang with DEVNULL or PIPE
description: Diagnostic script sp.py in /tmp/kilox measuring shell-env probe timing
resource: agentmemory://observation/obs_mvauire8_ff83daf6b978
tags: ["shell environment resolution", "zsh -ilc interactive login shell", "subprocess stdin DEVNULL vs PIPE", "shell-env probe hang diagnosis", "ZSH_TMUX_AUTOSTART", "DISABLE_AUTO_UPDATE", "超时诊断", "commandrun"]
timestamp: 2026-10-16T10:49:48.076026+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

A Python diagnostic confirmed that an interactive login zsh invoked via `-ilc` does not hang when its stdin is either DEVNULL or a PIPE; both runs finished in ~2s and produced identical 5481-byte env dumps. This rules out stdin handling as the cause of a suspected shell-environment resolution hang, and shows ZSH_TMUX_AUTOSTART=false plus DISABLE_AUTO_UPDATE=true keeps the probe fast and non-interactive.

## Facts
- Wrote /tmp/kilox/sp.py, a Python harness that spawns `/bin/zsh -ilc 'echo -n "_SHELL_ENV_DELIMITER_"; command env; echo -n "_SHELL_ENV_DELIMITER_"; exit'` with cwd="/"
- Environment for child is minimal: HOME/LOGNAME/USER=davec, SHELL=/bin/zsh, TMPDIR=/tmp, PATH=/usr/bin:/bin:/usr/sbin:/sbin, DISABLE_AUTO_UPDATE=true, ZSH_TMUX_AUTOSTARTED=true, ZSH_TMUX_AUTOSTART=false
- Two stdin modes compared: subprocess.DEVNULL vs subprocess.PIPE, each with a 90s timeout
- Results: devnull completed in 2.00s with 5481 bytes; pipe completed in 1.56s with 5481 bytes
- No timeout occurred in either mode; the TimeoutExpired branch (which would dump `ps -o pid,ppid,command -Ax` children) never triggered
- Exit code 0; working directory reported as /private/tmp/kilox
- Identical output byte counts (5481) suggest identical environment capture regardless of stdin type

## Concepts
- shell environment resolution
- zsh -ilc interactive login shell
- subprocess stdin DEVNULL vs PIPE
- shell-env probe hang diagnosis
- ZSH_TMUX_AUTOSTART
- DISABLE_AUTO_UPDATE
- 超时诊断

## Files
- `/tmp/kilox/sp.py`

_Importance: 5 · Confidence: 1_
