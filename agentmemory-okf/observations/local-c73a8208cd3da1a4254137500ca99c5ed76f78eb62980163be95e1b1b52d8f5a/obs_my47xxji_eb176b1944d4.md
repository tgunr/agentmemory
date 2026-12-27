---
type: CommandRun
title: Himalaya message read rejected unsupported --preview flag
description: Terminal command attempted to read email message 370268 via himalaya CLI
resource: agentmemory://observation/obs_my47xxji_eb176b1944d4
tags: ["CLI argument parsing", "email client", "himalaya", "commandrun"]
timestamp: 2026-12-26T09:30:14.670890+00:00
source: agentmemory
session_id: local-c73a8208cd3da1a4254137500ca99c5ed76f78eb62980163be95e1b1b52d8f5a
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read email message 370268 using the himalaya CLI with an unsupported --preview flag. The CLI rejected the argument and displayed the correct usage syntax, though the process exited with code 0. This indicates a flag mismatch between the intended command and the himalaya message read subcommand's accepted parameters.

## Facts
- Command: cd /tmp && /opt/homebrew/bin/himalaya message read 370268 --account default --preview 2>&1 | head -60
- Error: unexpected argument '--preview' found
- Correct usage: himalaya message read --account <NAME> <ID>
- Exit code: 0 despite error output
- Task ID: cron:4146a8cc1cca:ba42e5fa84e04210ae92dff2502dd951
- Tool call ID: call_c18fb0ce45361db8a494e962

## Concepts
- CLI argument parsing
- email client
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
