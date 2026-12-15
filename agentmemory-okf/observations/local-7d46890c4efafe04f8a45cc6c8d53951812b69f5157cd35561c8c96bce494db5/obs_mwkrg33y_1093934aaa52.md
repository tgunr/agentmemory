---
type: CommandRun
title: Investigate himalaya CLI capabilities
description: Running help and account list commands
resource: agentmemory://observation/obs_mwkrg33y_1093934aaa52
tags: ["CLI", "email backend", "JSON output", "himalaya envelope list", "commandrun"]
timestamp: 2026-11-17T14:01:08.538797+00:00
source: agentmemory
session_id: local-7d46890c4efafe04f8a45cc6c8d53951812b69f5157cd35561c8c96bce494db5
importance: 3
confidence: 1
---
# Summary

The user executed help commands for the himalaya CLI to understand its envelope listing capabilities and account management. This provides insight into how the tool interacts with various email backends and its command-line interface structure.

## Facts
- The `himalaya envelope list` command supports mailbox filtering, pagination, and backend selection.
- Available backends include: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.
- The `--json` flag enables JSON formatted output for machine readability.
- Configurable via `HIMALAYA_CONFIG` environment variable or `--config` flag.

## Concepts
- CLI
- email backend
- JSON output
- himalaya envelope list

_Importance: 3 · Confidence: 1_
