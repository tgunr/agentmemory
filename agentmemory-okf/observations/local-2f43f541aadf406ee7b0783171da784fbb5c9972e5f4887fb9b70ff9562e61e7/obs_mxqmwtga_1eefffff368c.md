---
type: FileRead
title: Read voip.ms configuration audit
description: Reviewing audit summary for account credentials and DID settings
resource: agentmemory://observation/obs_mxqmwtga_1eefffff368c
tags: ["VoIP configuration", "SIP trunking", "DID routing", "FreePBX", "voip.ms API", "fileread"]
timestamp: 2026-12-16T21:20:30.490301+00:00
source: agentmemory
session_id: local-2f43f541aadf406ee7b0783171da784fbb5c9972e5f4887fb9b70ff9562e61e7
importance: 5
confidence: 1
---
# Summary

The audit document details the voip.ms configuration, highlighting a discrepancy between the expected DID and the one reported by the API. It also clarifies that call routing logic (IVR, schedules) resides within the FreePBX system rather than the voip.ms platform itself.

## Facts
- API User: d***@carltontc.com
- Current Balance: USD 10.7325
- Active DID: 726-999-1835 (San Antonio, TX)
- Number Discrepancy: Notes say 726-999-1830, but API reports 726-999-1835
- Primary Routing: SIP sub-account 581289_fpbx (FreePBX trunk)
- Sub-accounts: 581289_fpbx (FreePBX) and 581289_iphone (iOS app)
- Logic Location: Business hours, IVR, and announcements are managed in FreePBX, not voip.ms

## Concepts
- VoIP configuration
- SIP trunking
- DID routing
- FreePBX
- voip.ms API

## Files
- `/Users/davec/.hermes/kanban/attachments/t_fc8bd9e6/SUMMARY-voipms-audit.md`

_Importance: 5 · Confidence: 1_
