---
type: FileRead
title: Read agentmemory compression pipeline code
description: Inspecting compress.ts lines 140-180 for image handling, prompt building, validation, and confidence scoring
resource: agentmemory://observation/obs_mwus3yh0_5deb01825050
tags: ["compression pipeline", "vision model image description", "XML schema validation", "retry logic", "confidence scoring", "TypeScript", "fileread"]
timestamp: 2026-11-24T14:17:24.036814+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

Read lines 140-180 of agentmemory's compress.ts to understand how observations are compressed. The snippet shows vision-based image description, prompt construction, XML and schema validation with retry, and creation of a compressed observation with quality-derived confidence. This matters for understanding the compression and storage behavior.

## Facts
- The inspected code handles raw.imageData and sets mimeType to image/gif when the image data ends with .gif.
- Images are described by provider.describeImage using base64 data, mime type, and VISION_DESCRIPTION_PROMPT, with success logging and failure warning.
- On vision model failure it logs a warning and falls back to text-only compression.
- retainedOutput prefers raw.toolOutput and otherwise uses raw.raw when that object has keys.
- buildCompressionPrompt receives the image description prefixed with [Image Description] plus retained output when an image description exists.
- The validator parses compression XML and validates scrubRecord(parsed) against CompressOutputSchema under the mem::compress namespace.
- compressWithRetry uses COMPRESSION_SYSTEM, the prompt, the validator, and max 1 attempt; invalid results return parse_failed or validation_failed.
- The resulting CompressedObservation merges fallback and result.data, sets compressedAt to the current ISO timestamp, confidence to qualityScore/100, compression status complete, and adds imageRef when raw.imageData exists.

## Concepts
- compression pipeline
- vision model image description
- XML schema validation
- retry logic
- confidence scoring
- TypeScript

## Files
- `~/MCP_Local/agentmemory/src/functions/compress.ts`

_Importance: 3 · Confidence: 1_
