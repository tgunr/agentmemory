---
type: Error
title: IMAP email-fetch heredoc script blocked by dangerous-command guard
description: Attempt to read Atlassian notification emails via Python heredoc was rejected in cron mode
resource: agentmemory://observation/obs_mtcsagr3_1fb851a5ef5b
tags: ["dangerous command approval guard", "heredoc script execution blocked", "cron_mode approval policy", "IMAP email retrieval", "imaplib BODY.PEEK fetch", "himalaya config credential parsing", "error"]
timestamp: 2026-08-28T10:03:29.483987+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_050043
importance: 4
confidence: 1
---
# Summary

The agent tried to inspect recent Jira/Atlassian notification emails by running an inline Python IMAP client via a bash heredoc, reading the Gmail credential from the himalaya config file. The command was rejected outright by the dangerous-command guard because cron jobs run without a user available to approve heredoc script execution. The task requires a non-heredoc alternative (e.g., a saved script file invoked directly, or the himalaya CLI if available) or an explicit config change to approvals.cron_mode: approve.

## Facts
- Command attempted: a Python 3 heredoc (python3 - <<'PY' 2>&1) run from /tmp using imaplib, email, re, os modules.
- Script parsed a password from ~/.config/himalaya/config.toml by regex-matching an echo '...' line, then logged into imap.gmail.com:993 over IMAP4_SSL as davec@polymicro.net (timeout=30).
- Script selected INBOX read-only and searched FROM noreply@po.atlassian.net SINCE 27-Aug-2026, fetching BODY.PEEK[] and printing subject, date, and first 2500 chars of text/plain parts.
- Execution failed: exit_code -1, empty output, error "BLOCKED: Command flagged as dangerous (script execution via heredoc)" — the post_tool_call hook blocks heredoc script execution when no user is present (cron job).
- Remedy suggested by hook: use an alternative approach that avoids heredoc execution, or set approvals.cron_mode: approve in config.yaml.

## Concepts
- dangerous command approval guard
- heredoc script execution blocked
- cron_mode approval policy
- IMAP email retrieval
- imaplib BODY.PEEK fetch
- himalaya config credential parsing

## Files
- `/tmp`
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
