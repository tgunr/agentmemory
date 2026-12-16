---
type: CommandRun
title: Analyze AAX file metadata and test conversion
description: ffprobe and ffmpeg diagnostic on RedRabbit_ep6.aax
resource: agentmemory://observation/obs_mwgf9rc5_81894a3fb7e8
tags: ["AAX format", "ffmpeg error handling", "AAC bitstream errors", "codec_name", "commandrun"]
timestamp: 2026-11-14T13:09:13.168215+00:00
source: agentmemory
session_id: local-3c5638a551616541af36776d3aeea5523a156e6598162a09661369ba607ddaf9
importance: 5
confidence: 1
---
# Summary

The user attempted to probe an AAX file and perform a 10-second test conversion to MP3. While the metadata was successfully extracted, the conversion failed because the output directory /tmp/hermes-vault/ does not exist, and the AAC stream shows potential bitstream irregularities.

## Facts
- File contains AAC audio, bin_data, and MJPEG video streams.
- Duration is approximately 20550 seconds (5.7 hours).
- ffmpeg conversion failed with "No such file or directory" for /tmp/hermes-vault/aax-test.mp3.
- AAC decoder reported "Reserved bit set" and "Number of bands (9) exceeds limit (6)".

## Concepts
- AAX format
- ffmpeg error handling
- AAC bitstream errors
- codec_name

## Files
- `$HOME/Downloads/RedRabbit_ep6.aax`
- `/tmp/hermes-vault/aax-test.mp3`

_Importance: 5 · Confidence: 1_
