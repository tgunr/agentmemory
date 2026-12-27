---
type: CommandRun
title: himalaya envelope list CLI help options
description: Inspected himalaya mail CLI envelope list usage for paging, mailbox/account selection, and backend options.
resource: agentmemory://observation/obs_mxzvhd2v_8865329b5ce0
tags: ["himalaya CLI", "envelope list", "email mailboxes", "IMAP/JMAP backends", "TOML configuration", "commandrun"]
timestamp: 2026-12-23T08:30:21.559546+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 3
confidence: 1
---
# Summary

Ran the himalaya envelope list help command to learn CLI syntax for listing mail envelopes. The help covers paging, mailbox and account selection, backend selection, JSON and log verbosity options, and an opt-in attachment column. This helps script mailbox listing without guessing CLI behavior.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list --help successfully with no error.
- himalaya envelope list lists envelopes for the active account regardless of backend; envelopes are ordered by date descending with most recent first; use envelope search to filter or sort with the shared search query DSL.
- -m/--mailbox selects a mailbox by name looked up case-insensitively against mailbox alias config; raw backend-native ids are accepted and returned verbatim when no alias matches; omitting it falls back to the id mapped to the inbox alias.
- -p/--page starts at page 1; -s/--page-size uses the merged envelope.list.page-size config when omitted and otherwise falls back to 25; -w/--max-width overrides comfy-table auto-detection and columns shrink with ellipsis.
- -r/--recipient renders To recipients instead of From senders, useful for sent folders; --has-attachment populates the ATT column but may cost an extra lookup per envelope depending on backend, so it is opt-in.
- -c/--config overrides the default config path; paths are shell-expanded and canonicalized, merged with the first path, and multiple paths can be colon-delimited like PATH; HIMALAYA_CONFIG env var is also supported.
- -a/--account selects an account name from the root-level table in the TOML config; -b/--backend applies only to shared commands such as mailboxes, envelopes, flags, and messages, while protocol-specific subcommands ignore it.
- --backend default is auto, which picks the first configured supported backend; an explicit value uses only that backend and bails if the account has no matching config block or the operation lacks implementation; possible values are auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp.
- --json enables JSON string output for data or errors; --log-level overrides RUST_LOG and supports off, error, warn, info, debug, and trace, while omitted log level consults RUST_LOG with per-target filters via env_logger.

## Concepts
- himalaya CLI
- envelope list
- email mailboxes
- IMAP/JMAP backends
- TOML configuration

_Importance: 3 · Confidence: 1_
