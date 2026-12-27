---
type: CommandRun
title: Himalaya envelope list help and folder list check
description: Inspected CLI options and confirmed folder subcommand is unavailable
resource: agentmemory://observation/obs_my43nkdh_c9de8f594ebb
tags: ["himalaya CLI", "email envelope listing", "mailbox alias", "commandrun"]
timestamp: 2026-12-26T07:30:12.581040+00:00
source: agentmemory
session_id: local-fb073e97ef326e936590d48a6819a6158312905e215d17e10d85574fbf962484
importance: 4
confidence: 1
---
# Summary

The command checked the available envelope listing options and attempted to list folders for the default account. Himalaya supports mailbox-scoped envelope listing with pagination and recipient display, but this installed version does not provide a folder subcommand.

## Facts
- himalaya envelope list lists envelopes for the active account, ordered by date descending.
- Options include -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, and --has-attachment.
- Mailbox names are resolved against [mailbox.alias] case-insensitively, with raw backend-native ids accepted.
- himalaya folder list failed with "unrecognized subcommand 'folder'".

## Concepts
- himalaya CLI
- email envelope listing
- mailbox alias

_Importance: 4 · Confidence: 1_
