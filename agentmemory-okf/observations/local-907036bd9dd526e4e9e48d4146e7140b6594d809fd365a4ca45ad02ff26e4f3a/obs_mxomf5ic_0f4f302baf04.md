---
type: CommandRun
title: Explore Himalaya CLI help
description: Investigating himalaya envelope and main command usage
resource: agentmemory://observation/obs_mxomf5ic_0f4f302baf04
tags: ["CLI help documentation", "email envelope management", "multi-backend support", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T11:31:13.956692+00:00
source: agentmemory
session_id: local-907036bd9dd526e4e9e48d4146e7140b6594d809fd365a4ca45ad02ff26e4f3a
importance: 2
confidence: 1
---
# Summary

The user ran help commands for the Himalaya CLI to understand the syntax for listing mail envelopes and general tool usage. This provides the necessary context for interacting with the email backend via the terminal.

## Facts
- The `himalaya envelope list` command lists envelopes ordered by date descending.
- Supports mailbox filtering via `-m, --mailbox` and pagination via `-p, --page` and `-s, --page-size`.
- The `--backend` flag allows forcing specific backends (auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp).
- Output can be formatted as JSON using the `--json` flag.
- Configuration can be overridden via `-c, --config` or via the `HIMALAYA_CONFIG` environment variable.

## Concepts
- CLI help documentation
- email envelope management
- multi-backend support
- himalaya CLI

_Importance: 2 · Confidence: 1_
