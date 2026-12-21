---
type: Error
title: Skill media-tools patch blocked: not curator-managed
description: Attempted autonomous skill update and reference file write for media-tools
resource: agentmemory://observation/obs_mu1b33d1_7ed32d5fe2b4
tags: ["skill curation", "SKILL.md", "media-tools", "hermes curator adopt", "ffmpeg concat demuxer", "video stitching", "ffprobe verification", "error"]
timestamp: 2026-09-14T13:56:06.466410+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

An agent tried to update the media-tools skill with local video stitching guidance and a new reference file. The update was blocked by skill curation policy because media-tools is user-owned and not curator-managed. The requested skill changes were not applied.

## Facts
- skill_manage attempted to patch SKILL.md for skill media-tools by adding a Local Video Stitching section after the existing ASCII Art and Video content.
- It also attempted to write references/video-stitching.md with an ffmpeg concat demuxer procedure for same-codec video stitching without re-encoding.
- The operation returned success false because the background curator patch for skill media-tools was refused: the skill is not curator-managed and created_by is None.
- The error states user-owned skills are off-limits to autonomous curation and suggests running hermes curator adopt media-tools to opt in.
- Intended stitching guidance: use filename-derived chronological order, do not trust on-video date stamps unless OCR is verified, and treat OCR as optional because Tesseract/Leptonica can fail to read valid /tmp PNG crops.
- Intended workflow: sort clips, build a concat list with absolute file paths, run a 5-clip test stitch, run ffmpeg -f concat -safe 0 -c copy for the full stitch, then verify duration and streams with ffprobe.
- Pitfalls noted: -c copy is fast and lossless but requires matching codec, format, and timebase; repeated bitstream filter insertions are normal for H.264 MP4 concatenation and not an error.

## Concepts
- skill curation
- SKILL.md
- media-tools
- hermes curator adopt
- ffmpeg concat demuxer
- video stitching
- ffprobe verification

## Files
- `SKILL.md`
- `references/video-stitching.md`

_Importance: 5 · Confidence: 1_
