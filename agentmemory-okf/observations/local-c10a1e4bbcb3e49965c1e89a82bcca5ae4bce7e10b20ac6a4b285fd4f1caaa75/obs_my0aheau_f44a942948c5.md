---
type: CommandRun
title: himalaya envelope search CLI help output
description: Retrieved help for the himalaya mail search command
resource: agentmemory://observation/obs_my0aheau_f44a942948c5
tags: ["himalaya CLI", "mail search query DSL", "envelope search", "commandrun"]
timestamp: 2026-12-23T15:30:17.382674+00:00
source: agentmemory
session_id: local-c10a1e4bbcb3e49965c1e89a82bcca5ae4bce7e10b20ac6a4b285fd4f1caaa75
importance: 2
confidence: 1
---
# Summary

The terminal command successfully returned the help documentation for the himalaya envelope search subcommand. This establishes the available query DSL, sorting options, and flags for searching mail envelopes, which is useful for constructing future mail search commands. No errors occurred and the output was truncated by head -60.

## Facts
- Command `/opt/homebrew/bin/himalaya envelope search --help` exited with code 0 and printed usage for `himalaya envelope search [OPTIONS] [QUERY]...`.
- Query DSL conditions include `date <yyyy-mm-dd>`, `after <yyyy-mm-dd>`, `from <pattern>`, `to <pattern>`, `subject <pattern>`, `body <pattern>`, and `flag <seen|answered|flagged|draft>`; clauses combine with and/or/not and can be grouped with parentheses.
- Sorting uses `order by <date|from|to|subject> [asc|desc]`.
- Options include -m/--mailbox, -p/--page (default 1), -s/--page-size (uses merged envelope.list.page-size or falls back to 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config, and -a/--account.

## Concepts
- himalaya CLI
- mail search query DSL
- envelope search

_Importance: 2 · Confidence: 1_
