---
type: FileRead
title: Read gateway/run.py lines 3920-3979
description: Python source containing platform event handler, adapter claims, and credential fingerprinting; unresolved merge conflict marker present
resource: agentmemory://observation/obs_mto4le4p_a0e5d45bb647
tags: ["Git merge conflict", "platform event handler", "adapter credential fingerprint", "Photon sidecar", "multiplex profiles", "fileread"]
timestamp: 2026-09-05T08:33:22.631628+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 4
confidence: 1
---
# Summary

Read a section of the gateway runner source showing platform event dispatch, adapter credential/listener claim logic for multiplex profiles, and a credential fingerprinting helper. An unresolved merge conflict marker (<<<<<< HEAD) appears at line 3927, indicating the file has pending Git reconciliation. The listener claim logic specifically guards Photon sidecar bind/port resources so multiplex startup rejects conflicting adapters before connect/disconnect can disturb an active profile.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/gateway/run.py
- Total lines: 8482; file size: 436605 bytes; read offset 3920-3979 (60 lines)
- Line 3927 contains unresolved Git merge conflict marker <<<<<< HEAD
- Method _primary_platform_event_handler returns default profile handler when multiplex_profiles is True, else _handle_gateway_platform_event
- _adapter_listener_claim applies only to photon platform and returns (\"listener\", \"photon\", bind, port) claim for sidecar bind/port
- _adapter_credential_fingerprint computes a salted hash (never the raw credential) from token attributes: token, bot_token, _token, api_token

## Concepts
- Git merge conflict
- platform event handler
- adapter credential fingerprint
- Photon sidecar
- multiplex profiles

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
