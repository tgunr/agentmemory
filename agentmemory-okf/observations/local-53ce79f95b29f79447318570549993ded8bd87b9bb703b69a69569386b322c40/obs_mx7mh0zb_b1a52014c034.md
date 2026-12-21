---
type: Observation
title: Fetched reminders for Ranch and CTC Business decks
description: Cron task a9b330e497a5 called mcp__iMCP__reminders_fetch and received 8+ PlanAction items
resource: agentmemory://observation/obs_mx7mh0zb_b1a52014c034
tags: ["reminders fetch", "PlanAction", "Google Workspace DKIM DNS TXT record", "Cloudflare DNS record patch", "cron scheduled task", "observation"]
timestamp: 2026-12-03T14:00:36.407157+00:00
source: agentmemory
session_id: local-53ce79f95b29f79447318570549993ded8bd87b9bb703b69a69569386b322c40
importance: 3
confidence: 1
---
# Summary

A cron job fetched the user's reminder/PlanAction list from the iMCP reminders service. The entries span two project decks (Ranch and CTC Business) with household chores, admin tasks, and a DNS/TTL task for carltontc.com. The truncated Cloudflare note flags an open follow-up to raise a DKIM TXT record TTL once Google Workspace DKIM signing is confirmed.

## Facts
- Tool: mcp__iMCP__reminders_fetch, status ok, no error, 80ms; task_id cron:a9b330e497a5:5c158f71fbaf4ce6a73f344b45c02319
- "Replace HVAC filter" — Deck: Ranch (card 16), scheduled 2026-11-01T18:00:00-06:00
- "Legalzoom" (LegalZoom login) — Deck: CTC Business (card 6), scheduled 2026-11-02T08:00:00-06:00
- "Back Account" (deposit and purchase items for business) — Deck: CTC Business (card 7), scheduled 2026-11-02T08:00:00-06:00
- "Phone" (need business phone number) — Deck: CTC Business (card 8), scheduled 2026-11-02T08:00:00-06:00
- Ranch chores: "Check septic system salt" and "Check water softener salt" (priority 5) scheduled 2026-08-21T00:00:00-05:00; "Check pump house water filter" priority 5 on 2026-05-01T00:00:00-05:00; "Dog Ivermectin" priority 5 on 2026-11-27T00:00:00-06:00
- Truncated item: Cloudflare zone carltontc.com, TXT record google._domainkey.carltontc.com (record id 824f2a7a37d177d4f93f4ce2258b7928) is at TTL 60 for testing; raise to 3600 once Google DKIM signing is enabled and confirmed; patch via mcp__cloudflare__patch_zones_dns_records_by_dns_record_id, verify with cloudflare-dns skill scripts/verify_dns.py

## Concepts
- reminders fetch
- PlanAction
- Google Workspace DKIM DNS TXT record
- Cloudflare DNS record patch
- cron scheduled task

## Files
- `scripts/verify_dns.py`

_Importance: 3 · Confidence: 1_
