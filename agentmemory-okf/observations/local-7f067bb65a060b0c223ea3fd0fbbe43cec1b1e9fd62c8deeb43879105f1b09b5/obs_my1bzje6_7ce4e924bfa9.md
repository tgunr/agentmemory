---
type: CommandRun
title: Himalaya CLI version check and failed envelope list
description: Terminal command execution for email client inspection
resource: agentmemory://observation/obs_my1bzje6_7ce4e924bfa9
tags: ["Himalaya email client", "CLI command-line interface", "email envelope listing", "commandrun"]
timestamp: 2026-12-24T09:00:09.582137+00:00
source: agentmemory
session_id: local-7f067bb65a060b0c223ea3fd0fbbe43cec1b1e9fd62c8deeb43879105f1b09b5
importance: 3
confidence: 1
---
# Summary

A terminal command checked the Himalaya email client version and attempted to list envelopes for a specific date. The version check succeeded showing v2.1.0 with multiple protocol supports, but the envelope list command failed because `date` is not a valid argument for `himalaya envelope list`. Despite the error message, the pipeline exited with code 0.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Supported features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command `himalaya envelope list --account default date 2026-12-24` failed with "error: unexpected argument 'date' found"
- Pipeline exited with code 0 despite the CLI error

## Concepts
- Himalaya email client
- CLI command-line interface
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
