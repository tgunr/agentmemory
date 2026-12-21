---
type: CommandRun
title: Asterisk dialplan inspection for DID 7269991835 and callrecording context
description: SSH grep/sed on /etc/asterisk/extensions_additional.conf plus dialplan show
resource: agentmemory://observation/obs_mw0qc6hv_d2f26f27a0d2
tags: ["Asterisk dialplan", "FreePBX extensions_additional.conf", "inbound route (DID)", "callrecording context", "Asterisk CLI dialplan show", "commandrun"]
timestamp: 2026-11-03T13:34:43.165866+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 5
confidence: 1
---
# Summary

An SSH investigation on the FreePBX/Asterisk host confirmed that DID 7269991835 exists as an inbound route with OUTCID_1 and a standard inbound handler sequence (blacklist check, DID CDR, BLDCEST goto). No [from-trunk] block was found in extensions_additional.conf, and no callrecording dialplan context exists in Asterisk at all.

## Facts
- Connected via SSH as root@192.168.88.230; ED25519 host key auto-added to known_hosts.
- grep for "incoming|7269991835" returned line 66: OUTCID_1 = 7269991835.
- Lines 1212-1218 define a DID route: exten => 7269991835,1,Set(__DIRECTION=INBOUND).
- Subsequent route steps: Set(CHANNEL(tonezone)=us), Set(__FROM_DID=${EXTEN}), Set(returnhere=1), Gosub(app-blacklist-check,s,1()), Set(CDR(did)=${FROM_DID}), GotoIf(${LEN(${BLDEST})}?${BLDEST}).
- sed extraction of the [from-trunk] context produced no output (context not present in extensions_additional.conf or empty pattern match).
- asterisk -rx "dialplan show callrecording" failed: "There is no existence of 'callrecording' context".
- Command overall exit_code 0 despite the Asterisk CLI failure.

## Concepts
- Asterisk dialplan
- FreePBX extensions_additional.conf
- inbound route (DID)
- callrecording context
- Asterisk CLI dialplan show

## Files
- `/etc/asterisk/extensions_additional.conf`

_Importance: 5 · Confidence: 1_
