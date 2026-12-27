---
type: Search
title: Grep for attachment/sticker/displayCommand references in gateway
description: Searched Python files in gateway/ for attachment, sticker, reply_text, and display_command patterns
resource: agentmemory://observation/obs_mufdlh3y_563fbc638600
tags: ["attachment handling", "sticker event type", "media steering", "MIME type detection", "STT pipeline", "search"]
timestamp: 2026-09-24T10:15:09.784654+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Searched the gateway directory for references to attachments, stickers, and display commands across Python files. Found attachment handling logic in Signal platform (_collect_attachments), run_busy.py steering conditions, run.py MIME/attachment stripping, and event.py's STICKER type definition. This establishes where attachment/media processing lives in the codebase.

## Facts
- Command searched gateway/ Python files for: displayCommand, sticker, attachment, reply_text, source.display_command
- gateway/platforms/event.py line 24 defines STICKER = "sticker" event type
- gateway/platforms/signal.py has _collect_attachments method that fetches and caches inbound attachments
- gateway/run.py line 2775 defines _strip_response_attachments_for_direct_send to strip explicit MEDIA: attachments
- gateway/run_busy.py lines 584-585 contain steering logic for plain text vs voice media attachments
- gateway/hosted_room_peer.py includes "attachments" as a bool field in its mapping/serialization
- Exit code was 0, command completed successfully

## Concepts
- attachment handling
- sticker event type
- media steering
- MIME type detection
- STT pipeline

## Files
- `gateway/platforms/event.py`
- `gateway/platforms/signal.py`
- `gateway/run.py`
- `gateway/run_busy.py`
- `gateway/hosted_room_peer.py`

_Importance: 5 · Confidence: 1_
