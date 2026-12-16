---
type: CommandRun
title: Inspect Postfix Gmail relay configuration
description: Remote inspection of /etc/postfix/main.cf and sender_canonical map
resource: agentmemory://observation/obs_mxoxyul1_5170b7b86d8e
tags: ["Postfix", "SMTP relay", "sender_canonical", "mail configuration", "commandrun"]
timestamp: 2026-12-15T16:54:28.693389+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 5
confidence: 1
---
# Summary

The command inspected the Postfix configuration and the sender_canonical map on a remote host via SSH. It confirmed that the relayhost is configured for Gmail and identified a specific canonical mapping for davec@pve.polymicro.net.

## Facts
- relayhost is set to [smtp.gmail.com]:587
- sender_canonical_maps uses hash:/var/lib/postfix-gmail/sender_canonical
- Mapping check: root@pve.polymicro.net -> (no match)
- Mapping check: root@localhost -> (no match)
- Mapping check: davec@pve.polymicro.net -> davec@carltontc.com

## Concepts
- Postfix
- SMTP relay
- sender_canonical
- mail configuration

## Files
- `/etc/postfix/main.cf`
- `/var/lib/postfix-gmail/sender_canonical`

_Importance: 5 · Confidence: 1_
