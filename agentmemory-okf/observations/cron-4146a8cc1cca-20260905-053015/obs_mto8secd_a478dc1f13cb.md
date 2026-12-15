---
type: CommandRun
title: Verify Himalaya installation
description: Checking for the existence and version of the Himalaya email client
resource: agentmemory://observation/obs_mto8secd_a478dc1f13cb
tags: ["himalaya email client", "imap", "smtp", "maildir", "commandrun"]
timestamp: 2026-09-05T10:30:47.961605+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_053015
importance: 2
confidence: 1
---
# Summary

The system checked for the presence of the Himalaya email client using 'which' and '--version'. The command confirmed that Himalaya v1.1.0 is available in the system path with various protocols enabled.

## Facts
- Himalaya is installed at /opt/homebrew/bin/himalaya
- Version: v1.1.0
- Enabled features: smtp, wizard, pgp-commands, imap, maildir, sendmail
- Platform: macos aarch64

## Concepts
- himalaya email client
- imap
- smtp
- maildir

_Importance: 2 · Confidence: 1_
