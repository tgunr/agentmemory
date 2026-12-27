---
type: CommandRun
title: RDAP lookup for carltons.website via terminal
description: Queried rdap.org and parsed JSON response for domain status and events
resource: agentmemory://observation/obs_my3f28zw_5fbbc4f1a282
tags: ["RDAP", "WHOIS", "domain registration", "domain status codes", "commandrun"]
timestamp: 2026-12-25T20:01:47.276704+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

A terminal command queried rdap.org for domain carltons.website and received HTTP 200 on the first try. The JSON response revealed the domain is locked under multiple client prohibition statuses with auto-renew enabled, registered in December 2022 and expiring in December 2027. The RDAP database was updated seconds before the query, and results were stored in /tmp/w6.json.

## Facts
- HTTP status 200 received on first attempt
- Domain statuses: client update prohibited, client transfer prohibited, client renew prohibited, client delete prohibited, auto renew period
- Registration date: 2022-12-14T14:09:34.000Z
- Expiration date: 2027-12-14T23:59:59.000Z
- Last changed: 2026-12-25T12:45:58.665Z
- Last RDAP database update: 2026-12-25T20:01:43.924Z
- Response saved to /tmp/w6.json
- Command was auto-approved via saved 'always' approval after script execution flag

## Concepts
- RDAP
- WHOIS
- domain registration
- domain status codes

## Files
- `/tmp/w6.json`

_Importance: 3 · Confidence: 1_
