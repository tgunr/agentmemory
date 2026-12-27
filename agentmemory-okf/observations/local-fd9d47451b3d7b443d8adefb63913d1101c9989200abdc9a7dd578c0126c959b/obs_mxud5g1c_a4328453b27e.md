---
type: FileRead
title: Viewed image compression logic in compress.ts lines 120-180
description: Terminal read of /opt/mcp/agentmemory/src/functions/compress.ts
resource: agentmemory://observation/obs_mxud5g1c_a4328453b27e
tags: ["image compression pipeline", "vision model integration", "base64 image handling", "MIME type detection", "compressWithRetry", "XML validation", "fileread"]
timestamp: 2026-12-19T11:58:21.552404+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

Read lines 120-180 of compress.ts which contains the image handling and compression pipeline logic. The code processes image observations by validating paths, converting to base64, generating vision descriptions via a vision model, then compressing the result with retry logic and XML validation. Falls back gracefully to text-only compression if vision fails.

## Facts
- File path: /opt/mcp/agentmemory/src/functions/compress.ts, lines 120-180
- Code handles image modality (image/mixed) with base64 image data and vision model descriptions
- MIME types detected: image/png (default), image/jpeg (.jpg/.jpeg), image/webp (.webp), image/gif (.gif)
- Security check: isManagedImagePath() validates image paths before reading files outside managed store
- Vision model call uses provider.describeImage() with VISION_DESCRIPTION_PROMPT, falls back to text-only on failure
- Compression uses compressWithRetry() with XML parsing validator and scoreCompression() for confidence scoring
- Output produces CompressedObservation with confidence = qualityScore / 100 and compression status "complete"

## Concepts
- image compression pipeline
- vision model integration
- base64 image handling
- MIME type detection
- compressWithRetry
- XML validation

## Files
- `/opt/mcp/agentmemory/src/functions/compress.ts`

_Importance: 5 · Confidence: 1_
