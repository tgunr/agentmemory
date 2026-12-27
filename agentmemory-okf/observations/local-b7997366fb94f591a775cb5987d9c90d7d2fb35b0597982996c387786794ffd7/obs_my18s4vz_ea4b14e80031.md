---
type: CommandRun
title: Sanoid/Syncoid warning email read via himalaya
description: Read monitoring email 370126 from the default mail account
resource: agentmemory://observation/obs_my18s4vz_ea4b14e80031
tags: ["Sanoid/Syncoid", "ZFS snapshots", "monitoring email", "himalaya mail client", "commandrun"]
timestamp: 2026-12-24T07:30:25.343713+00:00
source: agentmemory
session_id: local-b7997366fb94f591a775cb5987d9c90d7d2fb35b0597982996c387786794ffd7
importance: 3
confidence: 1
---
# Summary

A scheduled terminal call read email 370126 from the default account, revealing ZFS sync monitoring warnings. The report indicates inaccessible destination datasets and missing snapshots across several backup paths, which is important for diagnosing backup/sync failures.

## Facts
- Email 370126 is from root <davec@carltontc.com> to root@localhost, dated Thu, 24 Dec 2026 00:00:34 -0600, subject "Sanoid/Syncoid Monitoring: Warnings".
- Report lists warnings on pve: destination root@syncoid.polymicro.net:data1/data, data1/repository, and data1/sources are not accessible.
- Report lists no snapshots found on destination tank/alpha/media, tank/alpha/sites, and tank/dpool.
- Command used: cd /tmp && /opt/homebrew/bin/himalaya message read --account default 370126; exit code 0, no error.

## Concepts
- Sanoid/Syncoid
- ZFS snapshots
- monitoring email
- himalaya mail client

_Importance: 3 · Confidence: 1_
