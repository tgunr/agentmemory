---
type: CommandRun
title: Himalaya CLI help output retrieved
description: Terminal command inspected the Himalaya email CLI help
resource: agentmemory://observation/obs_my13fqh7_311bddd4c9ed
tags: ["Himalaya CLI", "email management", "command help", "CLI configuration options", "TOML configuration", "commandrun"]
timestamp: 2026-12-24T05:00:48.715617+00:00
source: agentmemory
session_id: local-88a49b9729565514a23d6813f10bdd8ca4f5dfc46539cadb1f1dc2ee9cfec081
importance: 2
confidence: 1
---
# Summary

The agent checked Himalaya's help to learn its available email CLI commands and options. The output confirmed it is a command-line email manager with subcommands for mailbox, message, account, protocol-specific, and configuration operations.

## Facts
- Ran `/opt/homebrew/bin/himalaya --help 2>&1 | sed -n '1,40p'`; exit code was 0 with no error.
- Himalaya is described as a CLI to manage emails. Running it with no command offers first-time account generation discovered from the email address, which `himalaya configure` does again later.
- Top-level commands include mailbox/mbox, envelope, flag, message/msg, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure/wizard, account, completion, manual, json-schema, and help.
- The `-c, --config <PATH>` option overrides the default configuration file path; paths are shell-expanded and canonicalized where applicable, and multiple paths can be combined with `:` like `$PATH`; env var is `HIMALAYA_CONFIG`.
- The help output also begins an `-a, --account <NAME>` option for account selection.

## Concepts
- Himalaya CLI
- email management
- command help
- CLI configuration options
- TOML configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
