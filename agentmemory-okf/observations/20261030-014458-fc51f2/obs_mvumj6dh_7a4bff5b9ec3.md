---
type: FileRead
title: Loaded bluebubbles-gateway skill for iMessage bridge troubleshooting
description: Skill doc covering BlueBubbles ↔ Hermes gateway wiring, Tahoe limitations, and self-loop echo bug
resource: agentmemory://observation/obs_mvumj6dh_7a4bff5b9ec3
tags: ["BlueBubbles iMessage bridge", "Hermes gateway webhook", "self-loop echo bug", "isFromMe flag", "helper_connected false", "Tahoe macOS 26 dylib crash", "AppleScript fallback", "webhook host IPv4 vs IPv6 ::1", "fileread"]
timestamp: 2026-10-30T07:01:34.075776+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 6
confidence: 1
---
# Summary

The agent read the bluebubbles-gateway skill to diagnose or set up the BlueBubbles iMessage bridge for the Hermes gateway. The skill documents durable environment facts (trailing "!" password requiring %21 encoding, helper_connected=false on Tahoe disabling isFromMe flagging) and prescribes LAN IPv4 for the webhook host to avoid IPv6 dispatch failures. Its central failure mode is the self-loop echo bug caused by missing isFromMe on outbound messages, plus the "can't restart gateway from in-chat" trap.

## Facts
- BlueBubbles is a macOS iMessage bridge; Hermes gateway uses its local HTTP API at http://localhost:1234 and receives inbound iMessages via a webhook posted by BlueBubbles
- Password has a trailing "!" that must be URL-encoded as %21 in query strings; a missing "!" yields a 401 that looks like a wrong endpoint
- helper_connected is false on Tahoe (macOS 26) even with SIP off because the community dylib crashes (BB#776); basic send/receive still works via AppleScript fallback with no SIP needed
- Outbound messages are NOT marked isFromMe on Tahoe, which is the root cause of the self-loop echo bug
- Webhook listener host must be the Mac's LAN IPv4 (e.g. 192.168.88.7), not localhost or 0.0.0.0
- localhost resolves to ::1 (IPv6) while gateway binds IPv4 only, causing "Failed to dispatch"; 0.0.0.0 gets rewritten to localhost by Hermes causing the same ::1 failure
- Set webhook host via BLUEBUBBLES_WEBHOOK_HOST in ~/.hermes/.env and restart gateway to apply
- BLUEBUBBLES_SERVER_URL stays http://localhost:1234 for speed/locality; only point at a tunnel (e.g. Cloudflare) for off-network access
- Other .env vars: BLUEBUBBLES_PASSWORD, BLUEBUBBLES_ALLOW_ALL_USERS=true (testing only) to be replaced with false + ALLOWED_USERS
- Setup checklist: configure .env, launch BlueBubbles server (launchctl start application.com.BlueBubbles.BlueBubbles-Server.*), verify GET /api/v1/ping?password=... returns 200, restart gateway, verify inbound via gateway.log line "inbound message: platform=bluebubbles"
- Self-loop echo symptom: Hermes replies, receives its own reply as new input and answers forever; in Messages each gray Hermes bubble is mirrored by a blue "you" bubble of identical text
- hermes gateway restart MUST be run in Terminal.app, not in-chat (operational trap)

## Concepts
- BlueBubbles iMessage bridge
- Hermes gateway webhook
- self-loop echo bug
- isFromMe flag
- helper_connected false
- Tahoe macOS 26 dylib crash
- AppleScript fallback
- webhook host IPv4 vs IPv6 ::1
- BLUEBUBBLES_WEBHOOK_HOST
- URL-encoding password %21
- /api/v1/message/text
- gateway restart trap

## Files
- `~/.hermes/.env`
- `gateway.log`

_Importance: 6 · Confidence: 1_
