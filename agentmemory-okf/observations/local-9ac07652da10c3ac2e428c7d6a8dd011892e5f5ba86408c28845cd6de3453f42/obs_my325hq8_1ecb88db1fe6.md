---
type: CommandRun
title: Read monitoring emails about Sanoid/Syncoid storage issues
description: himalaya CLI read messages 370208 and 370207 from default account
resource: agentmemory://observation/obs_my325hq8_1ecb88db1fe6
tags: ["Sanoid/Syncoid ZFS replication monitoring", "email alerting via himalaya CLI", "storage infrastructure health", "ZFS snapshots", "commandrun"]
timestamp: 2026-12-25T14:00:23.552592+00:00
source: agentmemory
session_id: local-9ac07652da10c3ac2e428c7d6a8dd011892e5f5ba86408c28845cd6de3453f42
importance: 5
confidence: 1
---
# Summary

The terminal tool executed a himalaya command to read two monitoring emails. The first reported critical syncoid log errors on pve; the second warned that multiple ZFS destinations on syncoid.polymicro.net are inaccessible and several snapshot datasets are missing. This indicates active storage replication problems needing attention.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370208 and 370207
- Exit code: 0, status: ok, no errors
- Message 370208 subject: "Sanoid/Syncoid Monitoring: Critical Issues" - errors in recent syncoid logs on pve
- Message 370207 subject: "Sanoid/Syncoid Monitoring: Warnings" - destinations root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources not accessible
- No snapshots found on destination tank/alpha/media, tank/alpha/sites, tank/dpool
- Emails dated Fri, 25 Dec 2026 00:00:41 -0600, from root@localhost to root@localhost

## Concepts
- Sanoid/Syncoid ZFS replication monitoring
- email alerting via himalaya CLI
- storage infrastructure health
- ZFS snapshots

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
