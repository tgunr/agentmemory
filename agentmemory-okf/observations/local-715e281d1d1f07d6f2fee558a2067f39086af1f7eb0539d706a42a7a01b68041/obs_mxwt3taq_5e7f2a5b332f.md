---
type: CommandRun
title: himalaya envelope list --help executed via cron
description: Exploring himalaya CLI email client envelope listing command
resource: agentmemory://observation/obs_mxwt3taq_5e7f2a5b332f
tags: ["himalaya", "CLI email client", "envelope list command", "commandrun"]
timestamp: 2026-12-21T05:00:31.634501+00:00
source: agentmemory
session_id: local-715e281d1d1f07d6f2fee558a2067f39086af1f7eb0539d706a42a7a01b68041
importance: 2
confidence: 1
---
# Summary

A cron task ran himalaya envelope list --help to inspect the CLI email client's envelope listing subcommand. The help output confirms envelope listing supports filtering by mailbox, pagination, width control, recipient rendering, attachment flags, config override, and account selection. The command succeeded with exit code 0.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya envelope list --help 2>&1 | head -50
- Tool: terminal, task ID cron:4146a8cc1cca:6ed585e85cde42cca6e8393e5f9f86f6
- Exit code 0, status ok, duration 226ms
- himalaya envelope list lists envelopes for active account regardless of backend
- Envelopes ordered by date descending, most recent first
- Options include: --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config, --account
- Default page size fallback is 25 when config not set

## Concepts
- himalaya
- CLI email client
- envelope list command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
