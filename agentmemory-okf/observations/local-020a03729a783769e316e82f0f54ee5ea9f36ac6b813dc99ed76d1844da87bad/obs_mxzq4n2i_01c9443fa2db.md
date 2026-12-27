---
type: CommandRun
title: Himalaya envelope list help output
description: Terminal inspection of himalaya CLI options for envelope listing
resource: agentmemory://observation/obs_mxzq4n2i_01c9443fa2db
tags: ["himalaya CLI", "envelope listing", "TOML configuration", "mail backend selection", "CLI pagination", "commandrun"]
timestamp: 2026-12-23T06:00:29.898033+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 1
confidence: 1
---
# Summary

A terminal command inspected `himalaya envelope list --help` to capture CLI usage and options. It returned successful help text without errors, providing a reference for mailbox/envelope listing, pagination, rendering, attachment detection, and backend/account selection.

## Facts
- Command `/opt/homebrew/bin/himalaya envelope list --help 2>&1 | head -60` completed with exit code 0 and no error.
- Help states envelopes are ordered by date descending and that `envelope search` can filter/sort using the shared query DSL.
- `envelope list` supports mailbox alias lookup via `-m/--mailbox`, pagination via `-p/--page` and `-s/--page-size`, with fallback page size 25 when neither config nor option is set.
- Options include `-w/--max-width`, `-r/--recipient` for To instead of From, opt-in `--has-attachment` that may cost an extra lookup per envelope, `-c/--config` with `HIMALAYA_CONFIG`, `-a/--account`, and `-b/--backend`.
- `--backend` is only consumed by shared commands (`mailboxes`, `envelopes`, `flags`, `messages`); protocol-specific subcommands ignore it and use their own backend. `auto` picks the first configured supported backend, while an explicit backend bails if the account has no matching config block or no implementation.
- Config paths are shell-expanded and canonicalized, can be merged, and multiple paths can be colon-delimited; account names map to root-level TOML entries.

## Concepts
- himalaya CLI
- envelope listing
- TOML configuration
- mail backend selection
- CLI pagination

_Importance: 1 · Confidence: 1_
