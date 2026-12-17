---
type: task
title: Provisioning Carlton Crafted phone line
description: Configured new DID and FreePBX routing
resource: agentmemory://observation/obs_mxqotqq5_464c08c9deac
tags: ["VoIP provisioning", "FreePBX configuration", "DID routing", "Asterisk dialplan", "IVR (Interactive Voice Response)", "Time Conditions", "task"]
timestamp: 2026-12-16T22:14:06.221910+00:00
source: agentmemory
session_id: local-eddcbedd2cb6b56a183c57d9bed6cbd1279a6bb9d8e233ef25ced3386f18365e
importance: 6
confidence: 1
---
# Summary

Successfully provisioned a new phone line for Carlton Crafted. This involved updating Voip.ms routing to a FreePBX trunk and configuring a complete telephony stack (Time Conditions, IVR, and Announcements) on the PBX. Verified functionality via live inbound calls during both business and after-hours scenarios.

## Facts
- New DID: 936-504-3330 (Dayton, TX)
- Voip.ms routing updated from cell 936-442-0811 to FreePBX trunk account:581289_fpbx
- FreePBX 17.0.35 (192.168.88.230) configured with new Inbound Route, Time Condition (TC 2), and IVR (ivr-2)
- IVR menu: 1 (Dave), 2 (Alan), 3 (Info), 0 (Operator/Stay on line), i/t (Voicemail 100)
- Fixed a dialplan defect: used correct FreePBX IVR context format `ivr-2,s,1` instead of `ivr,2,1`
- Installed TTS placeholder recordings in /var/lib/asterisk/sounds/en/custom/

## Concepts
- VoIP provisioning
- FreePBX configuration
- DID routing
- Asterisk dialplan
- IVR (Interactive Voice Response)
- Time Conditions

## Files
- `/var/lib/asterisk/sounds/en/custom/cc-main`
- `/var/lib/asterisk/sounds/en/custom/cc-info`
- `/var/lib/asterisk/sounds/en/custom/cc-closed`

_Importance: 6 · Confidence: 1_
