---
type: CommandRun
title: Read 5 emails via himalaya: backup warnings, Smithery breach, USAA debit
description: Terminal command using himalaya to inspect default-account email IDs for monitoring and security alerts.
resource: agentmemory://observation/obs_mxzzrywq_8d9ec5cb137e
tags: ["Himalaya email CLI", "Sanoid/Syncoid backup monitoring", "Smithery security incident", "USAA debit alerts", "cron email triage", "commandrun"]
timestamp: 2026-12-23T10:30:34.874808+00:00
source: agentmemory
session_id: local-bb290ec3fb6861301bc4e2814b65a0f0f7b3976508b107364f0a7dafaeaccd02
importance: 6
confidence: 1
---
# Summary

A terminal command read five default-account emails with himalaya to review recent alerts. Findings included Sanoid/Syncoid backup sync failures on pve, a Smithery data-breach notice mentioning possible API-key exposure, and a USAA $150 debit to Robinhood, while one email body was truncated.

## Facts
- Command looped over email IDs 370020, 370019, 370013, 370023, and 370022 using /opt/homebrew/bin/himalaya message read --account default with head -35; it completed in 6039 ms with status ok and no error.
- Email 370020 was from root <davec@carltontc.com> to root@localhost, dated 2026-12-23 00:00:35 -0600, subject "Sanoid/Syncoid Monitoring: Critical Issues"; it reported critical issues on pve and errors in recent syncoid logs.
- Email 370019 was from root <davec@carltontc.com> to root@localhost, dated 2026-12-23 00:00:35 -0600, subject "Sanoid/Syncoid Monitoring: Warnings"; it listed root@syncoid.polymicro.net:data1/data, data1/repository, and data1/sources as not accessible, plus no snapshots on tank/alpha/media, tank/alpha/sites, or tank/dpool.
- Email 370013 was from Smithery Security Team <updates@security.smithery.ai> to davec@mac.com, dated 2026-12-23 01:48:00 +0000, subject "Security notice: your Smithery account details"; it said unauthorized access to Smithery systems occurred on Dec 16 from about 12:30am to 12:30pm Pacific and obtained a database login, potentially exposing email address, account name, Smithery API keys, and connected service names, with no evidence of a copy taken but not ruled out; access was blocked as of Dec 16 8:15pm Pacific and security@smithery.ai was the contact.
- Email 370023 was from USAA <USAA.Customer.Service@mailcenter.usaa.com> to davec@mac.com, dated 2026-12-23 08:29:24 +0000, subject "Debit Alert for Your USAA Bank Account"; it reported a $150.00 debit from account ending 5479 to ROBINHOOD DEBITS on 12/23/26 and referenced a USAA account ending in 3304.
- Email 370022 output was truncated after its header dated 2026-12-23 02:01:15 -0500, so its body was unavailable in this observation.

## Concepts
- Himalaya email CLI
- Sanoid/Syncoid backup monitoring
- Smithery security incident
- USAA debit alerts
- cron email triage

_Importance: 6 · Confidence: 1_
