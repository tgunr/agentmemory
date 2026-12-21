---
type: CommandRun
title: himalaya CLI installed but default account lacks imap backend
description: Checked for himalaya binary, version, and attempted IMAP envelope listing
resource: agentmemory://observation/obs_mwz1ufth_931c65cdce47
tags: ["himalaya CLI", "IMAP email backend", "account configuration error", "cron task", "CLI troubleshooting", "commandrun"]
timestamp: 2026-11-27T14:01:00.821560+00:00
source: agentmemory
session_id: local-804da977aa83d82cb2cac8074a642fe4b4229c693e6e296375202c62adaa4088
importance: 5
confidence: 1
---
# Summary

The himalaya email CLI is installed with IMAP support compiled in, but listing envelopes failed because the account named "default" has no imap backend configured. The fix lies in the himalaya config file (account/backend definition), not the binary; the CLI itself is present and functional. Verbose logging via --log-level was suggested for further diagnosis.

## Facts
- Binary located at /opt/homebrew/bin/himalaya (also searched ~/.local/bin/himalaya)
- Version: himalaya v2.1.0, built with features +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build: macos aarch64; git revision unknown
- Command failed (exit 1) on `himalaya envelope list --backend imap --account default --page-size 25`
- Error message: "No backend matching `imap` is configured for this account"
- CLI suggested running with --log-level for more verbose logs
- Command timeout was 15s; tool call took ~505ms
- Ran under cron task cron:a9b330e497a5

## Concepts
- himalaya CLI
- IMAP email backend
- account configuration error
- cron task
- CLI troubleshooting

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
