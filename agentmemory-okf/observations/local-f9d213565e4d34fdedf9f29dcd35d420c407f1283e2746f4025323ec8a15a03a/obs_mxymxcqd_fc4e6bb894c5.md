---
type: FileRead
title: Read YouTube transcript fetch script
description: Post-tool call observation for read_file on fetch_transcript.py
resource: agentmemory://observation/obs_mxymxcqd_fc4e6bb894c5
tags: ["youtube-transcript-api", "YouTube transcript extraction", "video ID parsing", "fileread"]
timestamp: 2026-12-22T11:43:04.885890+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

The agent read fetch_transcript.py, a Python utility that retrieves YouTube transcripts via youtube-transcript-api v1.x and emits them as structured JSON. The script handles multiple YouTube URL formats, optional language filtering, and timestamped or plain-text output modes. It depends on an isolated helper environment prepared by the skill's PM setup, making it part of the media/youtube-content skill tooling.

## Facts
- File path: /home/davec/.hermes/hermes-agent/skills/media/youtube-content/scripts/fetch_transcript.py
- Script fetches YouTube video transcripts and outputs structured JSON with fields: video_id, language, segments, full_text, timestamped_text
- Uses youtube-transcript-api v1.x YouTubeTranscriptApi() and normalizes FetchedTranscriptSnippet objects into dicts with text, start, duration keys
- Extracts 11-character video IDs from URL formats: v=, youtu.be/, shorts/, embed/, live/, or raw ID
- CLI flags: --language/-l (comma-separated codes e.g. en,tr), --timestamps/-t, --text-only
- Requires isolated PM helper interpreter per youtube-content/SKILL.md setup recipe

## Concepts
- youtube-transcript-api
- YouTube transcript extraction
- video ID parsing

## Files
- `/home/davec/.hermes/hermes-agent/skills/media/youtube-content/scripts/fetch_transcript.py`

_Importance: 3 · Confidence: 1_
