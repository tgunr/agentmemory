---
type: CommandRun
title: MySQL kvstore query failed on Asterisk server
description: Remote SSH query to the Asterisk database on 192.168.88.230
resource: agentmemory://observation/obs_mvztq24a_e22d455a3570
tags: ["Asterisk", "MySQL", "kvstore", "SSH", "database schema inspection", "commandrun"]
timestamp: 2026-11-02T22:21:43.349129+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 2
confidence: 1
---
# Summary

An SSH-based MySQL query attempted to inspect kvstore entries related to updates, periods, or intervals on the Asterisk server. The connection and host authentication succeeded, but the assumed table does not exist in the asterisk schema, so no configuration data was retrieved. This indicates the table name or schema assumption is incorrect.

## Facts
- SSH to root@192.168.88.230 succeeded and added the host's ED25519 key to known_hosts.
- The MySQL command targeted the asterisk database and selected module, id, key, and value from kvstore.
- The query filtered keys containing update, period, or every.
- MySQL returned ERROR 1146 (42S02): Table 'asterisk.kvstore' doesn't exist.
- No configuration rows were returned.

## Concepts
- Asterisk
- MySQL
- kvstore
- SSH
- database schema inspection

_Importance: 2 · Confidence: 1_
