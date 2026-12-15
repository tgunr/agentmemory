---
type: CommandRun
title: Discover Himalaya CLI help and envelope list options
description: Exploring the Himalaya email client CLI interface
resource: agentmemory://observation/obs_mxntgz1s_0c07e6359d41
tags: ["CLI help", "email envelope", "backend protocols", "himalaya cli", "commandrun"]
timestamp: 2026-12-14T22:00:50.032651+00:00
source: agentmemory
session_id: local-db384c23046bb1617ce468be4b2b4e079248e61b775b0f0463fa0c8a84f7dc9c
importance: 3
confidence: 1
---
# Summary

The user ran help commands for the Himalaya CLI to understand how to list and filter email envelopes. This provides the necessary syntax for interacting with different mail backends and managing mailbox queries.

## Facts
- Command `himalaya envelope list --help` provides usage for listing envelopes.
- Envelopes can be filtered by mailbox using `-m, --mailbox`.
- The `--backend` flag allows forcing specific protocols like imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, or smtp.
- Output can be formatted as JSON using the `--json` flag.
- The `--account` flag allows overriding the default account configuration.

## Concepts
- CLI help
- email envelope
- backend protocols
- himalaya cli

## Files
- `himalaya`

_Importance: 3 · Confidence: 1_
