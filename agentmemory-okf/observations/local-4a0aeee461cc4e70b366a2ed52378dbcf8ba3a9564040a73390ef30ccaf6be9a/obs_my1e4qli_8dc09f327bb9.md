---
type: CommandRun
title: himalaya email envelope list for default account
description: Ran himalaya v2.1.0 to list recent inbox envelopes
resource: agentmemory://observation/obs_my1e4qli_8dc09f327bb9
tags: ["himalaya CLI email client", "Sanoid/Syncoid monitoring", "email inbox triage", "commandrun"]
timestamp: 2026-12-24T10:00:11.430907+00:00
source: agentmemory
session_id: local-4a0aeee461cc4e70b366a2ed52378dbcf8ba3a9564040a73390ef30ccaf6be9a
importance: 4
confidence: 1
---
# Summary

Ran himalaya to list the 25 most recent inbox envelopes on the default account. The inbox contains a mix of newsletters, marketing, financial alerts, and system monitoring reports; notable items include a USAA debit alert and Sanoid/Syncoid monitoring emails flagging warnings and critical issues.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with imap/smtp/jmap/gmail/maildir support
- Default account inbox shows recent emails including ID 370128 "AIRAC Cycle 2613: Your Charts Just Got Busier" from Navigraph News (2026-12-24 09:40)
- USAA debit alert email received (ID 370127, 2026-12-24 08:51)
- Sanoid/Syncoid monitoring reported Warnings (ID 370126) and Critical Issues (ID 370125) from root on 2026-12-24 00:00-06:00
- Multiple syncoid-runner cron reports from davec@carltontc.com for datasets rpool/ROOT/pve-1, dpool, alpha/documentation
- Other inbox items include Affinity, ACME DOLL, Beamer for Mac, Houston Chronicle, Robinhood, Cornell Lab Bird Academy
- Command completed successfully with no error

## Concepts
- himalaya CLI email client
- Sanoid/Syncoid monitoring
- email inbox triage

_Importance: 4 · Confidence: 1_
