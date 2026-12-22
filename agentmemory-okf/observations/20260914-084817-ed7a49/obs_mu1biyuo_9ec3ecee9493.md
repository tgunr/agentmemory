---
type: CommandRun
title: Analyzed 1956 clip for frozen frames at 1 fps
description: Terminal frame-hash check of Ring_Barn_20260912_1956.mp4
resource: agentmemory://observation/obs_mu1biyuo_9ec3ecee9493
tags: ["ffmpeg frame extraction", "MD5 frame hashing", "duplicate frame detection", "freeze frame detection", "video clip analysis", "commandrun"]
timestamp: 2026-09-14T14:08:27.111756+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A terminal script sampled the 1956 video clip at one frame per second and hashed the frames to look for frozen sections. It found 715 unique frames out of 719 and reported no 5-frame freeze run, indicating the clip appears continuously changing at that sampling resolution and frame rate.

## Facts
- Analyzed /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1956.mp4
- Extracted 719 frames using ffmpeg at 1 fps and scaled to width 160 with scale=160:-1 into temporary JPEGs under /tmp
- Computed MD5 hashes for the frames and found 715 unique frames out of 719, a 99.4% unique ratio
- No freeze segment was reported; the script did not detect any run of at least 5 consecutive identical sampled frames
- Command exited with code 0

## Concepts
- ffmpeg frame extraction
- MD5 frame hashing
- duplicate frame detection
- freeze frame detection
- video clip analysis

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1956.mp4`

_Importance: 4 · Confidence: 1_
