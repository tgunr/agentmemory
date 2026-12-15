---
type: Error
title: CLI Syntax Error: himalaya envelope list
description: Command failed due to unexpected 'after' argument
resource: agentmemory://observation/obs_mxnlvnli_b1ccd9615a75
tags: ["CLI argument error", "himalaya CLI", "error"]
timestamp: 2026-12-14T18:28:18.102409+00:00
source: agentmemory
session_id: local-f7f8566778c4dcab6a676f8fefd9757895813f0c135e9e4b11cccd424c889d60
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes filtered by a date using the 'after' argument failed. The CLI returned a usage error indicating that 'after' is an unexpected argument for the envelope list command.

## Facts
- Command attempted: himalaya envelope list --account default --page-size 25 after 2026-12-11
- Exit code: 2
- The 'after' argument is not recognized by the himalaya CLI

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
