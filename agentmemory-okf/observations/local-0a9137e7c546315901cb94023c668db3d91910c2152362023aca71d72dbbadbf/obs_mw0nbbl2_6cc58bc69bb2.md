---
type: CommandRun
title: Configure outbound routes via SSH/MySQL
description: Injecting SQL routing rules into remote Asterisk instance
resource: agentmemory://observation/obs_mw0nbbl2_6cc58bc69bb2
tags: ["Asterisk dialplan", "VoIP routing", "MySQL injection", "FreePBX fwconsole", "commandrun"]
timestamp: 2026-11-03T12:10:04.242001+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 7
confidence: 1
---
# Summary

The agent remotely injected outbound route configuration into the MySQL database of an Asterisk server and reloaded the configuration. The command verified the creation of the 'outbound-allroutes' context and its inclusion of the new route 'outrt-1'.

## Facts
- Target host: 192.168.88.230
- New route_id 1 created: name='voipms-out', outcid='7269991835'
- Patterns include: NXXNXXXXXX, 1NXXNXXXXXX, NXXXXXX, 911, 1XXXXXXXXXX, and [2-9]XX[2-9]XXXXXX
- Successfully executed fwconsole reload
- Context 'outbound-allroutes' verified via dialplan show

## Concepts
- Asterisk dialplan
- VoIP routing
- MySQL injection
- FreePBX fwconsole

## Files
- `/tmp/ob.sql`

_Importance: 7 · Confidence: 1_
