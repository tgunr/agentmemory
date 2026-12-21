---
type: CommandRun
title: Himalaya envelope list CLI help output
description: Inspected `himalaya envelope list --help` options, showing output format and logging flags
resource: agentmemory://observation/obs_mtf70dhj_d89a15b90215
tags: ["Himalaya email CLI", "envelope list command", "CLI output format (plain/json)", "RUST_LOG debug/trace logging", "commandrun"]
timestamp: 2026-08-30T02:31:05.283857+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_213011
importance: 1
confidence: 1
---
# Summary

The user ran the help command for `himalaya envelope list` and inspected the trailing 30 lines of output. This reveals the CLI supports structured JSON output via `--output json`, useful for scripting or parsing envelope listings. The logging flags provide insight into debugging capabilities for the Himalaya mail client.

## Facts
- `himalaya envelope list --help` documents global output format options `-o/--output <FORMAT>` accepting `plain` (default) or `json`.
- `--debug` enables logs with spantrace, equivalent to setting `RUST_LOG=debug`.
- `--trace` enables verbose logs with backtrace, equivalent to `RUST_LOG=trace` and `RUST_BACKTRACE=1`.
- Standard `-h/--help` and `-V/--version` options are available.
- The command exited with code 0.

## Concepts
- Himalaya email CLI
- envelope list command
- CLI output format (plain/json)
- RUST_LOG debug/trace logging

_Importance: 1 · Confidence: 1_
