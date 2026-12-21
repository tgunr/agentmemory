---
type: Observation
title: Text-to-speech generated test call audio file
description: Successful Edge TTS output for a Carlton T C phone system test call
resource: agentmemory://observation/obs_mw0vm7u8_a91b47c6e30c
tags: ["text-to-speech", "Edge TTS", "VoIP outbound call test", "audio file generation", "observation"]
timestamp: 2026-11-03T16:02:29.536475+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 3
confidence: 1
---
# Summary

Text-to-speech generated a test call audio file for the Carlton T C phone system. The request succeeded with one chunk via the Edge provider, producing /tmp/voipboot/test-call.mp3. Voice compatibility was false.

## Facts
- TTS request succeeded and produced /tmp/voipboot/test-call.mp3.
- Provider was edge with voice_compatible set to false.
- chunk_count was 1 and delivery_file_count was 1.
- Delivery profile was platform local with max_file_bytes 10485760 and target_file_bytes 8912896.
- Generated media_tag was MEDIA:/tmp/voipboot/test-call.mp3.

## Concepts
- text-to-speech
- Edge TTS
- VoIP outbound call test
- audio file generation

## Files
- `/tmp/voipboot/test-call.mp3`

_Importance: 3 · Confidence: 1_
