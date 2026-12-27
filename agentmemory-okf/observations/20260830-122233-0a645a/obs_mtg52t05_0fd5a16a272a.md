---
type: CommandRun
title: llama.cpp master.tar.gz download transferred zero bytes
description: Terminal curl command from /tmp targeting GitHub archive
resource: agentmemory://observation/obs_mtg52t05_0fd5a16a272a
tags: ["curl", "file download", "resume transfer", "llama.cpp", "GitHub archive", "commandrun"]
timestamp: 2026-08-30T18:24:45.648291+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to download or resume llama.cpp master.tar.gz from GitHub using curl with the -C - resume flag. The transfer reported zero bytes downloaded, and the local file size remained unchanged at 26,016,981 bytes, indicating no data was transferred despite a successful exit code.

## Facts
- Command: cd /tmp && BEFORE=$(stat -f '%z' /tmp/llamacpp.tar.gz); timeout 90 curl -sL -C - -o /tmp/llamacpp.tar.gz "https://github.com/ggml-org/llama.cpp/archive/refs/heads/master.tar.gz" -w "got=%{size_download}\n"; AFTER=$(stat -f '%z' /tmp/llamacpp.tar.gz); echo "before=$BEFORE after=$AFTER delta=$((AFTER-BEFORE))"
- curl reported got=0 bytes downloaded
- File size before: 26016981 bytes
- File size after: 26016981 bytes
- Delta: 0 bytes
- Exit code: 0
- curl timeout: 90 seconds; command timeout: 100 seconds

## Concepts
- curl
- file download
- resume transfer
- llama.cpp
- GitHub archive

## Files
- `/tmp/llamacpp.tar.gz`

_Importance: 3 · Confidence: 1_
