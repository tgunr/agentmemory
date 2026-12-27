---
type: CommandRun
title: Search gateway.ts for secondary lifecycle and SSH spawn references
description: Command run in apps/desktop/src/store/gateway.ts
resource: agentmemory://observation/obs_mtda3zy8_02d41cef26e3
tags: ["gateway secondary lifecycle", "Electron spawn guard", "SSH connection handling", "commandrun"]
timestamp: 2026-08-28T18:22:20.860379+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

The search mapped where secondary entries are created and opened in the gateway store. It found many lifecycle and spawn-guard references, but no explicit sshCommand or tunnel matches in the displayed output.

## Facts
- Command searched for createSecondary, openSecondary, ssh, SSH, kind === 'ssh', remoteKind, spawn, sshCommand, and tunnel.
- Matches include openSecondary at line 434 and createSecondary at line 647.
- Additional references appear around lines 752, 798, 877, 893, 984, 1000, 1063, 1108, 1237, 1256, 1275, 1290, 1326, 1333, 1342, 1360, 1404, 1419, 1587, and 1676.
- The visible matches focus on secondary creation/opening and Electron spawn-guard handling, not direct sshCommand or tunnel implementation details.
- Line 1676 references SSH connections in a comment.

## Concepts
- gateway secondary lifecycle
- Electron spawn guard
- SSH connection handling

## Files
- `apps/desktop/src/store/gateway.ts`

_Importance: 3 · Confidence: 1_
