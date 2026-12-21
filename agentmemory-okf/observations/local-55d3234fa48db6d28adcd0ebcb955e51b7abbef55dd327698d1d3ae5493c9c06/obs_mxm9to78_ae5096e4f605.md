---
type: Observation
title: email-dns-auth skill viewed via skill_view
description: Tool call call_01a271006ff67610988a2901 returned SPF/DKIM/DMARC documentation
resource: agentmemory://observation/obs_mxm9to78_ae5096e4f605
tags: ["SPF DKIM DMARC email DNS authentication", "email deliverability", "DNS TXT records", "observation"]
timestamp: 2026-12-13T20:03:04.004013+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 4
confidence: 1
---
# Summary

The email-dns-auth skill was viewed through the skill_view tool, returning comprehensive documentation on DNS email authentication. The skill covers the order of operations for SPF, DKIM, and DMARC records, verification procedures using dig and provider APIs, common pitfalls (including DMARC rua verification requirements), and guidance for auditing existing domains. This matters because it establishes the reference procedure for configuring email authentication DNS records.

## Facts
- Skill name: email-dns-auth
- Description: Use when publishing or verifying SPF, DKIM, DMARC records
- Skill path: devops/email-dns-auth/SKILL.md
- Skill directory: /Users/davec/.hermes/skills/devops/email-dns-auth
- Task ID: 070ce59b-03d7-446a-a8ef-6deab5a60122
- Tool call ID: call_01a271006ff67610988a2901
- Duration: 60ms, status: ok, no error

## Concepts
- SPF DKIM DMARC email DNS authentication
- email deliverability
- DNS TXT records

## Files
- `devops/email-dns-auth/SKILL.md`

_Importance: 4 · Confidence: 1_
