---
type: CommandRun
title: Investigate Hermes process and ssh binary resolution
description: Terminal inspection of Hermes agent processes and ssh path
resource: agentmemory://observation/obs_mtdb0hrz_ef2fd7445d69
tags: ["process inspection", "ssh multiplexing", "Hermes agent", "binary path resolution", "commandrun"]
timestamp: 2026-08-28T18:47:36.957262+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Ran a terminal diagnostic to identify the Hermes main process that spawns ssh connections and to verify ssh binary resolution without clobbering the real ssh. Found the hermes_cli.main process as the primary agent, an active ssh multiplexing socket process, confirmed /usr/local/bin/ssh is absent, and that ssh resolves to /usr/bin/ssh.

## Facts
- Hermes main agent process is PID 14521 running /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main
- PID 74040 is an ssh mux process: ssh: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock [mux]
- /usr/local/bin/ssh does not exist (ls: No such file or directory)
- ssh resolves to /usr/bin/ssh via which -a
- Multiple mcp_stdio_watchdog.py processes and a Node.js UI TUI process are also running under .hermes

## Concepts
- process inspection
- ssh multiplexing
- Hermes agent
- binary path resolution

## Files
- `/usr/bin/ssh`
- `/usr/local/bin/ssh`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 4 · Confidence: 1_
