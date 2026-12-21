---
type: CommandRun
title: himalaya envelope list rejected date argument
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mxw6l68h_6e114d3e078d
tags: ["himalaya CLI", "email envelope list", "command-line argument validation", "commandrun"]
timestamp: 2026-12-20T18:30:10.385738+00:00
source: agentmemory
session_id: local-a8d9c7052460ce709afc2ee9d479c2c32677043fc5d8b73bde5eb92b0487eb0b
importance: 4
confidence: 1
---
# Summary

The agent ran himalaya --version successfully, then tried to list email envelopes filtered by date 2026-12-20. The himalaya CLI does not accept a positional date argument for the envelope list subcommand, producing a usage error. This shows the date-filtering approach needs to use a different flag or subcommand.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Supported features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command attempted: himalaya envelope list --account default date 2026-12-20
- Error returned: unexpected argument 'date' found for envelope list subcommand
- Tool exit code: 0, is_error: false, duration: 555ms

## Concepts
- himalaya CLI
- email envelope list
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
