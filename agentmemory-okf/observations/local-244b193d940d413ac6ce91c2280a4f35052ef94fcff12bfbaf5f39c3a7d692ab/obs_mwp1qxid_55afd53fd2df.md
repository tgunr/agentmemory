---
type: discovery
title: Fetch pending reminders and tasks
description: Retrieving upcoming actions from iMCP reminders tool
resource: agentmemory://observation/obs_mwp1qxid_55afd53fd2df
tags: ["DNS configuration", "DKIM TTL", "DMARC reporting", "Cloudflare DNS", "Google Workspace authentication", "discovery"]
timestamp: 2026-11-20T14:00:35.360714+00:00
source: agentmemory
session_id: local-244b193d940d413ac6ce91c2280a4f35052ef94fcff12bfbaf5f39c3a7d692ab
importance: 4
confidence: 1
---
# Summary

The user retrieved a list of upcoming reminders and technical tasks. This includes personal maintenance, business operations, and specific DNS configuration steps for carltontc.com involving Cloudflare and Google Workspace.

## Facts
- Tasks include home maintenance (HVAC, septic, water softener, pump house) and business tasks (LegalZoom, Bank Account, Phone).
- A high-priority technical task exists for carltontc.com: Raising DKIM TTL from 60s to 3600s once Google DKIM signing is confirmed.
- Current DMARC status for carltontc.com is 'v=DMARC1; p=none;' but lacks a 'rua' reporting address.
- Tasks are organized into lists: Deck: Ranch, Deck: CTC Business, and Systems.

## Concepts
- DNS configuration
- DKIM TTL
- DMARC reporting
- Cloudflare DNS
- Google Workspace authentication

## Files
- `scripts/verify_dns.py`

_Importance: 4 · Confidence: 1_
