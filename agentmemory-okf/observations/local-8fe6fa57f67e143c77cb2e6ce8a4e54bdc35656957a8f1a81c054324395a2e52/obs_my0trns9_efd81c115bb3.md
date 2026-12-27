---
type: CommandRun
title: himalaya CLI version check and envelope list syntax error
description: Attempted to list emails by date for iCloud and Gmail accounts
resource: agentmemory://observation/obs_my0trns9_efd81c115bb3
tags: ["himalaya CLI", "email envelope listing", "CLI argument syntax", "commandrun"]
timestamp: 2026-12-24T00:30:08.937759+00:00
source: agentmemory
session_id: local-8fe6fa57f67e143c77cb2e6ce8a4e54bdc35656957a8f1a81c054324395a2e52
importance: 2
confidence: 1
---
# Summary

The command confirmed himalaya v2.1.0 is installed but the attempted date-based envelope listing syntax was invalid for both iCloud and Gmail accounts. The CLI expects filtering via options rather than a positional "date" argument, so the email retrieval needs to be re-run with proper flags.

## Facts
- himalaya version v2.1.0 (+smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir), macOS aarch64
- Command: himalaya envelope list --account default date 2026-12-23 failed with "unexpected argument 'date' found"
- Same failure occurred for --account gmail
- Correct usage is "himalaya envelope list [OPTIONS]"; date filtering must use options, not positional args

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument syntax

_Importance: 2 · Confidence: 1_
