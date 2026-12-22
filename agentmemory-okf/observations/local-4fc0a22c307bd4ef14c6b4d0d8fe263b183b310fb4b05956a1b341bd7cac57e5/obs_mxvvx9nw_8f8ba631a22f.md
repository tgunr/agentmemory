---
type: CommandRun
title: Email classification via fm_router for 7 prompts
description: Routed SubQ, Sanoid, GoDaddy, VoIP.ms, Apple, Hermes, Kickstarter emails through ~/.kilo/bin/fm_router
resource: agentmemory://observation/obs_mxvvx9nw_8f8ba631a22f
tags: ["email classification / message routing", "fm_router", "confidence scoring", "commandrun"]
timestamp: 2026-12-20T13:31:38.920237+00:00
source: agentmemory
session_id: local-4fc0a22c307bd4ef14c6b4d0d8fe263b183b310fb4b05956a1b341bd7cac57e5
importance: 5
confidence: 1
---
# Summary

Ran a batch of 7 email prompts through the fm_router binary to classify them into urgency/routing categories. Most emails were routed as urgent (Sanoid critical issue, VoIP low balance, Apple subscription, Kickstarter marketing), one as deadline (SubQ trial ending), one as routine (GoDaddy expired domains), and one as reply (Hermes self-notification). All classifications succeeded with high confidence.

## Facts
- Command looped through 7 JSON payloads, each containing id, prompt, and labels [urgent, deadline, reply, routine, noise]
- SubQ free trial ends Sunday → server: deadline, confidence: 0.9
- Sanoid/Syncoid Critical Issues → server: urgent, confidence: 1
- GoDaddy Renewals expired domains → server: routine, confidence: 0.8
- VoIP.ms Low Balance → server: urgent, confidence: 0.9
- Apple Subscription Renewing → server: urgent, confidence: 0.9
- Hermes Agent automated hourly cron → server: reply, confidence: 0.8
- Kickstarter NYCTO M6 Dual-Lens Night Vision → server: urgent, confidence: 0.9
- All 7 classifications returned ok:true with model:system; exit_code: 0

## Concepts
- email classification / message routing
- fm_router
- confidence scoring

## Files
- `~/.kilo/bin/fm_router`

_Importance: 5 · Confidence: 1_
