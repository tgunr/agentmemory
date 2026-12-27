---
type: CommandRun
title: Himalaya email client version and envelope list
description: Terminal command checked himalaya version and listed 25 envelopes from default account
resource: agentmemory://observation/obs_mxzim5t8_726b2f4880ea
tags: ["himalaya email client", "terminal email client", "IMAP/JMAP email", "commandrun"]
timestamp: 2026-12-23T02:30:10.412581+00:00
source: agentmemory
session_id: local-7ee467bdcf0bf076e404d2ffbf131edb96b6e6ccfbfc7a87126c38224ec48952
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check the Himalaya email client version and list the first 25 envelopes from the default account. Himalaya v2.1.0 supports multiple protocols including IMAP, JMAP, SMTP, and Gmail. The output shows a mix of system cron notifications and personal emails, confirming the client is functional and configured.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Build features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: /opt/homebrew/bin/himalaya --version; envelope list --account default --page-size 25
- Listed 25 email envelopes including cron syncoid-runner notifications, Smithery security notice, Klarna, Amazon, and newsletters
- Task ID: cron:4146a8cc1cca:27472817b2904ac682ee8a49b8e1fe2b, status ok, duration 1942ms

## Concepts
- himalaya email client
- terminal email client
- IMAP/JMAP email

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
