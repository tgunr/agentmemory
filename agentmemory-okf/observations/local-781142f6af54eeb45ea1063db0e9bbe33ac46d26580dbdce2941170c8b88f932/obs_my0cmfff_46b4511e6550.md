---
type: CommandRun
title: Gmail inbox envelope list via himalaya
description: Recent 20 emails from gmail account fetched successfully
resource: agentmemory://observation/obs_my0cmfff_46b4511e6550
tags: ["himalaya CLI", "email triage", "Gmail inbox", "commandrun"]
timestamp: 2026-12-23T16:30:11.355116+00:00
source: agentmemory
session_id: local-781142f6af54eeb45ea1063db0e9bbe33ac46d26580dbdce2941170c8b88f932
importance: 2
confidence: 1
---
# Summary

Routine gmail inbox check via himalaya returned the most recent 20 envelopes. The inbox is dominated by newsletters/marketing and an active "Re: Hermes Agent" thread with davec@mac.com; one low-balance alert from VoIP.ms warrants attention.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20
- Status: ok, no errors, 780ms duration
- Latest emails include duplicate Atomm newsletter (IDs 114961, 114960) "4 standout 2027 builds + a new pet tool"
- Multiple "Re: Hermes Agent" replies from davec@mac.com spanning 2026-12-22 to 2026-12-23
- VoIP.ms low-balance alert (ID 114954)
- Makera marketing "Real Metal Cuts Start With Better Setup" (ID 114952)
- Quora Digest items: Jessica Alba/Sin City (ID 114949), Sydney Sweeney (ID 114941)
- Internxt album promo (ID 114946), Harvey Tools holiday thank-you (ID 114942)

## Concepts
- himalaya CLI
- email triage
- Gmail inbox

_Importance: 2 · Confidence: 1_
