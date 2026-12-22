---
type: CommandRun
title: himalaya envelope list fails with unsupported --folder flag
description: Terminal command attempted to list Junk folder envelopes for gmail and default accounts
resource: agentmemory://observation/obs_mxw4h9i4_370407b6be0e
tags: ["himalaya CLI", "command-line argument validation", "commandrun"]
timestamp: 2026-12-20T17:31:08.764515+00:00
source: agentmemory
session_id: local-b0d5250a966c2cdf2b175df26dca6ae6215701465f14683da16b976e22e8e099
importance: 3
confidence: 1
---
# Summary

A terminal command tried to list envelopes from the Junk folder for both gmail and default accounts using the himalaya CLI, but both invocations failed because himalaya envelope list does not accept a --folder argument; it only accepts --account <NAME>. The error was returned by himalaya itself, while the shell wrapper reported success.

## Facts
- Command: himalaya envelope list --account gmail --folder Junk --page-size 15 and same for default account
- Error: unexpected argument '--folder' found
- Correct usage: himalaya envelope list --account <NAME> (no --folder support)
- Both gmail and default accounts produced the same error
- Command duration: 244ms; wrapper status: ok; exit_code: 0

## Concepts
- himalaya CLI
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
