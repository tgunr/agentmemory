---
type: discovery
title: List browser vault credentials
description: Querying browser_vault for available login items
resource: agentmemory://observation/obs_mxf0m7lg_8e0a3778b6dc
tags: ["credential management", "browser vault", "authentication", "discovery"]
timestamp: 2026-12-08T18:10:56.116688+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 2
confidence: 1
---
# Summary

The browser_vault was queried to list available credentials. The tool returned two active local credentials for auth.araglegal.com and rsync.net, while noting that the Bitwarden backend requires unlocking.

## Facts
- Found login credential for auth.araglegal.com with identifier davec@mac.com
- Found login credential for rsync.net with identifier fm1865b
- Bitwarden backend is currently locked

## Concepts
- credential management
- browser vault
- authentication

_Importance: 2 · Confidence: 1_
