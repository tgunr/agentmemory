---
type: Notification
title: Important-mail monitor triage: VoIP.ms low balance, Smithery breach, syncoid errors
description: Cronjob 4146a8cc1cca daily mail triage across iCloud + Gmail (2026-12-23)
resource: agentmemory://observation/obs_my0of58x_e46d8ed5353e
tags: ["mail monitoring", "VoIP balance alert", "security breach notification", "syncoid ZFS replication", "API key rotation", "notification"]
timestamp: 2026-12-23T22:00:26.961207+00:00
source: agentmemory
session_id: local-b7a067c4f024d07b9693326f706bfc3a36c84a2eeb02691fa2da0d46ed031215
importance: 6
confidence: 1
---
# Summary

Daily important-mail monitor cronjob triaged mail across iCloud and Gmail on 2026-12-23. Three items need attention: VoIP.ms account low balance ($9.21), a Smithery account breach requiring API key rotation, and syncoid replication errors on the pve ZFS host. A USAA debit to Robinhood was flagged informational only.

## Facts
- VoIP.ms account 581289 balance $9.21, below $10 threshold; refill at https://voip.ms/payment
- Smithery security notice: unauthorized access Dec 16 12:30am-12:30pm PT via database login exposed email, account name, Smithery API keys, connected service names; no evidence data copied but cannot rule out; access now blocked; rotate API keys; questions to security@smithery.ai
- Backup monitoring: "Critical Issues on pve (root)" — errors found in recent syncoid logs on ZFS replication host; warrants review before next run
- USAA debit alert: $150.00 from account ending 5479 to Robinhood Debits on 12/23, consistent with Robinhood transfer-bonus mail
- Emails read via himalaya: Gmail message 114954 (VoIP.ms) and 114965 (Hermes Thread / cronjob response)

## Concepts
- mail monitoring
- VoIP balance alert
- security breach notification
- syncoid ZFS replication
- API key rotation

## Files
- `/tmp`

_Importance: 6 · Confidence: 1_
