---
type: CommandRun
title: himalaya envelope list --help inspected
description: CLI email client help output for envelope list command
resource: agentmemory://observation/obs_mxw4hawk_d1080be9aa39
tags: ["CLI email client", "himalaya", "envelope list", "commandrun"]
timestamp: 2026-12-20T17:31:10.580331+00:00
source: agentmemory
session_id: local-b0d5250a966c2cdf2b175df26dca6ae6215701465f14683da16b976e22e8e099
importance: 3
confidence: 1
---
# Summary

A terminal command was run to display the help output for the himalaya CLI email client's envelope list subcommand. The command succeeded, revealing usage and options for listing email envelopes with pagination, mailbox filtering, and width control.

## Facts
- Command executed: cd ~; /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -30
- Exit code: 0, status: ok, no error, duration 207ms
- himalaya envelope list lists envelopes for the active account, ordered by date descending (most recent first)
- Options include: --mailbox, --page, --page-size, --max-width, --recipient
- Default page is 1; default page-size fallback is 25 when config is unset
- Task ID: cron:4146a8cc1cca:b57c760355074883adfd4e4d996eda90

## Concepts
- CLI email client
- himalaya
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
