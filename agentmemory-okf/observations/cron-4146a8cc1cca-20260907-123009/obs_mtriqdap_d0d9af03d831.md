---
type: CommandRun
title: himalaya message read --help usage and flags
description: Discovered CLI options for reading emails via himalaya
resource: agentmemory://observation/obs_mtriqdap_d0d9af03d831
tags: ["himalaya CLI", "email message reading", "CLI help usage", "TOML configuration", "seen flag / --preview", "JSON output format", "commandrun"]
timestamp: 2026-09-07T17:32:27.976154+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_123009
importance: 2
confidence: 1
---
# Summary

Ran the help command for the himalaya email CLI's message read subcommand to learn its options before reading messages. Key findings: IDs are required, --preview prevents marking mail as seen, and output can be JSON for scripted parsing. This matters for correctly scripting email reads without mutating mailbox state.

## Facts
- Usage: himalaya message read [OPTIONS] <ID>... where ID is one or more envelope ids.
- Reading a message automatically applies the "seen" flag; use -p/--preview to avoid marking it seen.
- -f/--folder <NAME> selects the folder; default is INBOX.
- --no-headers prints only the body, stripping all headers.
- -H/--header <NAME> sets which headers are visible; defaults come from the TOML config if omitted.
- -a/--account <NAME> overrides the default account (entry at root level of TOML config).
- -c/--config <PATH> overrides the config file path; env var HIMALAYA_CONFIG, paths shell-expanded/canonicalized, extra paths merged with first.
- -o/--output <FORMAT> supports plain (default) or json.
- --debug enables spantrace logs (same as RUST_LOG=debug); --trace enables verbose logs with backtrace (RUST_LOG=trace and RUST_BACKTRACE=1).
- -h/--help prints help summary, -V/--version prints version; command exit_code 0.

## Concepts
- himalaya CLI
- email message reading
- CLI help usage
- TOML configuration
- seen flag / --preview
- JSON output format

_Importance: 2 · Confidence: 1_
