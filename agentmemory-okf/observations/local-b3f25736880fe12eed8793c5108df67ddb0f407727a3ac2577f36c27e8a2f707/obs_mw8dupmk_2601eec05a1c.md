---
type: CommandRun
title: Verified Python mac_turkish codec availability
description: python3 codecs.lookup check
resource: agentmemory://observation/obs_mw8dupmk_2601eec05a1c
tags: ["Python codecs", "character encoding", "mac_turkish codec", "commandrun"]
timestamp: 2026-11-08T22:07:22.168769+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 2
confidence: 1
---
# Summary

Ran a Python one-liner to confirm whether the mac_turkish codec is available. The lookup succeeded and returned codec info, indicating the codec is registered in the Python runtime.

## Facts
- python3 exited with code 0
- codecs.lookup('mac_turkish') returned a codecs.CodecInfo object
- resolved codec name printed as mac-turkish

## Concepts
- Python codecs
- character encoding
- mac_turkish codec

_Importance: 2 · Confidence: 1_
