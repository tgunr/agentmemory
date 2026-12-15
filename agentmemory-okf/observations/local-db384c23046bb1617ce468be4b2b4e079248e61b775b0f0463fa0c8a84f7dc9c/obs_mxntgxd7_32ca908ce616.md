---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list envelopes in INBOX folder
resource: agentmemory://observation/obs_mxntgxd7_32ca908ce616
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T22:00:47.851819+00:00
source: agentmemory
session_id: local-db384c23046bb1617ce468be4b2b4e079248e61b775b0f0463fa0c8a84f7dc9c
importance: 3
confidence: 1
---
# Summary

The user attempted to list envelopes for a specific date using the himalaya CLI tool. The command failed because the --folder argument is invalid for the envelope list subcommand.

## Facts
- Command used: himalaya --account default envelope list --folder INBOX --page-size 50 'date 2026-12-14'
- Error: unexpected argument '--folder' found
- The himalaya CLI does not support the --folder flag for the envelope list command

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
