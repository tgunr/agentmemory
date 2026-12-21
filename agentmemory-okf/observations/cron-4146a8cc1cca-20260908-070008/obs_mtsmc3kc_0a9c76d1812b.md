---
type: CommandRun
title: Inspect himalaya email CLI help output
description: Top-level Himalaya CLI help captured via terminal
resource: agentmemory://observation/obs_mtsmc3kc_0a9c76d1812b
tags: ["Himalaya CLI", "email management", "command reference", "output formats", "CLI configuration", "commandrun"]
timestamp: 2026-09-08T12:01:06.806204+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_070008
importance: 2
confidence: 1
---
# Summary

Ran himalaya --help and captured the top-level command reference. The output documents an email management CLI with commands for accounts, folders, envelopes, flags, messages, attachments, templates, manual pages, and shell completions, along with global configuration and logging options.

## Facts
- Himalaya is described as a CLI to manage emails.
- Top-level subcommands are account, folder (alias mailbox), envelope, flag, message, attachment, template, manual, completion, and help.
- Global options include -c/--config to override the config path with HIMALAYA_CONFIG env support, -o/--output for plain or json output with default plain, --debug for spantrace logs, and --trace for verbose logs with backtrace.
- Help options are -h/--help and -V/--version; the command exited with code 0.

## Concepts
- Himalaya CLI
- email management
- command reference
- output formats
- CLI configuration

_Importance: 2 · Confidence: 1_
