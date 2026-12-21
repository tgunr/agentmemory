---
type: CommandRun
title: Himalaya CLI help, envelope list help, and account list
description: Ran `himalaya --help; himalaya envelope list --help; himalaya account list` (output truncated)
resource: agentmemory://observation/obs_mwnmbept_7253d942a1cd
tags: ["himalaya CLI", "email CLI configuration", "IMAP/JMAP/Gmail/MSGraph backends", "TOML account configuration", "envelope listing", "CLI backend selection", "commandrun"]
timestamp: 2026-11-19T14:00:50.748638+00:00
source: agentmemory
session_id: local-80bbd7d1e1f2fee3cc61e6d12df67e30ab4cd1f8023f1d08ec90ac04ce5c960e
importance: 4
confidence: 1
---
# Summary

The agent investigated the himalaya email CLI's interface before configuring/using it, capturing the full top-level command surface and global flags. Key takeaways are the TOML-based account configuration, backend selection semantics for shared vs protocol commands, and JSON output support. The account list output was truncated, so account state still needs to be re-checked.

## Facts
- himalaya is a Rust email CLI; subcommands: mailbox (mbox), envelope, flag, message (msg), attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure (wizard), account, completion, manual, json-schema.
- Global options: -c/--config (env HIMALAYA_CONFIG, supports `:`-delimited merged config paths), -a/--account, -b/--backend, --json, --log-level/--log (supports off/error/warn/info/debug/trace, falls back to RUST_LOG), --log-file, -h, -V.
- Shared commands (mailboxes/envelopes/flags/messages) use -b/--backend; default `auto` picks the first configured supported backend; explicit values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp. Protocol-specific subcommands ignore --backend.
- First run with no command offers account discovery from the email address; `himalaya configure` re-runs it. Uncovered settings are written by hand in TOML config (accounts are root-level TOML table entries).
- Output was truncated, so the `envelope list --help` details and `himalaya account list` results are not visible in this observation.

## Concepts
- himalaya CLI
- email CLI configuration
- IMAP/JMAP/Gmail/MSGraph backends
- TOML account configuration
- envelope listing
- CLI backend selection

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
