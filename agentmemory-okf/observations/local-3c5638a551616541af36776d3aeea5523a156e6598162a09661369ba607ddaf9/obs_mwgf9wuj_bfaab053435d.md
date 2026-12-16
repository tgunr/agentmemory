---
type: CommandRun
title: FFmpeg AAX verification failure
description: Attempting to transcode an .aax file to mp3
resource: agentmemory://observation/obs_mwgf9wuj_bfaab053435d
tags: ["FFmpeg decoding error", "AAC codec issues", "AAX audio format", "audio transcoding", "commandrun"]
timestamp: 2026-11-14T13:09:20.386427+00:00
source: agentmemory
session_id: local-3c5638a551616541af36776d3aeea5523a156e6598162a09661369ba607ddaf9
importance: 5
confidence: 1
---
# Summary

An attempt was made to verify the integrity of an .aax file by transcoding a 10-second segment to mp3 using ffmpeg. The decoding process failed significantly due to invalid AAC data structures, suggesting the file might be encrypted or corrupted.

## Facts
- Input file: $HOME/Downloads/RedRabbit_ep6.aax
- FFmpeg encountered multiple AAC decoder errors: "Number of bands exceeds limit", "SBR was found before the first channel element", and "channel element 2.8 is not allocated".
- Decode error rate was 0.997643, which exceeds the maximum threshold.
- The command exited with error code -1145393733.

## Concepts
- FFmpeg decoding error
- AAC codec issues
- AAX audio format
- audio transcoding

## Files
- `~/Downloads/RedRabbit_ep6.aax`

_Importance: 5 · Confidence: 1_
