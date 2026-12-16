---
type: discovery
title: Skill Discovery: email-authentication
description: Retrieved specialized procedure for SPF/DKIM/DMARC rollout
resource: agentmemory://observation/obs_mw22goac_684c053cae0a
tags: ["SPF", "DKIM", "DMARC", "DNS record management", "email authentication alignment", "p=none policy", "discovery"]
timestamp: 2026-11-04T12:01:54.411362+00:00
source: agentmemory
session_id: local-1da1cb48b02fa4aab69e76c22567805e283b8bc6bf698a759d52f26f30edc976
importance: 7
confidence: 1
---
# Summary

The agent retrieved the 'email-authentication' skill which contains strict operational procedures for managing domain security records. These rules prioritize non-breaking changes (starting with p=none) and specific reporting configurations for the user's domains.

## Facts
- Protocol: SPF, DKIM, and DMARC audit and implementation.
- Mandatory starting state: Always start with `p=none` and a `rua` report destination.
- Standard reporting email: `mailto:davec@mac.com` (unless otherwise specified).
- Requirement: Do not create duplicate DMARC records; patch existing ones if they are `p=none` without `rua`.
- Record tagging: Every record must include a comment: `DMARC monitor-only (p=none), reports to davec@mac.com`.
- Technical constraint: Multi-record DMARC is invalid and treated as no DMARC.
- Verification: Must check for DKIM selectors (e.g., `google._domainkey`) to ensure alignment survival during forwarding.

## Concepts
- SPF
- DKIM
- DMARC
- DNS record management
- email authentication alignment
- p=none policy

## Files
- `email-authentication`

_Importance: 7 · Confidence: 1_
