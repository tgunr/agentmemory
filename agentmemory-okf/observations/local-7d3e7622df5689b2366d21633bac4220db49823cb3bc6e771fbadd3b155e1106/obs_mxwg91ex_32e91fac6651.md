---
type: CommandRun
title: himalaya message read fails due to invalid -p flag
description: Terminal command attempted to read emails with incorrect CLI syntax
resource: agentmemory://observation/obs_mxwg91ex_32e91fac6651
tags: ["CLI argument parsing", "himalaya email client", "shell pipeline error masking", "commandrun"]
timestamp: 2026-12-20T23:00:40.425403+00:00
source: agentmemory
session_id: local-7d3e7622df5689b2366d21633bac4220db49823cb3bc6e771fbadd3b155e1106
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to read email messages using the himalaya CLI, but used an invalid -p flag. The himalaya message read command accepts a positional ID argument, not a -p flag, causing all three message read attempts (two from default account, one from gmail account) to fail with "unexpected argument '-p' found". The shell pipeline returned exit code 0 despite the errors.

## Facts
- Tool: terminal, command used himalaya message read with --account and -p flags
- Error: "unexpected argument '-p' found" - himalaya message read expects a positional ID argument, not -p flag
- Attempted to read messages 369815 and 369812 from account "default"
- Attempted to read message 114801 from account "gmail"
- All three invocations failed with the same argument error
- Shell pipeline exit code was 0 despite himalaya errors

## Concepts
- CLI argument parsing
- himalaya email client
- shell pipeline error masking

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
