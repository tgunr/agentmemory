---
type: CommandRun
title: Inspected hermes serve processes and SSH token directories
description: post_tool_call hook; cwd /Users/davec/.hermes
resource: agentmemory://observation/obs_mtf80brq_100fa34d5c45
tags: ["hermes serve", "isolated ssh serve", "process inspection", "backend.lock.json", "commandrun"]
timestamp: 2026-08-30T02:59:02.674574+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

The agent inspected running Hermes serve processes and their associated desktop-ssh token directories to understand isolated SSH-serve spawns. Five processes were found: two launched via hermes_cli.main venv python (profiles default and ai) and three via pyenv python hermes serve --isolated with ssh token files. Each token directory holds a backend lock and log file matching the session nonce.

## Facts
- Five hermes serve processes inspected via ps for PIDs 61993, 62582, 64280, 66975, 99754
- PIDs 61993 (default profile), 62582 (ai profile), 64280 (default profile) run pyenv python 3.13.2 hermes serve --isolated with --ssh-session-token-file and --ssh-owner-nonce flags
- PIDs 66975 (ai profile) and 99754 (default profile) run hermes-agent venv python -m hermes_cli.main serve without token flags
- All processes listen on 127.0.0.1 port 0
- Three desktop-ssh dirs (0321b41612da1754079cf164919b8e36, 58ed48c00315698b4310a4bd3fb25ad6, d0d637ab0175fbd5692b6f3069575319) each contain backend.lock.json and a matching .log file

## Concepts
- hermes serve
- isolated ssh serve
- process inspection
- backend.lock.json

## Files
- `/Users/davec/.hermes/desktop-ssh/`
- `/Users/davec/.pyenv/versions/3.13.2/bin/hermes`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 5 · Confidence: 1_
