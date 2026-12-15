---
type: discovery
title: List browser vault credentials
description: Enumerating stored login credentials in the browser vault
resource: agentmemory://observation/obs_mxemntei_fd5d12cda5d1
tags: ["credential management", "browser vault", "authentication", "discovery"]
timestamp: 2026-12-08T11:40:16.410909+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 3
confidence: 1
---
# Summary

The browser_vault tool was used to list available credentials. It identified two available local logins and noted that the Bitwarden vault is locked.

## Facts
- Found login for auth.araglegal.com (identifier: davec@mac.com)
- Found login for rsync.net (identifier: fm1865b)
- Bitwarden backend is currently locked and requires an unlock action

## Concepts
- credential management
- browser vault
- authentication

_Importance: 3 · Confidence: 1_
