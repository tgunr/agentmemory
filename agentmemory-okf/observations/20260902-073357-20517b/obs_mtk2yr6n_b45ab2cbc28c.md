---
type: CommandRun
title: SSH process and remote shell environment check
description: Diagnostic command inspected ssh/sshd processes and TERMINAL_CWD/PWD environment variables
resource: agentmemory://observation/obs_mtk2yr6n_b45ab2cbc28c
tags: ["SSH process inspection", "sshd-session remote shell sessions", "TERMINAL_CWD environment variable", "SSH ControlPath socket", "hermes CLI/server processes", "commandrun"]
timestamp: 2026-09-02T12:36:42.138242+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 3
confidence: 1
---
# Summary

The command was a diagnostic check of SSH processes and environment variables, likely to determine whether TERMINAL_CWD was available for remote shell cwd tracking. It found active hermes and SSH processes but did not find TERMINAL_CWD, only PWD=/Users/davec.

## Facts
- Command exited 0 and listed SSH-related processes via ps aux, including hermes CLI/server processes and sshd-session processes for user davec.
- Observed an ssh client process with PID 82536 using ControlPath=/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock.
- Observed hermes processes including PIDs 29818 and 12098 for hermes serve --isolated, PID 5441 for hermes --profile cc, PID 80118 for hermes --profile ai, and PID 82537 for bash -c source /tmp/hermes-snap-0d824eba024b.sh.
- Observed sshd-session entries with PIDs 70452, 26722, 26512 [priv], and 25547 for davec, indicating active remote shell sessions.
- Environment grep found only PWD=/Users/davec; no TERMINAL_CWD or pwd= value was present in the local shell environment.

## Concepts
- SSH process inspection
- sshd-session remote shell sessions
- TERMINAL_CWD environment variable
- SSH ControlPath socket
- hermes CLI/server processes

## Files
- `/tmp/hermes-snap-0d824eba024b.sh`

_Importance: 3 · Confidence: 1_
