---
type: CommandRun
title: Read Sanoid/Syncoid warning email via Himalaya
description: Himalaya message read for default account message 370019
resource: agentmemory://observation/obs_my09ft8s_d2e9644d04f7
tags: ["Himalaya CLI", "Sanoid/Syncoid monitoring", "snapshot sync warnings", "commandrun"]
timestamp: 2026-12-23T15:01:03.820734+00:00
source: agentmemory
session_id: local-a8f89beb762fc93265eed5359e49c8836c77f8f0f7cf23ef61b26a28a212f077
importance: 2
confidence: 1
---
# Summary

A terminal command read Himalaya message 370019 from the default account and returned a Sanoid/Syncoid monitoring warning email. The email reports inaccessible destinations and missing snapshots for several storage paths on pve, indicating backup or snapshot sync problems.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370019 2>&1 | head -30
- Email date: Wed, 23 Dec 2026 00:00:35 -0600; From: root davec@carltontc.com; To: root@localhost; Subject: Sanoid/Syncoid Monitoring: Warnings
- Warnings found on pve: destination root@syncoid.polymicro.net:data1/data not accessible; no snapshots found on destination tank/alpha/media; destination root@syncoid.polymicro.net:data1/repository not accessible; no snapshots found on destination tank/alpha/sites; destination root@syncoid.polymicro.net:data1/sources not accessible; no snapshots found on destination tank/dpool
- Command exited with code 0 and no error; tool status was ok

## Concepts
- Himalaya CLI
- Sanoid/Syncoid monitoring
- snapshot sync warnings

_Importance: 2 · Confidence: 1_
