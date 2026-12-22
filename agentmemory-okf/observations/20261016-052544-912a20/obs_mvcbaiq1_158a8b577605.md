---
type: CommandRun
title: Benchmark shell env load time with and without SSH tunnel
description: Timed /bin/zsh -ilc env command before and after stopping tunnel
resource: agentmemory://observation/obs_mvcbaiq1_158a8b577605
tags: ["shell startup time benchmarking", "SSH tunnel", "zsh interactive shell env loading", "commandrun"]
timestamp: 2026-10-17T11:27:03.237470+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

Ran a terminal benchmark comparing zsh interactive shell environment load time with an SSH tunnel running versus after stopping the tunnel. The shell env command took 2.919s with the tunnel running and 4.879s with the tunnel stopped, suggesting tunnel state affects shell startup performance. The tunnel was stopped via ~/.boomerang/setup_tunnel.sh stop.

## Facts
- With tunnel RUNNING: real 0m2.919s, user 0m1.095s, sys 0m0.811s
- With tunnel STOPPED: real 0m4.879s, user 0m0.957s, sys 0m0.596s
- Tunnel stop command: ~/.boomerang/setup_tunnel.sh stop, output "[INFO] SSH tunnel stopped"
- Command timed: /bin/zsh -ilc 'echo -n "_SHELL_ENV_DELIMITER_"; command env; echo -n "_SHELL_ENV_DELIMITER_"; exit' redirected to /dev/null
- Exit code 0, no error

## Concepts
- shell startup time benchmarking
- SSH tunnel
- zsh interactive shell env loading

## Files
- `~/.boomerang/setup_tunnel.sh`

_Importance: 5 · Confidence: 1_
