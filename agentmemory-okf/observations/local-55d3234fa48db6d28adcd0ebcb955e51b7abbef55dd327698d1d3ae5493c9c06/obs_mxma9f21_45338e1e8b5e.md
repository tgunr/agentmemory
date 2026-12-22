---
type: CommandRun
title: Edit remindctl reminder for carltontc.com DKIM TTL cleanup
description: terminal: remindctl edit E1BB8528-665C-412A-BEB7-FEC63399BDE8
resource: agentmemory://observation/obs_mxma9f21_45338e1e8b5e
tags: ["Cloudflare DNS", "DKIM TTL", "SPF", "DMARC", "remindctl", "commandrun"]
timestamp: 2026-12-13T20:15:18.649632+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 5
confidence: 1
---
# Summary

A terminal command used remindctl to edit an open reminder about raising the DKIM TTL for carltontc.com from 60 seconds to 3600 seconds. The reminder documents that SPF is live, DKIM is published but still at low TTL pending Google Workspace DKIM signing confirmation, and DMARC is enforcing at p=quarantine. The edit completed successfully with exit code 0 after 562ms.

## Facts
- Reminder E1BB8528-665C-412A-BEB7-FEC63399BDE8 edited successfully via remindctl, exit_code 0, duration 562ms
- Cloudflare zone carltontc.com zone ID ad3f5e50c4294258b5bb7557c9a3a5a6
- DKIM TXT record google._domainkey.carltontc.com record id 824f2a7a37d177d4f93f4ce2258b7928 currently TTL 60, target 3600
- SPF live, DKIM published but TTL still 60 as of 2026-12-13; awaits Google Workspace DKIM signing confirmation
- DMARC record id ce14f0346e43f2e17137c6257b94157a: v=DMARC1; p=quarantine; rua=mailto:dmarc@carltontc.com, enforcing
- Separate reminder BD732DE2-D01E-45DA-A5B8-CA809322EA2E covers p=reject review on Dec 27
- Verify via dig @gerardo.ns.cloudflare.com TXT google._domainkey.carltontc.com +tcp

## Concepts
- Cloudflare DNS
- DKIM TTL
- SPF
- DMARC
- remindctl

_Importance: 5 · Confidence: 1_
