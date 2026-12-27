---
type: CommandRun
title: Read email: inbox triage report (Hermes Agent cron)
description: Important-mail monitor cronjob response for window 2026-12-22 to 2026-12-23
resource: agentmemory://observation/obs_my107i2l_a2cfc80803b3
tags: ["inbox triage", "security breach notification", "API key rotation", "Sanoid/Syncoid backup monitoring", "IMAP multi-account monitoring", "cronjob mail triage", "commandrun"]
timestamp: 2026-12-24T03:30:25.725706+00:00
source: agentmemory
session_id: local-cd7219e5aa0adf334ea9eca0dc5f5c401b9f3e405482ab822103f6c2cbc90be9
importance: 7
confidence: 1
---
# Summary

A terminal command read an email containing the cronjob's inbox-triage report for two IMAP accounts over a 24-hour window. The report flagged two actionable items: a Smithery security breach notice requiring API key rotation, and Sanoid/Syncoid backup failures indicating several datasets may not be landing on the destination host. No replies were needed and no drafts were pending.

## Facts
- Tool read message 114971 from gmail account (davec@carltontc.com) via himalaya
- Email dated Wed, 23 Dec 2026 20:30:34 -0600; From davec@mac.com; To davec@polymicro.net; Subject "Re: Hermes Agent"
- Cronjob "Important-mail monitor" job_id 4146a8cc1cca triaged two IMAP accounts (default=davec@mac.com, gmail=davec@carltontc.com)
- Nothing from manager or family; nothing needing a written reply; no drafts awaiting approval
- Security notice: Smithery unauthorized access on Dec 16 12:30am-12:30pm PT obtained DB login holding account details (email, account name, API keys, connected service names); no evidence copy taken but cannot rule it out; access blocked. Suggested: rotate Smithery API key and revoke unused ones.
- Sanoid/Syncoid alerts from pve (2026-12-23 00:00 CST, two messages): Critical errors in recent syncoid logs; destination root@syncoid.polymicro.net not accessible for data1/data, data1/repository, data1/sources; no snapshots on destination for tank/alpha/media, tank/alpha/sites, tank/dpool
- Borderline unsurfaced item: VoIP.ms low balance $9.21 (to davec@polymicro.net); phone/SMS stops at $0
- Noise included newsletters/notifications (Houston Chronicle, Quora, Harbor Freight, Polymaker, Ground News, Onefinity forum, Robinhood, SiriusXM), receipts/alerts (USAA debit, Amazon shipping, VA prescription, X sign-in/2FA, Plex sign-ins, repair acknowledgements), pve cron output, self-sent "Re: Hermes Agent" messages

## Concepts
- inbox triage
- security breach notification
- API key rotation
- Sanoid/Syncoid backup monitoring
- IMAP multi-account monitoring
- cronjob mail triage

_Importance: 7 · Confidence: 1_
