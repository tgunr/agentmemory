---
type: Notification
title: Cron inbox triage: Smithery breach + pve backup failure surfaced
description: Important-mail monitor (job 4146a8cc1cca) report for 2026-12-22/23 window
resource: agentmemory://observation/obs_mxzviwu3_f41bddbcd7c1
tags: ["inbox triage", "credential rotation", "backup replication failure", "Sanoid Syncoid", "CVE advisory", "notification"]
timestamp: 2026-12-23T08:31:33.819379+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 7
confidence: 1
---
# Summary

A scheduled cron job read email 114940 (gmail), which contained the Important-mail monitor's inbox triage for the last 24 hours. It surfaced two items needing attention today: a Smithery credential-exposure notice and a failed offsite backup replication on pve, plus a TurnKey CVE advisory and a Plex sign-in. No replies or deadlines were present.

## Facts
- Smithery security notice (iCloud 370013, 12-22 19:48 CST): unauthorized access to Smithery systems Dec 16 may have exposed email, account name, Smithery API keys and connected service names; recommended rotate keys and revoke unrecognized sessions.
- pve backup alert (iCloud 370019/370020, 12-23 00:00 CST): Sanoid/Syncoid reports Critical Issues; destination root@syncoid.polymicro.net:data1/{data,repository,sources} not accessible and no snapshots on tank/alpha/media, tank/alpha/sites, tank/dpool — failed offsite replication.
- TurnKey advisory (gmail 114935): NGINX CVE-2026-123007 and kernel CVE-2026-98432; patch and reboot if host runs TurnKey 18/19.
- Plex new sign-in (gmail 114926): account tgunr, device Plexamp, Conroe TX — likely own device.
- No replies needed in window; no deadlines; read-only run; nothing blocked.
- Both accounts (default iCloud davec@mac.com, gmail davec@carltontc.com) connected fine via himalaya v2.1.0; ~30 "Re: Hermes Agent" self-messages counted as noise.

## Concepts
- inbox triage
- credential rotation
- backup replication failure
- Sanoid Syncoid
- CVE advisory

_Importance: 7 · Confidence: 1_
