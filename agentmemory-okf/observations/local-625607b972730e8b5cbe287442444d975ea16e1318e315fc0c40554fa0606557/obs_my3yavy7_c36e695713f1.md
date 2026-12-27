---
type: CommandRun
title: Himalaya email read fails on invalid --no-headers flag
description: Terminal command reading Gmail message 115081
resource: agentmemory://observation/obs_my3yavy7_c36e695713f1
tags: ["CLI argument validation", "himalaya email client", "shell pipeline exit codes", "commandrun"]
timestamp: 2026-12-26T05:00:22.975782+00:00
source: agentmemory
session_id: local-625607b972730e8b5cbe287442444d975ea16e1318e315fc0c40554fa0606557
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read Gmail message 115081 using the himalaya CLI with --no-headers and --preview flags. The command failed because himalaya's message read subcommand does not accept --no-headers, returning a usage error. Despite the CLI failure, the shell exit code was 0 because the output was piped through head -40.

## Facts
- Command executed: /opt/homebrew/bin/himalaya message read --account gmail 115081 --no-headers --preview 2>&1 | head -40
- himalaya error: unexpected argument '--no-headers' found; usage is himalaya message read --account <NAME> <ID>
- Shell exit_code was 0 due to pipe to head -40, though himalaya produced an error
- Duration: 397 ms; tool_call_id: call_fb1c85f1adc942fbedf16761

## Concepts
- CLI argument validation
- himalaya email client
- shell pipeline exit codes

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
