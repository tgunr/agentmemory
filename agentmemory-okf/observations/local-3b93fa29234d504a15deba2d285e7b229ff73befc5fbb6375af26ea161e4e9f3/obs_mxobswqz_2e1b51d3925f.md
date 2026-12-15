---
type: CommandRun
title: Explore Himalaya CLI help
description: Running help commands for himalaya and himalaya envelope
resource: agentmemory://observation/obs_mxobswqz_2e1b51d3925f
tags: ["CLI", "email protocols", "IMAP", "JMAP", "SMTP", "message envelopes", "commandrun"]
timestamp: 2026-12-15T06:34:00.011905+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 2
confidence: 1
---
# Summary

The user executed help commands for the Himalaya CLI to understand its command structure and subcommands. This revealed the existence of an envelope management system and the various protocol backends supported by the tool.

## Facts
- The `himalaya` tool is a CLI for managing emails.
- `himalaya envelope` is used to manage envelopes (message headers subset) via a shared API.
- Supported backends include: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp.
- The CLI supports a `--json` flag for machine-readable output.
- Configuration can be overridden via `HIMALAYA_CONFIG` or the `-c/--config` flag.

## Concepts
- CLI
- email protocols
- IMAP
- JMAP
- SMTP
- message envelopes

_Importance: 2 · Confidence: 1_
