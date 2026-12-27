---
type: CommandRun
title: Himalaya IMAP send fails: Gmail Sent folder not found
description: Debug log shows folder alias mismatch when saving sent mail
resource: agentmemory://observation/obs_mtojbrps_4beb86a1d03c
tags: ["IMAP folder aliases", "Gmail special folders", "himalaya email client", "commandrun"]
timestamp: 2026-09-05T15:25:47.914524+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

The himalaya email client failed to save a sent message because it tried to use the IMAP folder "Sent" directly, but Gmail expects the namespaced path "[Gmail]/Sent Mail". Although config.toml defines a mailbox alias mapping sent to "[Gmail]/Sent Mail", the IMAP add-message path did not apply this alias, resulting in a "Folder doesn't exist" error from the server.

## Facts
- himalaya template send attempted to add IMAP message to folder "Sent" with flags seen
- Server returned: unexpected NO response: Folder doesn't exist. (Failure)
- Gmail IMAP requires special folder path "[Gmail]/Sent Mail" rather than plain "Sent"
- Config defines mailbox.alias.sent = "[Gmail]/Sent Mail" but alias was not resolved in the add-message code path
- Account: davec@polymicro.net via imap.gmail.com:993 (IMAP TLS) and smtp.gmail.com:587 (SMTP start-tls)
- Config file located at ~/.config/himalaya/config.toml

## Concepts
- IMAP folder aliases
- Gmail special folders
- himalaya email client

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
