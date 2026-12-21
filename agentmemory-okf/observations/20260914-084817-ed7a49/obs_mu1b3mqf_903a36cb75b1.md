---
type: Observation
title: Created video-stitching skill for ffmpeg MP4 concatenation
description: Media-category skill created successfully via skill_manage
resource: agentmemory://observation/obs_mu1b3mqf_903a36cb75b1
tags: ["ffmpeg concat demuxer", "MP4 video stitching", "lossless -c copy", "ffprobe stream verification", "filename timestamp ordering", "tesseract Leptonica OCR pitfall", "observation"]
timestamp: 2026-09-14T13:56:31.569544+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A skill_manage operation created the media skill video-stitching v1.0.0. It documents lossless ffmpeg concat-based stitching of same-codec MP4 clips with chronological sorting and ffprobe verification. The notes flag filename timestamps as reliable ordering and warn about tesseract/Leptonica failures on /tmp PNG crops.

## Facts
- skill_manage create succeeded with operations_applied 1; skill name video-stitching, category media, version 1.0.0, author Hermes Agent, license MIT.
- Skill documents stitching same-camera, same-codec/params MP4 clips into one chronological MP4 without re-encoding using the ffmpeg concat demuxer and -c copy.
- Workflow: list and sort clips chronologically, build an ffmpeg concat list with absolute paths and file '...' lines, run a 5-clip test stitch, run the full stitch, then verify duration and stream format with ffprobe.
- Key commands include ffmpeg -y -f concat -safe 0 -i /tmp/concat_list.txt -c copy out.mp4 and ffprobe checks for format duration/bit_rate plus video codec/width/height/frame rate and audio codec/sample_rate/channels.
- Pitfalls: filename timestamps are the reliable primary order source for sequential ring-door clips; -c copy is fast and lossless but requires shared codec/format/timebase, and repeated bitstream filter insertion in H.264 MP4 concatenation is normal, not an error.
- tesseract may fail to open valid /tmp PNG crops from this session with Leptonica path errors; do not write ad hoc OCR fallback paths when filename timestamps already provide reliable order, and OCR is optional verification only.

## Concepts
- ffmpeg concat demuxer
- MP4 video stitching
- lossless -c copy
- ffprobe stream verification
- filename timestamp ordering
- tesseract Leptonica OCR pitfall

_Importance: 4 · Confidence: 1_
