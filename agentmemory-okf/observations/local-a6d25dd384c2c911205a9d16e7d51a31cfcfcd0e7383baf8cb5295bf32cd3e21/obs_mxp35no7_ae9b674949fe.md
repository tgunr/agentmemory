---
type: CommandRun
title: List Gmail envelopes using himalaya
description: Terminal command to fetch recent emails and search for "Reset" subject
resource: agentmemory://observation/obs_mxp35no7_ae9b674949fe
tags: ["CLI email client", "himalaya", "Gmail API", "commandrun"]
timestamp: 2026-12-15T19:19:44.407674+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to inspect the Gmail inbox via the himalaya CLI. The command first listed recent messages and then attempted to filter for messages containing "Reset" in the subject line to locate specific account-related information.

## Facts
- Used `himalaya envelope list` command with `--account gmail`
- Initial listing requested a page size of 25
- Follow-up search attempted for emails with subject "Reset"
- Recent emails include threads regarding "Hermes Agent" and "Termination of Workbench Account Access"

## Concepts
- CLI email client
- himalaya
- Gmail API

_Importance: 3 · Confidence: 1_
