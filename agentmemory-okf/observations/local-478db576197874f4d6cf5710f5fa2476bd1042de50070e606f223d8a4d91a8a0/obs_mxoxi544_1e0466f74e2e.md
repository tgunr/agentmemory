---
type: CommandRun
title: Configure Postfix master.cf via postconf
description: SSH command to modify Postfix service definitions
resource: agentmemory://observation/obs_mxoxi544_1e0466f74e2e
tags: ["Postfix configuration", "postconf", "master.cf", "SMTP relay", "commandrun"]
timestamp: 2026-12-15T16:41:29.188328+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 6
confidence: 1
---
# Summary

The user executed a series of postconf commands via SSH to reconfigure Postfix master service entries. This ensures specific transport services like smtp, relay, and cleanup are correctly defined in the master configuration.

## Facts
- Modified smtp/unix to use smtp protocol
- Modified relay/unix to use smtp protocol with syslog_name=postfix/$service_name
- Modified cleanup/unix to use cleanup service with 0 timeout
- Commands executed remotely on pve.root via SSH

## Concepts
- Postfix configuration
- postconf
- master.cf
- SMTP relay

## Files
- `/etc/postfix/master.cf`

_Importance: 6 · Confidence: 1_
