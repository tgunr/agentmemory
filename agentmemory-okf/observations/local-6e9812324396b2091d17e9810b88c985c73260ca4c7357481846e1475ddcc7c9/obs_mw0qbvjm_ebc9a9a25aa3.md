---
type: CommandRun
title: Inspect Asterisk Call Recording Configuration
description: Searching extensions_additional.conf for recording logic
resource: agentmemory://observation/obs_mw0qbvjm_ebc9a9a25aa3
tags: ["Asterisk Dialplan", "Call Recording", "extensions.conf", "Asterisk variables", "commandrun"]
timestamp: 2026-11-03T13:34:28.974781+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 5
confidence: 1
---
# Summary

Executed a remote grep via SSH to examine how call recording is handled in the Asterisk configuration. This reveals the state machine for REC_STATUS and how the system decides whether to initiate a recording.

## Facts
- Found recording status variables: __REC_STATUS (INITIALIZED, RECORDING, STOPPED, NO)
- The [sub-record-check] context includes sub-record-check-custom
- Recording logic uses REC_POLICY_MODE_SAVE and REC_POLICY_MODE variables
- Variable __TIMESTR is constructed using YEAR, MONTH, DAY, and HHMMSS

## Concepts
- Asterisk Dialplan
- Call Recording
- extensions.conf
- Asterisk variables

## Files
- `/etc/asterisk/extensions_additional.conf`

_Importance: 5 · Confidence: 1_
