---
type: CommandRun
title: Himalaya email read command failed with unsupported --no-headers flag
description: Attempted to read messages 114801 (gmail) and 369760 (default) via himalaya CLI
resource: agentmemory://observation/obs_mxwllu20_64d4c95136f9
tags: ["himalaya CLI email client", "command line argument error", "email message reading", "commandrun"]
timestamp: 2026-12-21T01:30:35.496257+00:00
source: agentmemory
session_id: local-03c774395329fad06c0d1f394c193ffaa98399e24964101111875c54597a8705
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read two email messages using the himalaya CLI with a --no-headers flag that the himalaya message read subcommand does not accept. Both the gmail account (message 114801) and default account (message 369760) reads failed with the same argument error, showing the correct usage is himalaya message read --account <NAME> <ID>.

## Facts
- Command used: /opt/homebrew/bin/himalaya message read --account gmail --no-headers 114801
- Command also tried: /opt/homebrew/bin/himalaya message read --account default --no-headers 369760
- Error: unexpected argument '--no-headers' found for both attempts
- himalaya message read usage: himalaya message read --account <NAME> <ID>
- Tip from CLI: pass '--no-headers' as a value using '-- --no-headers'
- Exit code was 0 despite errors being printed to stdout/stderr

## Concepts
- himalaya CLI email client
- command line argument error
- email message reading

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
