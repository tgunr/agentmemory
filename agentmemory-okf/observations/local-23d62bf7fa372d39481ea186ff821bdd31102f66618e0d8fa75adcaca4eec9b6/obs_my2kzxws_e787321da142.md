---
type: CommandRun
title: himalaya envelope list fails with unexpected --folder argument
description: Terminal command returned exit code 2 due to unsupported flag
resource: agentmemory://observation/obs_my2kzxws_e787321da142
tags: ["himalaya CLI", "command-line argument error", "email envelope listing", "commandrun"]
timestamp: 2026-12-25T06:00:11.116121+00:00
source: agentmemory
session_id: local-23d62bf7fa372d39481ea186ff821bdd31102f66618e0d8fa75adcaca4eec9b6
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using himalaya with a --folder flag, but the himalaya CLI does not support --folder for the envelope list subcommand. The command exited with code 2 and returned a usage error showing only --account is accepted. This matters because it reveals incorrect CLI syntax was used for retrieving email envelope data.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 40 2>&1
- Error: unexpected argument '--folder' found; exit code 2
- Correct usage per error output: himalaya envelope list --account <NAME> (no --folder flag supported)
- Task ID: cron:4146a8cc1cca:b81bc5a62d2f46f38c0c06cb076a4b2a
- Tool call ID: call_45f304f2d355ef5a269b8fb9

## Concepts
- himalaya CLI
- command-line argument error
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
