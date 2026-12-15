---
type: CommandRun
title: Explore Himalaya CLI envelope command
description: Retrieving help documentation for himalaya envelope list
resource: agentmemory://observation/obs_mxno4jon_f9b2191c84e6
tags: ["CLI help documentation", "mail envelopes", "backend abstraction", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T19:31:12.167621+00:00
source: agentmemory
session_id: local-9817207d7e45ebdf8881aa7074c6119aa3f98c96af887c506c3363798048a5aa
importance: 2
confidence: 1
---
# Summary

The user executed help commands for the `himalaya envelope` subcommand to understand its syntax and available options. This provides the necessary context for interacting with mail envelopes and backends via the CLI.

## Facts
- Command `himalaya envelope list` is used to list envelopes across different backends.
- Envelopes are ordered by date descending by default.
- Supports filtering via `envelope search` using a shared DSL.
- Key options include `--mailbox`, `--page`, `--page-size`, `--recipient`, and `--backend`.
- The `--backend` flag supports: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.
- JSON output can be enabled via the `--json` flag.

## Concepts
- CLI help documentation
- mail envelopes
- backend abstraction
- himalaya CLI

## Files
- `himalaya`

_Importance: 2 · Confidence: 1_
