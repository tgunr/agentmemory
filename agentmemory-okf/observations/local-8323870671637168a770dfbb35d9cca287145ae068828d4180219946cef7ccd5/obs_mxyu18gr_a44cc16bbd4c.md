---
type: CommandRun
title: Himalaya envelope list help inspected
description: Terminal help query for Himalaya CLI envelope listing options
resource: agentmemory://observation/obs_mxyu18gr_a44cc16bbd4c
tags: ["Himalaya CLI", "email envelope listing", "CLI paging options", "terminal table formatting", "commandrun"]
timestamp: 2026-12-22T15:02:03.291604+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 2
confidence: 1
---
# Summary

A terminal help query for the Himalaya CLI envelope list command returned successful documentation for mailbox selection, paging, page size, and table width. The output was cut early, so only the first several options were captured.

## Facts
- The terminal command /opt/homebrew/bin/himalaya envelope list --help piped through head -30 completed successfully with exit code 0 and no error.
- Himalaya help describes listing envelopes for the active account regardless of the underlying backend, with envelopes ordered by date descending and most recent first.
- It states envelope search can filter and/or sort envelopes using the shared search query DSL.
- envelope list usage is himalaya envelope list [OPTIONS]; omitting mailbox falls back to the id mapped to the inbox alias.
- Options observed include -m/--mailbox for a mailbox name looked up against mailbox.alias case-insensitively, with raw backend-native ids accepted and returned verbatim when no alias matches.
- -p/--page is the page number starting at 1 with default 1; the most recent envelopes are on page 1.
- -s/--page-size sets the maximum envelopes per page; when omitted it uses the merged envelope.list.page-size config value, otherwise a hard fallback of 25.
- -w/--max-width sets the maximum rendered table width in terminal columns and overrides comfy-table auto-detection; columns shrink with ellipsis if needed.
- Output was truncated after the -r/--recipient option header by head -30, so the remaining option details were not observed.

## Concepts
- Himalaya CLI
- email envelope listing
- CLI paging options
- terminal table formatting

_Importance: 2 · Confidence: 1_
