---
type: CommandRun
title: Himalaya envelope CLI help inspected
description: Terminal command showed options for himalaya envelope list and envelope search.
resource: agentmemory://observation/obs_my1ga0ua_adc135f7647f
tags: ["Himalaya mail CLI", "envelope list", "envelope search query DSL", "mailbox aliases", "TOML configuration", "JSON output", "commandrun"]
timestamp: 2026-12-24T11:00:17.218447+00:00
source: agentmemory
session_id: local-80176429860e699316c023fd529bacb7efc8209b74b8a8fe63dc572b14a6a42f
importance: 3
confidence: 1
---
# Summary

The terminal command inspected help for the himalaya envelope list and envelope search subcommands. It confirmed paging, mailbox/account/backend/config options, JSON output, and the shared search query DSL, while the search help output was truncated. This metadata can guide later mail envelope queries without re-running broad help.

## Facts
- Executed /opt/homebrew/bin/himalaya envelope list --help and envelope search --help through terminal; status ok, no error.
- himalaya envelope list lists envelopes for the active account across backends, ordered by date descending; it supports mailbox aliases or backend ids, paging with -p/--page and -s/--page-size, default page size 25, table width control, recipient display, attachment detection, JSON output, config paths, account override, and backend selection.
- himalaya envelope search uses the shared search query DSL to filter and sort envelopes; the full search help output was truncated in the observation.
- Envelope list options include -r/--recipient to render To: instead of From:, --has-attachment to populate ATT but possibly costing an extra lookup per envelope, -c/--config for merged config paths, and -b/--backend with possible values auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.
- Logging can be controlled with --log-level values including off and error, otherwise RUST_LOG is consulted.

## Concepts
- Himalaya mail CLI
- envelope list
- envelope search query DSL
- mailbox aliases
- TOML configuration
- JSON output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
