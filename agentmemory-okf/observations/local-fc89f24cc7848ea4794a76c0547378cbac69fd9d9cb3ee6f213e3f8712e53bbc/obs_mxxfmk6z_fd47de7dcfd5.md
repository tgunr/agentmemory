---
type: CommandRun
title: Himalaya envelope search for 2026-12-21 default account
description: Cron task listed mailbox envelopes and saved the output to /tmp/env_default_21.txt
resource: agentmemory://observation/obs_mxxfmk6z_fd47de7dcfd5
tags: ["Himalaya email CLI", "envelope search", "mailbox listing", "terminal command", "table parsing", "commandrun"]
timestamp: 2026-12-21T15:30:57.851997+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 2
confidence: 1
---
# Summary

The agent queried the default Himalaya mailbox for envelopes dated 2026-12-21 and saved the listing to /tmp/env_default_21.txt. The file contained 11 lines, and a Python parser was run to extract selected columns from table-formatted rows without errors.

## Facts
- Ran a terminal command in /tmp using himalaya envelope search with account default and date 2026-12-21, page-size 200.
- Wrote the envelope search output to /tmp/env_default_21.txt.
- wc -l reported 11 lines in /tmp/env_default_21.txt.
- A Python post-processing step filtered lines containing a box-drawing character and printed selected columns 0, 2, 3, and 4.
- Execution succeeded with exit code 0 and no error message.

## Concepts
- Himalaya email CLI
- envelope search
- mailbox listing
- terminal command
- table parsing

## Files
- `/tmp/env_default_21.txt`

_Importance: 2 · Confidence: 1_
