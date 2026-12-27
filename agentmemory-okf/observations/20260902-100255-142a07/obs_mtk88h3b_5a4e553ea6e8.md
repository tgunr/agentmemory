---
type: CommandRun
title: Himalaya envelope list for eufy returned no message rows
description: Himalaya CLI query against the default account produced an empty envelope table
resource: agentmemory://observation/obs_mtk88h3b_5a4e553ea6e8
tags: ["Himalaya CLI", "IMAP envelope listing", "email body search", "IMAP HIGHESTMODSEQ", "imap-client warnings", "commandrun"]
timestamp: 2026-09-02T15:04:13.701708+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

A Himalaya CLI command listed envelopes for the default account using the body argument `eufy`. IMAP parsing and select warnings were logged, but the command still exited successfully and printed no message rows. The result may mean no matching mail or an IMAP listing/parsing problem worth checking.

## Facts
- Ran `himalaya envelope list --account default body eufy 2>&1 | tail -40` in the terminal.
- The command exited with code 0 and no error field, though combined output included IMAP warnings.
- IMAP client warnings included a rectified missing `text` field, an unsolicited Status response reporting HIGHESTMODSEQ 15388848, and a missing required UNSEEN OK untagged response during select.
- The envelope list output contained only the table header and no message rows.

## Concepts
- Himalaya CLI
- IMAP envelope listing
- email body search
- IMAP HIGHESTMODSEQ
- imap-client warnings

_Importance: 3 · Confidence: 1_
