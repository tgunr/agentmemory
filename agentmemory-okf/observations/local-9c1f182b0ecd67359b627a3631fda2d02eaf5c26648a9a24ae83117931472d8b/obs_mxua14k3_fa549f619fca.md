---
type: CommandRun
title: himalaya envelope list rejects --folder argument
description: Terminal command execution returned exit code 2
resource: agentmemory://observation/obs_mxua14k3_fa549f619fca
tags: ["himalaya email CLI", "command-line argument validation", "terminal command error", "commandrun"]
timestamp: 2026-12-19T10:31:01.203331+00:00
source: agentmemory
session_id: local-9c1f182b0ecd67359b627a3631fda2d02eaf5c26648a9a24ae83117931472d8b
importance: 4
confidence: 1
---
# Summary

A terminal command tried to list email envelopes from iCloud and Gmail INBOX using himalaya with the --folder flag, but the CLI rejected it because envelope list only accepts --account <NAME>. Both invocations failed with exit code 2, showing the flag is unsupported for this subcommand.

## Facts
- Command attempted: himalaya envelope list --account default --folder INBOX --page-size 25 (and --account gmail)
- Error message: unexpected argument '--folder' found
- CLI usage: himalaya envelope list --account <NAME>
- Exit code: 2, is_error: true
- Accounts affected: default (iCloud) and gmail

## Concepts
- himalaya email CLI
- command-line argument validation
- terminal command error

_Importance: 4 · Confidence: 1_
