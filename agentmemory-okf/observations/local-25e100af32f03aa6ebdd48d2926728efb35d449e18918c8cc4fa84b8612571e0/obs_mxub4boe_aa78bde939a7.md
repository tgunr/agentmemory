---
type: CommandRun
title: himalaya message read --help
description: Ran terminal command to view himalaya email CLI help
resource: agentmemory://observation/obs_mxub4boe_aa78bde939a7
tags: ["himalaya email CLI", "MIME parts", "RFC 5322", "JSON output", "commandrun"]
timestamp: 2026-12-19T11:01:30.014236+00:00
source: agentmemory
session_id: local-25e100af32f03aa6ebdd48d2926728efb35d449e18918c8cc4fa84b8612571e0
importance: 3
confidence: 1
---
# Summary

The agent inspected the help output for himalaya message read to learn how to read email messages from the active account. The command succeeded and revealed MIME part handling, part ID usage for attachment downloads, and output options including raw RFC 5322 and JSON formats.

## Facts
- Executed: /opt/homebrew/bin/himalaya message read --help 2>&1 | head -25
- Tool: terminal, exit code: 0, duration: 1340 ms, status: ok
- himalaya message read renders Date, From, To, Cc, Subject headers then walks MIME parts with one-line summaries
- Each part is prefixed with [ID], matching attachments list ids used by attachments download <ID>
- --raw dumps original RFC 5322 bytes; --json emits full parsed message as JSON
- Usage: himalaya message read [OPTIONS] <ID>; option -m, --mailbox <NAME>

## Concepts
- himalaya email CLI
- MIME parts
- RFC 5322
- JSON output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
