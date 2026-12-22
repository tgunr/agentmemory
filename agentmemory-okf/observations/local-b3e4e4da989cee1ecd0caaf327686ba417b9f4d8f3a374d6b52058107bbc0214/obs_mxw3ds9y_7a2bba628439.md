---
type: CommandRun
title: himalaya message read fails with unsupported --no-headers flag
description: Terminal command attempted to read email message 369793 via himalaya CLI
resource: agentmemory://observation/obs_mxw3ds9y_7a2bba628439
tags: ["himalaya email CLI", "command-line flag validation error", "terminal command execution", "commandrun"]
timestamp: 2026-12-20T17:00:26.854411+00:00
source: agentmemory
session_id: local-b3e4e4da989cee1ecd0caaf327686ba417b9f4d8f3a374d6b52058107bbc0214
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read email message 369793 using the himalaya CLI with an unsupported --no-headers flag. The command failed because himalaya message read does not accept --no-headers, printing a usage error instead of message content. This indicates a mismatch between the expected CLI interface and the actual himalaya version installed.

## Facts
- Command executed: /opt/homebrew/bin/himalaya message read 369793 --account default --no-headers 2>>&1 | head -40
- Error returned: unexpected argument '--no-headers' found
- himalaya message read usage: himalaya message read --account <NAME> <ID>
- Exit code was 0 despite the usage error being printed
- Task ID: cron:4146a8cc1cca:e66f5bfed1994371a1f74c694a36f144

## Concepts
- himalaya email CLI
- command-line flag validation error
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
