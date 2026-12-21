---
type: CommandRun
title: Checked Himalaya envelope list help and account list
description: Successful terminal command; output truncated during help text
resource: agentmemory://observation/obs_mxkhghp9_67ef2866f07a
tags: ["Himalaya CLI", "envelope listing", "email account management", "mailbox pagination", "CLI help", "email backend configuration", "commandrun"]
timestamp: 2026-12-12T14:01:13.629365+00:00
source: agentmemory
session_id: local-ec10e594fafcb1eaa922ad57d9eb3c35ca34b01c639f87328d49f88cfb4201fa
importance: 2
confidence: 1
---
# Summary

The agent inspected the Himalaya CLI help for envelope listing and listed configured accounts. The command succeeded, revealing envelope-list options for mailbox selection, pagination, output formatting, backend selection, JSON output, and logging. The output was truncated, so account list results were not visible.

## Facts
- Ran command: himalaya envelope list --help; himalaya account list with timeout 40.
- Command completed successfully in 107 ms with no error message.
- Himalaya envelope list orders envelopes by date descending and supports envelope search for filtering/sorting via the shared search query DSL.
- Options include -m/--mailbox, -p/--page (default 1), -s/--page-size (default fallback 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config, -a/--account, -b/--backend, --json, and --log-level.
- Supported backend values are auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp; default is auto.
- HIMALAYA_CONFIG can provide configuration paths; multiple paths are delimited by ':'.
- Output was truncated before the himalaya account list results were shown.

## Concepts
- Himalaya CLI
- envelope listing
- email account management
- mailbox pagination
- CLI help
- email backend configuration

_Importance: 2 · Confidence: 1_
