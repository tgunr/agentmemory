---
type: CommandRun
title: Himalaya CLI account help and invalid config subcommand
description: Terminal exploration of himalaya account interface and config command
resource: agentmemory://observation/obs_mtehb9a4_dc1232db2ca5
tags: ["CLI help exploration", "himalaya email client", "account configuration", "commandrun"]
timestamp: 2026-08-29T14:31:43.031791+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_093007
importance: 3
confidence: 1
---
# Summary

The agent ran `himalaya account --help` to inspect the account management interface, then attempted `himalaya config` which returned an unrecognized subcommand error. This confirms that account configuration goes through `himalaya account configure` rather than a top-level `config` command.

## Facts
- `himalaya account` subcommands: configure, doctor, list, help
- `himalaya account` options: -c/--config PATH, -o/--output FORMAT (plain/json), --debug
- HIMALAYA_CONFIG environment variable overrides default configuration file path
- `--debug` is equivalent to setting RUST_LOG=debug
- `himalaya config` is an unrecognized subcommand

## Concepts
- CLI help exploration
- himalaya email client
- account configuration

_Importance: 3 · Confidence: 1_
