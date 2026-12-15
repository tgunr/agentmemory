---
type: FileRead
title: Read email message file
description: Extracting headers from .emlx file
resource: agentmemory://observation/obs_mxo7tw64_a8863fcbfe7a
tags: ["emlx", "email headers", "DKIM", "SPF", "DMARC", "mbox format", "fileread"]
timestamp: 2026-12-15T04:42:47.452787+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 2
confidence: 1
---
# Summary

The agent read the first 40 lines of an .emlx email file located in a local Mail.mbox directory. The content contains SMTP headers and authentication results for an email from Nextdoor.

## Facts
- File path: /Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/[Gmail].mbox/All Mail.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252885.emlx
- Sender domain: email.nextdoor.com
- Recipient: davec@polymicro.net
- Email received on Mon, 14 Dec 2026 15:06:53 -0800 (PST)
- DKIM, SPF, and DMARC authentication passed

## Concepts
- emlx
- email headers
- DKIM
- SPF
- DMARC
- mbox format

## Files
- `/Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/[Gmail].mbox/All Mail.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/5/2/Messages/252885.emlx`

_Importance: 2 · Confidence: 1_
