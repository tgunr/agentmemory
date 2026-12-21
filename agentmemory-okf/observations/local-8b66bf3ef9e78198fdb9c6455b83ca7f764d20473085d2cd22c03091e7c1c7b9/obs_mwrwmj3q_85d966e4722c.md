---
type: CommandRun
title: himalaya envelope list help and default account listing
description: Inspected himalaya CLI options and attempted listing envelopes for the default account
resource: agentmemory://observation/obs_mwrwmj3q_85d966e4722c
tags: ["himalaya CLI", "envelope list", "email mailbox aliases", "CLI help output", "backend selection", "commandrun"]
timestamp: 2026-11-22T14:00:30.515773+00:00
source: agentmemory
session_id: local-8b66bf3ef9e78198fdb9c6455b83ca7f764d20473085d2cd22c03091e7c1c7b9
importance: 3
confidence: 1
---
# Summary

The agent queried himalaya's envelope list help and then ran a listing for the default account. The help output documents mailbox, paging, width, recipient, attachment, config, account, backend, JSON, and logging options, but the truncated output hides whether the listing returned any envelopes or an error.

## Facts
- Command run: `himalaya envelope list --help; himalaya envelope list --account default` (timeout 20s).
- Envelopes are ordered by date descending (most recent first); use `envelope search` to filter/sort via the shared search query DSL.
- Options: -m/--mailbox <NAME> (alias lookup in [mailbox.alias] case-insensitively, raw backend ids accepted; falls back to inbox alias), -p/--page <N> (default 1), -s/--page-size <N> (falls back to merged envelope.list.page-size config, hard fallback 25), -w/--max-width <COLUMNS>.
- -r/--recipient renders To: instead of From: (useful for sent folders); --has-attachment populates ATT column (opt-in as it may cost extra lookup per envelope).
- -c/--config <PATH> (env HIMALAYA_CONFIG) supports multiple colon-delimited paths merged with the first; -a/--account <NAME> overrides default account (root-level TOML table entry).
- -b/--backend defaults to auto; possible values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp. Only shared commands (mailboxes, envelopes, flags, messages) consume it; protocol-specific subcommands ignore it.
- --json enables JSON output; --log-level/--log (off, error, warn, info, debug, trace; falls back to RUST_LOG); --log-file <PATH> appends logs to file; -h/--help and -V/--version available.
- Output was truncated, so the actual envelope listing result for account "default" is not visible in this observation.

## Concepts
- himalaya CLI
- envelope list
- email mailbox aliases
- CLI help output
- backend selection

_Importance: 3 · Confidence: 1_
