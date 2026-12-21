---
type: CommandRun
title: himalaya envelope CLI help output
description: Displays usage, subcommands and global options for `himalaya envelope`
resource: agentmemory://observation/obs_mtruhg71_46368803f7da
tags: ["himalaya CLI", "email envelopes", "CLI help and usage", "config file override", "JSON output format", "commandrun"]
timestamp: 2026-09-07T23:01:27.223299+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 3
confidence: 1
---
# Summary

Queried the help documentation for the `himalaya envelope` subcommand to learn how to list and search email envelopes. The output confirms subcommands `list` and `thread`, config override and output-format options, and logging flags, providing the syntax needed to run envelope queries in plain or JSON form.

## Facts
- Usage: `himalaya envelope [OPTIONS] <COMMAND>`
- Subcommands: `list` (search/sort envelopes as a list), `thread` (search/sort envelopes as a thread), `help`
- An envelope is a small message representation containing a backend-provided identifier, flags, and a few headers
- `-c, --config <PATH>` overrides the default config file path; paths are shell-expanded then canonicalized; if the first path is not a valid file the wizard offers to help create it, and other paths are merged with the first (splitting public vs. private config); env var `HIMALAYA_CONFIG`
- `-o, --output <FORMAT>` values: `plain` (default) or `json` (JSON-compatible object)
- `--debug` enables logs with spantrace, equivalent to `RUST_LOG=debug`
- `--trace` enables verbose logs with backtrace, equivalent to `RUST_LOG=trace` plus `RUST_BACKTRACE=1`
- Flags `-h, --help` (full help) and `-V, --version` are available
- Command exited with code 0 and no errors

## Concepts
- himalaya CLI
- email envelopes
- CLI help and usage
- config file override
- JSON output format

_Importance: 3 · Confidence: 1_
