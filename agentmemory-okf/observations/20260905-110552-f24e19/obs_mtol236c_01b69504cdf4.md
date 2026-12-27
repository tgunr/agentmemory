---
type: conversation
title: HF model storage location clarified
description: User confirmed /Volumes/AI/models exists via ls
resource: agentmemory://observation/obs_mtol236c_01b69504cdf4
tags: ["HuggingFace model cache", "volume mount", "Samba network share", "conversation"]
timestamp: 2026-09-05T16:14:15.407976+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

The user clarified a clarify-tool question about where to store 8.7 GB of HF models. The premise was that /Volumes/AI wasn't mounted and /Volumes/ai was a Samba share, but the user responded that ls /Volumes/AI/models exists, indicating /Volumes/AI is accessible and can store the models.

## Facts
- /Volumes/ai (lowercase) is a SAMBA network share, not the local AI volume
- 8.7 GB of HuggingFace models need a storage location
- User ran ls /Volumes/AI/models and confirmed it exists
- /Volumes/AI is accessible despite earlier assumption it wasn't mounted

## Concepts
- HuggingFace model cache
- volume mount
- Samba network share

## Files
- `/Volumes/AI/models`
- `/Volumes/ai`

_Importance: 4 · Confidence: 1_
