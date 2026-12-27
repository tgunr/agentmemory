---
type: CommandRun
title: SMB vs local tiny file write benchmark
description: Compared writing 200 tiny files on SMB network volume vs /tmp local disk
resource: agentmemory://observation/obs_mu6y1rie_a5bc5981fe12
tags: ["SMB network file system", "local file system benchmark", "tiny file write latency", "small file performance", "commandrun"]
timestamp: 2026-09-18T12:37:46.500071+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Ran a benchmark comparing SMB network volume write performance against local disk for 200 tiny files. SMB took ~32.5 seconds while local /tmp completed in ~0.011 seconds, showing nearly 3000x slower performance on SMB for small file creation. This highlights network latency overhead for many small file operations on SMB shares.

## Facts
- SMB write bench: 200 tiny files on /Volumes/AI/agentmemory/.bench took 32.504s real time
- Local write bench: 200 tiny files on /tmp/.bench took 0.011s real time
- Command flagged for delete in root path and auto-approved by smart approval
- Both bench directories were removed after timing with rm -rf

## Concepts
- SMB network file system
- local file system benchmark
- tiny file write latency
- small file performance

## Files
- `/Volumes/AI/agentmemory/.bench`
- `/tmp/.bench`

_Importance: 5 · Confidence: 1_
