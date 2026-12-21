---
type: CommandRun
title: Read local mail spool revealing bounced backup alert
description: tail -60 /var/mail/davec | head -70
resource: agentmemory://observation/obs_mtoj4mwc_dbe2ed4a09ff
tags: ["Postfix email bounce / SMTP relay authorization", "syncoid backup monitoring and ZFS replication errors", "sanoid/syncoid health alerts", "commandrun"]
timestamp: 2026-09-05T15:20:15.064008+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 7
confidence: 1
---
# Summary

Reading the local mail spool revealed a bounced backup-check email that could not be delivered to Google due to SMTP authorization restrictions. The message contained critical backup infrastructure alerts: over 1.4 million syncoid errors in 7 days, a hung syncoid process with no log activity, and an offsite pool at 96% capacity. This indicates both email delivery configuration issues and serious backup replication problems needing investigation.

## Facts
- Command: tail -60 /var/mail/davec 2>/dev/null | head -70, exit code 0
- Bounced email from backup-check@hermes to davec@polymicro.net, Postfix Queue-ID BF5E62E156DD8
- Delivery failed: 550-5.7.1 from aspmx.l.google.com, IP 98.96.55.218 not authorized to send mail directly to Google servers
- Alert subject: [BACKUP CHECK] PROBLEMS: 1462158 critical syncoid errors (last 7d), syncoid RUNNING but NO log activity in 30min (hung?), offsite data1 96% full
- Sanoid: ACTIVE; Syncoid: 1462158 errors/7d, 1 running, log-active-30m: N
- Tank pool: ONLINE 52% full (20T total, 10.6T used); Offsite data1: FULL/UNREACHABLE 96% full (1.71T total)
- Top error logs last 7d: dpool.log 1203150, alpha/media.log 139620, beta/3cl.log 48340
- Suggested check: /var/log/syncoid/*.log for details

## Concepts
- Postfix email bounce / SMTP relay authorization
- syncoid backup monitoring and ZFS replication errors
- sanoid/syncoid health alerts

## Files
- `/var/mail/davec`

_Importance: 7 · Confidence: 1_
