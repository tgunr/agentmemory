---
type: CommandRun
title: himalaya envelope list help inspected
description: Terminal help query for himalaya envelope listing options
resource: agentmemory://observation/obs_mxxejt8k_f1d21c17a3cb
tags: ["himalaya CLI", "email envelope listing", "terminal command help", "mail backend abstraction", "paging and page size configuration", "commandrun"]
timestamp: 2026-12-21T15:00:49.988845+00:00
source: agentmemory
session_id: local-184cad55fb7d2d2b31b1d877ce8d9a9c9b9b21a12f17e5dd7886995e46c2dbbc
importance: 2
confidence: 1
---
# Summary

The agent ran the himalaya CLI help command to learn envelope listing behavior before using it. The command succeeded and exposed mailbox, paging, width, recipient, attachment, and config options relevant to programmatic or manual mail retrieval.

## Facts
- Command /opt/homebrew/bin/himalaya envelope list --help was run with timeout 60 and completed with exit code 0 and no error.
- Command output was merged from stderr and stdout and limited to the first 40 lines by head, so later help text may be missing.
- himalaya envelope list lists envelopes for the active account regardless of backend, ordered by date descending with most recent first; envelope search can filter and/or sort using the shared search query DSL.
- -m/--mailbox selects a mailbox by looking up [mailbox.alias] case-insensitively; raw backend-native ids are accepted and returned verbatim when no alias matches, and when omitted it falls back to the id mapped to the inbox alias.
- -p/--page is the page number starting at 1 with default 1; -s/--page-size sets envelopes per page, otherwise uses merged envelope.list.page-size config with hard fallback 25.
- -w/--max-width sets rendered table width in terminal columns and overrides comfy-table auto-detection; columns shrink with ellipsis if needed.
- -r/--recipient renders To recipients instead of From senders, useful for sent folders.
- --has-attachment populates the ATT column but can cost an extra lookup per envelope depending on backend and is opt-in.
- -c/--config overrides the default configuration file path; given paths are shell-expanded then canonicalized if applicable.

## Concepts
- himalaya CLI
- email envelope listing
- terminal command help
- mail backend abstraction
- paging and page size configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
