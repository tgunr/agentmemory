---
type: CommandRun
title: Explore himalaya envelope list CLI
description: Checking help documentation for the himalaya email client
resource: agentmemory://observation/obs_mxo46ogm_0d159a9cbe28
tags: ["CLI help documentation", "email protocol backends", "pagination", "JSON output", "commandrun"]
timestamp: 2026-12-15T03:00:45.526616+00:00
source: agentmemory
session_id: local-413aca9c29a24d9d6bdeede4717d6d7638228638fd6a447009022cf810d2a25e
importance: 2
confidence: 1
---
# Summary

The user executed the help command for `himalaya envelope list` to understand its CLI interface. This provides the necessary flags for interacting with mail envelopes, including mailbox selection, pagination, and backend specification.

## Facts
- The command `himalaya envelope list` is used to list envelopes across various backends.
- Supports filtering by mailbox via `-m` or `--mailbox`.
- Supports pagination via `-p` and `--page-size`.
- Supports backend overrides via `-b` or `--backend` (values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp).
- Output can be formatted as JSON using the `--json` flag.

## Concepts
- CLI help documentation
- email protocol backends
- pagination
- JSON output

## Files
- `himalaya`

_Importance: 2 · Confidence: 1_
