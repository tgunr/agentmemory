---
type: CommandRun
title: Created email-dns-auth skill for SPF/DKIM/DMARC guidance
description: skill_manage create action, category devops
resource: agentmemory://observation/obs_mxm9tjig_7036a51b4580
tags: ["SPF DKIM DMARC", "email DNS authentication", "skill management", "commandrun"]
timestamp: 2026-12-13T20:02:57.928704+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 5
confidence: 1
---
# Summary

The post_tool_call hook reported that skill_manage successfully created the "email-dns-auth" devops skill. The skill consolidates operational guidance for publishing and verifying SPF, DKIM, and DMARC DNS records, emphasizing authoritative NS verification and warning about dormant DMARC policies and unverified external report destinations.

## Facts
- Skill "email-dns-auth" created via skill_manage (action: create, category: devops)
- Tool call succeeded: operations_applied=1, success=true, duration 162ms
- Task ID: 070ce59b-03d7-446a-a8ef-6deab5a60122; Tool call ID: call-4cbf0a47-b336-450a-8447-f6b83d4e352b
- Lint warning: missing-metadata (severity: warning)
- Skill content covers SPF/DKIM/DMARC ordering, dig + provider API verification, and pitfalls (external rua/ruf domains, p=none without rua, DKIM TTL, alignment vs publication)

## Concepts
- SPF DKIM DMARC
- email DNS authentication
- skill management

_Importance: 5 · Confidence: 1_
