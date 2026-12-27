---
type: Observation
title: View video-stitching skill document
description: skill_view tool retrieved the video-stitching skill (version 1.0.0)
resource: agentmemory://observation/obs_mu1cmqen_b2b3f98fb25a
tags: ["ffmpeg concat", "video stitching", "MP4 concatenation", "stream copy -c copy", "ffprobe", "tesseract OCR", "Leptonica", "video-stitching スキル", "observation"]
timestamp: 2026-09-14T14:39:22.406291+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 3
confidence: 1
---
# Summary

The agent viewed the video-stitching skill document, which documents a lossless MP4 concatenation workflow using ffmpeg's concat demuxer with stream copy and ffprobe verification. The skill emphasizes filename timestamps as the primary clip ordering source and warns against relying on tesseract OCR due to Leptonica path errors with /tmp PNG crops in this environment.

## Facts
- Skill name: video-stitching, version 1.0.0, author Hermes Agent, license MIT
- Purpose: stitch MP4 clips chronologically using ffmpeg concat demuxer with -c copy (no re-encoding)
- Document path: media/video-stitching/SKILL.md; skill directory: /Users/davec/.hermes/skills/media/video-stitching
- Readiness: available; no setup needed, no missing commands or credentials
- Verification commands use ffprobe for duration, bit_rate, codec, resolution, frame rate, and audio stream info
- Pitfall: tesseract may fail on /tmp PNG crops due to Leptonica path errors; filename timestamps are the reliable ordering source
- All inputs must share codec/format/timebase; repeated bitstream filter insertion for H.264 MP4 is normal

## Concepts
- ffmpeg concat
- video stitching
- MP4 concatenation
- stream copy -c copy
- ffprobe
- tesseract OCR
- Leptonica
- video-stitching スキル

## Files
- `media/video-stitching/SKILL.md`
- `/Users/davec/.hermes/skills/media/video-stitching/SKILL.md`

_Importance: 3 · Confidence: 1_
