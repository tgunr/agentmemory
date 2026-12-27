---
type: CommandRun
title: Viewed TOML config lines 120-140
description: sed extraction from /tmp/him-sample2.toml
resource: agentmemory://observation/obs_mtojbcjq_3378219861cd
tags: ["TOML configuration", "mailbox aliases", "IMAP special-use roles", "account configuration sections", "commandrun"]
timestamp: 2026-09-05T15:25:28.259817+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 2
confidence: 1
---
# Summary

A terminal sed command extracted lines 120-140 from a TOML configuration file, revealing documentation about mailbox alias precedence and the beginning of account section definitions. The comments explain default mailbox fallback behavior and manual IMAP role configuration. This matters for understanding multi-account mail client setup and default mailbox resolution.

## Facts
- Lines 120-140 document mailbox alias overrides where account entries override global entries of the same name
- The `inbox` entry is the implicit default mailbox shared commands fall back to when `-m/--mailbox` is not passed
- Commented-out examples show mailbox.alias.inbox, .sent, .drafts, and .trash with IMAP/Gmail-style values
- IMAP special-use roles are not auto-discovered and must be set by hand
- Account sections use `[accounts.NAME]` and are selected via `-a/--account` or `default = true`
- Configuration references JMAP, Gmail, Graph, and IMAP mail systems

## Concepts
- TOML configuration
- mailbox aliases
- IMAP special-use roles
- account configuration sections

## Files
- `/tmp/him-sample2.toml`

_Importance: 2 · Confidence: 1_
