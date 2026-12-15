---
type: discovery
title: Explore Himalaya CLI envelope commands
description: Checking help documentation for envelope management
resource: agentmemory://observation/obs_mxnywe4q_27fb10a709d9
tags: ["CLI help documentation", "email envelope management", "multi-backend support", "himalaya CLI", "discovery"]
timestamp: 2026-12-15T00:32:47.498563+00:00
source: agentmemory
session_id: local-63ef0e08c64efce856783310363a6b6ed2855b0b4c19d5146dffdd0408066ed2
importance: 2
confidence: 1
---
# Summary

The user executed help commands for the Himalaya CLI to understand the syntax and available options for the `envelope` subcommand. This provides the necessary context for managing email envelopes and navigating different mail backends via the CLI.

## Facts
- Command `himalaya envelope list` is used to list envelopes across different backends.
- Envelopes are ordered by date descending by default.
- Supported backends include imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp.
- The `--mailbox` option allows filtering by mailbox name or alias.
- The `--recipient` flag can be used to switch view from senders to recipients.
- The `--json` flag enables JSON output for machine readability.

## Concepts
- CLI help documentation
- email envelope management
- multi-backend support
- himalaya CLI

## Files
- `himalaya`

_Importance: 2 · Confidence: 1_
