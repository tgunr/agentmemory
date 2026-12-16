---
type: CommandRun
title: Configure Postfix relay host via SSH
description: Remote configuration of mail relay settings on pve.root
resource: agentmemory://observation/obs_mxoxfe00_64249d4caa13
tags: ["Postfix configuration", "SMTP relay", "SSH remote command execution", "postconf", "commandrun"]
timestamp: 2026-12-15T16:39:20.736831+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 5
confidence: 1
---
# Summary

The user remotely configured the Postfix mail server on the 'pve.root' host to use Gmail's SMTP relay. The change was verified immediately after execution by inspecting the Postfix configuration.

## Facts
- Executed command: ssh -o ConnectTimeout=10 pve.root 'postconf -e "relayhost=[smtp.gmail.com]:587" && postconf -n | grep relayhost'
- Successfully updated relayhost to [smtp.gmail.com]:587
- Exit code: 0

## Concepts
- Postfix configuration
- SMTP relay
- SSH remote command execution
- postconf

## Files
- `pve.root`

_Importance: 5 · Confidence: 1_
