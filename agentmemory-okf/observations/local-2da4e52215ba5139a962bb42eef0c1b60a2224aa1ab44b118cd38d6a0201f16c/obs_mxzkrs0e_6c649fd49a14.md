---
type: CommandRun
title: himalaya envelope list rejects --folder flag
description: Terminal command execution failed due to unsupported argument
resource: agentmemory://observation/obs_mxzkrs0e_6c649fd49a14
tags: ["himalaya CLI", "command-line argument validation", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T03:30:31.694699+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 4
confidence: 1
---
# Summary

The terminal tool attempted to list email envelopes in the Junk folder using himalaya, but the envelope list subcommand does not accept a --folder argument. The CLI returned a usage error, although the terminal wrapper itself reported success with exit code 0.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default --folder Junk --page-size 10 2>&1 | head -40
- himalaya error: unexpected argument '--folder' found
- Correct usage per himalaya: himalaya envelope list --account <NAME>
- Terminal tool exit_code: 0; wrapper status: ok; is_error: false
- Tool call ID: call_9f73b6e2321a5534ec0f6eea

## Concepts
- himalaya CLI
- command-line argument validation
- terminal command execution

_Importance: 4 · Confidence: 1_
