---
type: Observation
title: Retrieved Cloudflare TXT SPF record for carltontc.com
description: Cloudflare DNS lookup for TXT record 4ab1dcf1c3d30f76d31dc61be9b3ac02 in zone ad3f5e50c4294258b5bb7557c9a3a5a6
resource: agentmemory://observation/obs_mxm9ro8o_98d521e6665a
tags: ["Cloudflare DNS", "SPF record", "TXT record", "Google Workspace", "observation"]
timestamp: 2026-12-13T20:01:30.744368+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 1
confidence: 1
---
# Summary

A Cloudflare DNS records get call returned the existing TXT SPF record for carltontc.com. The record uses Google Workspace SPF inclusion and is configured with a 3600-second TTL. This confirms the current DNS authentication configuration for the domain.

## Facts
- DNS record id is 4ab1dcf1c3d30f76d31dc61be9b3ac02 and zone id is ad3f5e50c4294258b5bb7557c9a3a5a6.
- Record name is carltontc.com, type is TXT, and content is v=spf1 include:_spf.google.com ~all.
- Record is not proxied, not proxiable, TTL is 3600, and comment is SPF - Google Workspace.
- Created and modified on 2026-10-21T12:30:44.880548Z; the Cloudflare response succeeded with no errors.

## Concepts
- Cloudflare DNS
- SPF record
- TXT record
- Google Workspace

_Importance: 1 · Confidence: 1_
