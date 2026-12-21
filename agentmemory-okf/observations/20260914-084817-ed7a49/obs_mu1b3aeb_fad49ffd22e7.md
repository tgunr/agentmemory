---
type: discovery
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage create for video-stitching failed and rolled back the batch
resource: agentmemory://observation/obs_mu1b3aeb_fad49ffd22e7
tags: ["skill creation", "skill description length limit", "ffmpeg concat demuxer", "ffprobe verification", "H.264 MP4 concatenation", "discovery"]
timestamp: 2026-09-14T13:56:15.584391+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A request to create a video-stitching skill was rejected because its description was too long for the skill index. The failure rolled back the batch, so no skill was created. Future skill descriptions must be shortened to one sentence of at most 60 chars with details moved into the body.

## Facts
- skill_manage create for a media skill named video-stitching failed with success=false.
- Error states the description is 186 chars and new skills must fit a 60-char system-prompt budget as one sentence that triggers first and ends with a period.
- The skill index truncates longer descriptions to 57 chars plus '...', destroying the routing signal, so detail must move into the skill body.
- The batch was aborted and all touched skills were rolled back; failed_index was 0 and completed_before_failure was 0.
- The intended video-stitching skill documents ffmpeg concat of same-format MP4 clips chronologically, using absolute-path concat lists, a 5-clip test stitch, -c copy for the full run, and ffprobe duration/stream verification.

## Concepts
- skill creation
- skill description length limit
- ffmpeg concat demuxer
- ffprobe verification
- H.264 MP4 concatenation

_Importance: 4 · Confidence: 1_
