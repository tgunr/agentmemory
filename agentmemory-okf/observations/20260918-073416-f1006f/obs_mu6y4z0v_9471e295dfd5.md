---
type: CommandRun
title: SMB per-file write benchmark shows 438 ms/file
description: Python script wrote 100 small markdown files to /Volumes/AI/agentmemory/.bench2
resource: agentmemory://observation/obs_mu6y4z0v_9471e295dfd5
tags: ["SMB", "file I/O benchmark", "network file share write latency", "SMB 文件写入延迟", "commandrun"]
timestamp: 2026-09-18T12:40:16.205095+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

A Python script benchmarked per-file write latency on an SMB network share by creating 100 small markdown files across 10 subdirectories. The result was 438 ms per file, indicating slow SMB write performance. The temporary benchmark directory was removed after the test completed.

## Facts
- Command: python3 benchmark writing 100 files (~25 bytes each) to SMB mount
- Result: 100 docs in 43.8s -> 438 ms/file
- Target path: /Volumes/AI/agentmemory/.bench2, cleaned up with rm -rf afterward
- Command was flagged (delete in root path) and auto-approved by smart approval
- Exit code: 0, no error output

## Concepts
- SMB
- file I/O benchmark
- network file share write latency
- SMB 文件写入延迟

## Files
- `/Volumes/AI/agentmemory/.bench2`

_Importance: 5 · Confidence: 1_
