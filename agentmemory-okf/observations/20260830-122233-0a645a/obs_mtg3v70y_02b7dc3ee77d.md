---
type: CommandRun
title: llama.cpp tarball re-download timed out after 240s
description: Terminal command via SSH to pve.local detected a truncated llama.cpp archive.
resource: agentmemory://observation/obs_mtg3v70y_02b7dc3ee77d
tags: ["SSH", "curl retry download", "tarball integrity check", "llama.cpp", "GitHub archive", "shell timeout", "commandrun"]
timestamp: 2026-08-30T17:50:50.959272+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A terminal command over SSH to pve.local tried to repair a truncated llama.cpp source archive by removing a 7.1MB file and downloading the GitHub master tarball with retries. It required a size above 50MB but did not finish because the command hit the 240s timeout. This leaves the tarball download unverified and potentially unusable.

## Facts
- The SSH command to pve.local inspected /tmp/llamacpp.tar.gz and found it was 7.1MB, while the real llama.cpp source is expected to be about 90MB, indicating a truncated or partial download.
- The command removed /tmp/llamacpp.tar.gz and ran up to three curl attempts with retries 3, max-time 240, and a size threshold of 50MB.
- The overall command timed out after 240 seconds and exited with code 124, so the re-download and verification did not complete.
- Terminal output began with binary header garbage from inspecting the tarball, which is expected for compressed data.
- The command was flagged for delete in root path and auto-approved by smart approval.

## Concepts
- SSH
- curl retry download
- tarball integrity check
- llama.cpp
- GitHub archive
- shell timeout

## Files
- `/tmp/llamacpp.tar.gz`

_Importance: 5 · Confidence: 1_
