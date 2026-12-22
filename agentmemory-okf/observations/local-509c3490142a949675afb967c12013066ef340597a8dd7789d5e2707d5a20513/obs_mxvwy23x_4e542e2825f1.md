---
type: CommandRun
title: Inspected himalaya mail envelopes for default account
description: Terminal command run at 2026-12-20T14:00:15Z using /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_mxvwy23x_4e542e2825f1
tags: ["himalaya CLI", "email envelope listing", "default IMAP account", "shell tail pipeline", "macOS aarch64 build", "commandrun"]
timestamp: 2026-12-20T14:00:15.404684+00:00
source: agentmemory
session_id: local-509c3490142a949675afb967c12013066ef340597a8dd7789d5e2707d5a20513
importance: 2
confidence: 1
---
# Summary

The agent checked the installed himalaya CLI and listed recent mail envelopes for the default account. The result confirms a working himalaya installation and shows recent inbox items, but the listing was truncated before all 20 messages were visible.

## Facts
- himalaya version v2.1.0 built for macOS aarch64 with features smtp imap jmap gmail m2dir rustls-ring msgraph maildir pimdir.
- Command ran himalaya envelope list for account default with page size 20 and piped output through tail -40.
- Latest envelope ID 369784: subject PlugMate Pro: World's Smallest Portable Privacy Computer, sender BackerHome, date 2026-12-20 13:50+00:00, size 58.17 KiB.
- Listed messages descend from ID 369784 to at least ID 369769, including Kickstarter/BackerHome campaigns, newsletters, and cron job notifications from davec@carltontc.com.
- Cron subjects include syncoid-runner cleanup commands for datasets beta/ai, alpha/sources, rpool/ROOT/pve-1, alpha/work, and alpha/data.
- The displayed output was truncated after entry 369769.

## Concepts
- himalaya CLI
- email envelope listing
- default IMAP account
- shell tail pipeline
- macOS aarch64 build

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
