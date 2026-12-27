---
type: CommandRun
title: himalaya envelope list --help executed
description: Terminal command run to inspect Himalaya email CLI envelope list options
resource: agentmemory://observation/obs_mxynjgqg_f838aa367e35
tags: ["CLI email client", "himalaya envelope list", "email backend configuration", "コマンドラインメールクライアント", "commandrun"]
timestamp: 2026-12-22T12:00:16.504990+00:00
source: agentmemory
session_id: local-5d72cee371ae28a5387c773852053923b4ca3e2b8b55cc7351e9b728755fe668
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to display the help for `himalaya envelope list`. The command succeeded and returned detailed option documentation for listing email envelopes across multiple supported backends. This helps understand the CLI's envelope listing capabilities and configuration options.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help
- Status: ok, no error, duration 244ms
- Task ID: cron:4146a8cc1cca:649f42cc5e2a4da5b25fbdb7e859b5d7
- Tool call ID: call_abb6273a174fd70e4d5da9c6
- himalaya is a CLI email client supporting backends: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- envelope list lists envelopes for active account, ordered by date descending
- Config file path env var: HIMALAYA_CONFIG
- Default page size fallback is 25; default page is 1
- Options include --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config, --account, --backend, --json, --log-level

## Concepts
- CLI email client
- himalaya envelope list
- email backend configuration
- コマンドラインメールクライアント

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
