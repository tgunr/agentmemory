---
type: CommandRun
title: Explore himalaya CLI help documentation
description: Discovering envelope and command usage for himalaya
resource: agentmemory://observation/obs_mxok9o3h_38e72614e57b
tags: ["CLI help documentation", "mail protocol backends", "JSON output", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T10:30:58.877714+00:00
source: agentmemory
session_id: local-52f7dfa651a8caf1ca3fd93ac421e24c17c9dc326f53d11e3b61abf9ddf645c6
importance: 3
confidence: 1
---
# Summary

The user executed multiple help commands to understand the CLI structure of the 'himalaya' mail client. This provides insight into how to list envelopes, manage accounts, and specify backends for mail operations.

## Facts
- Command `himalaya envelope list` allows listing envelopes with options for mailbox, pagination, and recipient rendering.
- The `--backend` flag supports auto-detection or specific values: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.
- `himalaya` supports JSON output via the `--json` flag.
- Configuration can be overridden via `--config` or controlled via the `HIMALAYA_CONFIG` environment variable.

## Concepts
- CLI help documentation
- mail protocol backends
- JSON output
- himalaya CLI

_Importance: 3 · Confidence: 1_
