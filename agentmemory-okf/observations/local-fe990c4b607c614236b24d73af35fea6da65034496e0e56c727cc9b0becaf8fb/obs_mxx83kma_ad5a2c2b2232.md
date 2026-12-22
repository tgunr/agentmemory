---
type: CommandRun
title: Himalaya email CLI version check and envelope list attempt
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxx83kma_ad5a2c2b2232
tags: ["himalaya", "email CLI", "envelope list", "command-line argument error", "commandrun"]
timestamp: 2026-12-21T12:00:14.626539+00:00
source: agentmemory
session_id: local-fe990c4b607c614236b24d73af35fea6da65034496e0e56c727cc9b0becaf8fb
importance: 3
confidence: 1
---
# Summary

A terminal command was run to check the himalaya version and list email envelopes for date 2026-12-21 using the default account. The version printed successfully, but the `envelope list` subcommand does not accept a positional `date` argument, producing a usage error. This indicates the command syntax needs correction for date-filtered envelope listing.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command `/opt/homebrew/bin/himalaya envelope list --account default date 2026-12-21` failed with error: unexpected argument 'date' found
- Exit code was 0 despite himalaya error; tool status ok
- Task ID: cron:4146a8cc1cca:c3936552072949168dbd0976a971ad1f

## Concepts
- himalaya
- email CLI
- envelope list
- command-line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
