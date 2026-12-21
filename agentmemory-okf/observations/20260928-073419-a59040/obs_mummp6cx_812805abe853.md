---
type: CommandRun
title: Himalaya envelope search CLI help
description: Ran himalaya envelope search --account default --help to inspect shared email envelope query syntax and options.
resource: agentmemory://observation/obs_mummp6cx_812805abe853
tags: ["Himalaya CLI", "envelope search", "email query DSL", "mailbox aliases and backend selection", "TOML configuration", "JSON output", "IMAP/JMAP backends", "commandrun"]
timestamp: 2026-09-29T12:04:22.253445+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The terminal command inspected the help for Himalaya's shared envelope search command, including query syntax, pagination, mailbox/account/backend selection, and logging/output options. This is useful for scripting or debugging email envelope searches across configured backends. The captured help was truncated near the logging options, so later details may be incomplete.

## Facts
- Command: himalaya envelope search --account default --help; help describes shared envelope search across backends using a search query DSL.
- Usage: himalaya envelope search [OPTIONS] [QUERY]...; trailing positional args are filter and/or sort clauses targeting Date: sent-at for dates and case-insensitive substring matching for text.
- Query conditions include date <yyyy-mm-dd>, after <yyyy-mm-dd>, from <pattern>, to <pattern>, subject <pattern>, body <pattern>, and flag seen|answered|flagged|draft; combine with and/or/not and group with parentheses.
- Sorting uses order by date|from|to|subject [asc|desc]...; -m/--mailbox looks up mailbox names via [mailbox.alias] case-insensitively and accepts raw backend-native ids, returning them verbatim when no alias matches; omitting mailbox falls back to the id mapped to inbox.
- Pagination: -p/--page starts at 1 default; -s/--page-size defaults to merged envelope.list.page-size config or hard fallback 25.
- Display options include -w/--max-width columns, -r/--recipient renders To: instead of From:, and --has-attachment populates ATT.
- -c/--config overrides config path, shell-expands/canonicalizes, supports multiple paths colon-separated and HIMALAYA_CONFIG; additional paths are merged with the first to separate public/private configs; -a/--account overrides default account by TOML root table.
- -b/--backend forces backend for cross-protocol shared commands only (mailboxes, envelopes, flags, messages); protocol-specific subcommands ignore it; auto picks first supported configured backend, explicit uses only it and bails if no matching config/implementation; possible values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.
- --json enables JSON string output for data or errors; --log-level accepts off, error, warn, info, debug, trace (alias --log) and overrides RUST_LOG; --log-file appends logs to a file instead of stderr.
- Help output was truncated after the --log-file description.

## Concepts
- Himalaya CLI
- envelope search
- email query DSL
- mailbox aliases and backend selection
- TOML configuration
- JSON output
- IMAP/JMAP backends

_Importance: 3 · Confidence: 1_
