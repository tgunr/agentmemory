---
type: file_write
title: Create DID ordering script
description: Writing order_real.py to automate DID acquisition
resource: agentmemory://observation/obs_mxqmmzqp_06afac7abd6c
tags: ["DID ordering", "API automation", "telephony provisioning", "file_write"]
timestamp: 2026-12-16T21:12:52.081267+00:00
source: agentmemory
session_id: local-4b2587510e609263d8c0bd5cd190863e835fce8ccbbaad5cabcd0ed960788b0c
importance: 6
confidence: 1
---
# Summary

A Python script was created to automate the process of verifying and ordering a specific USA DID. The script includes error handling to abort if the number becomes unavailable before the order is placed.

## Facts
- Script targets DID 9365043330
- Uses vm.api for searchDIDsUSA, orderDID, getDIDsInfo, and getBalance
- Parameters include routing 'fwd:2647043', POP '31' (Dallas 1, TX), and billing_type '1'
- Script includes an availability re-check before executing the order

## Concepts
- DID ordering
- API automation
- telephony provisioning

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_fedb3653/order_real.py`

_Importance: 6 · Confidence: 1_
