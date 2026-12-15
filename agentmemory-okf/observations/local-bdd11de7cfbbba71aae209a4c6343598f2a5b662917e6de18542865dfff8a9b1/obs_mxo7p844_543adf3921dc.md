---
type: CommandRun
title: Check himalaya envelope list help
description: Exploring CLI options for listing email envelopes
resource: agentmemory://observation/obs_mxo7p844_543adf3921dc
tags: ["CLI help", "email envelopes", "himalaya CLI", "backend abstraction", "commandrun"]
timestamp: 2026-12-15T04:39:09.652933+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the `himalaya envelope list` tool to understand its CLI arguments. This provides the capabilities for listing, filtering, and paginating email envelopes across various backends.

## Facts
- Command used: `himalaya envelope list --help`
- Supports mailbox filtering via `-m, --mailbox`
- Supports backend forcing via `-b, --backend` (auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp)
- Supports JSON output via `--json` flag
- Pagination is supported via `-p` (page) and `-s` (page-size)

## Concepts
- CLI help
- email envelopes
- himalaya CLI
- backend abstraction

_Importance: 2 · Confidence: 1_
