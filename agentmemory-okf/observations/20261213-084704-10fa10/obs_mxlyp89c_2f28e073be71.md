---
type: CommandRun
title: Checked macOS console, user identity, and launchd domains
description: Terminal diagnostic executed as davec on macOS
resource: agentmemory://observation/obs_mxlyp89c_2f28e073be71
tags: ["macOS launchd domains", "launchctl print", "/dev/console", "who command", "user and group membership", "GUI session domain", "commandrun"]
timestamp: 2026-12-13T14:51:40.944898+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 2
confidence: 1
---
# Summary

A terminal diagnostic inspected the macOS console device, current user and sessions, and launchd domains. It found the console device and an active user domain, but no GUI domain for the current UID. This may matter for diagnosing local or remote session and service access.

## Facts
- /dev/console exists as crw--w--w-, owned by root:wheel, dated Dec 13 07:37
- Session identity is uid=501(davec), gid=20(staff); groups include staff, access_bpf, everyone, localaccounts, _appserverusr, admin, _appserveradm, access_ssh, _appstore, _lpadmin, _lpoperator, _developer, _analyticsusers, access_ftp, access_screensharing, and access_remote_ae
- who listed five davec sessions: console (Dec 9 02:33), ttys001 (Dec 9 02:34), ttys004 (Dec 9 07:12), ttys011 (Dec 10 13:18 from fe80::184a:1baf:d456:3a6a%en1), and ttys012 (Dec 12 00:11)
- launchctl print user/$(id -u) succeeded with user-domain-ok, while launchctl print gui/$(id -u) failed with gui-domain-missing; command exit_code was 0

## Concepts
- macOS launchd domains
- launchctl print
- /dev/console
- who command
- user and group membership
- GUI session domain

## Files
- `/dev/console`

_Importance: 2 · Confidence: 1_
