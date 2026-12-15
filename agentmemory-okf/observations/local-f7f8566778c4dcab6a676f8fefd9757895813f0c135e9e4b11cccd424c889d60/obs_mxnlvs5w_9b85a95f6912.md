---
type: CommandRun
title: Himalaya envelope list command failed
description: Attempted to list envelopes using himalaya CLI
resource: agentmemory://observation/obs_mxnlvs5w_9b85a95f6912
tags: ["CLI error handling", "email envelope management", "himalaya cli", "commandrun"]
timestamp: 2026-12-14T18:28:24.020037+00:00
source: agentmemory
session_id: local-f7f8566778c4dcab6a676f8fefd9757895813f0c135e9e4b11cccd424c889d60
importance: 4
confidence: 1
---
# Summary

The attempt to list mail envelopes for the 'default' account failed with exit code 1. Although the help text was successfully retrieved, the actual listing operation did not complete successfully.

## Facts
- Command executed: `himalaya envelope list --help; himalaya envelope list --account default --page-size 20`
- The command returned an error: `exit 1`
- The output provided the help documentation for `himalaya envelope list`
- The `himalaya` tool supports multiple backends including imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp

## Concepts
- CLI error handling
- email envelope management
- himalaya cli

_Importance: 4 · Confidence: 1_
