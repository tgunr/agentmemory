---
type: CommandRun
title: Ran himalaya message --help via terminal
description: Tool call executed in /tmp, exit code 0, 245ms duration
resource: agentmemory://observation/obs_mxwlmelc_143d830d12cc
tags: ["himalaya CLI", "email client", "terminal command", "RFC 5322", "mail backend", "commandrun"]
timestamp: 2026-12-21T01:31:02.112751+00:00
source: agentmemory
session_id: local-03c774395329fad06c0d1f394c193ffaa98399e24964101111875c54597a8705
importance: 3
confidence: 1
---
# Summary

A terminal command retrieved the help output for the himalaya CLI's message subcommand. The command succeeded, confirming himalaya is installed at /opt/homebrew/bin/himalaya and exposing message management features such as compose, reply, forward, read, and send, with optional delegation to external composition tools.

## Facts
- Command: cd /tmp && /opt/homebrew/bin/himalaya message --help 2&>1 | sed -n '1,40p'
- Exit code: 0, duration: 245ms, no error
- himalaya message subcommands include: add, compose, copy, delete, forward, move, read, reply, send, help
- Global options include: -c/--config, -a/--account, -b/--backend
- Composition can be delegated to external tools such as mml via shell pipelines

## Concepts
- himalaya CLI
- email client
- terminal command
- RFC 5322
- mail backend

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
