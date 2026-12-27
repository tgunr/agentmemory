---
type: CommandRun
title: himalaya envelope list fails with invalid --folder argument
description: Terminal command attempted to list Gmail INBOX envelopes using unsupported flag
resource: agentmemory://observation/obs_my2jxe4r_9cfdc706f745
tags: ["himalaya CLI", "command-line argument validation", "email envelope listing", "commandrun"]
timestamp: 2026-12-25T05:30:12.555052+00:00
source: agentmemory
session_id: local-df0026309cc64ffad14866c6edc6ccebc9e97ac89e1d27fb08978057378a5e46
importance: 4
confidence: 1
---
# Summary

A terminal command was run to list email envelopes from the Gmail INBOX using himalaya CLI, but it failed because the --folder argument is not supported by the himalaya envelope list subcommand. The tool wrapper reported status ok, but the command output shows a usage error indicating only --account is accepted. This reveals a mismatch between the intended email folder filtering and the actual CLI capabilities.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 15 2>&1 | tail -30
- Tool output: error: unexpected argument '--folder' found
- Correct usage per himalaya: envelope list --account <NAME>
- Exit code from shell pipeline: 0, but himalaya returned usage error
- Task ID: cron:4146a8cc1cca:a411ab07815c47f08d20687f921c629f
- Tool call ID: call_ffb1865e4ddd32700f23bfa7

## Concepts
- himalaya CLI
- command-line argument validation
- email envelope listing

_Importance: 4 · Confidence: 1_
