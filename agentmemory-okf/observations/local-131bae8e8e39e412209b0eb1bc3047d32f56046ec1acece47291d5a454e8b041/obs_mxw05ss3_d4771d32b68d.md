---
type: CommandRun
title: himalaya version check and envelope list via terminal
description: Ran himalaya CLI to list envelopes from default account on macOS
resource: agentmemory://observation/obs_mxw05ss3_d4771d32b68d
tags: ["himalaya email CLI", "envelope list", "macOS aarch64 build", "commandrun"]
timestamp: 2026-12-20T15:30:15.411452+00:00
source: agentmemory
session_id: local-131bae8e8e39e412209b0eb1bc3047d32f56046ec1acece47291d5a454e8b041
importance: 4
confidence: 1
---
# Summary

A terminal command checked himalaya version and listed the most recent envelopes from the default mail account. himalaya v2.1.0 runs on macOS aarch64 with multiple backend features enabled. The command succeeded and returned a table of recent emails including subjects from Product Hunt, AAA, Anova Culinary, VA, and cron jobs.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64; features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Command: himalaya envelope list --account default -s 25, limited to 60 lines via head
- Command exited successfully (status ok, duration_ms 1678)
- Task ID: cron:4146a8cc1cca:dfcf1be0915a4cf8a1caa907d5da6cbe; Tool call ID: call_705ab450ecc87546d422da83
- Output includes email IDs 369790–369796 with subjects, senders, dates, and sizes

## Concepts
- himalaya email CLI
- envelope list
- macOS aarch64 build

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
