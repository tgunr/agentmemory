---
type: CommandRun
title: Explore Himalaya CLI envelope list command
description: Running help command for himalaya envelope list
resource: agentmemory://observation/obs_mxobstwm_af155c9a5d64
tags: ["CLI help documentation", "mail envelope management", "himalaya CLI", "backend protocols", "commandrun"]
timestamp: 2026-12-15T06:33:56.326465+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the `himalaya envelope list` tool to understand its available options and usage. This provides information on how to list mail envelopes, filter by mailbox, specify backends, and handle pagination or JSON output.

## Facts
- Command used: `himalaya envelope list --help`
- Envelopes are ordered by date descending by default
- Supports mailbox filtering via `-m, --mailbox`
- Supports backend forcing via `-b, --backend` with values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Supports JSON output via `--json` flag
- Configuration can be overridden via `-c, --config` or `HIMALAYA_CONFIG` env var

## Concepts
- CLI help documentation
- mail envelope management
- himalaya CLI
- backend protocols

## Files
- `himalaya`

_Importance: 2 · Confidence: 1_
