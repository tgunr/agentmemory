---
type: CommandRun
title: HTTP Range request test on GitHub archive times out
description: curl range test against llama.cpp master.tar.gz
resource: agentmemory://observation/obs_mtg4soms_85629c998a19
tags: ["HTTP Range requests", "curl", "GitHub archive download", "commandrun"]
timestamp: 2026-08-30T18:16:53.426590+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A diagnostic curl test was run to check HTTP Range support on GitHub's llama.cpp archive. The first range (0-9999999) succeeded and downloaded the full file size (~37MB), but the second range request on a new connection hung and timed out after 180 seconds, suggesting GitHub does not reliably support byte-range requests for this tarball.

## Facts
- First range request (bytes 0-9999999) returned HTTP 200, downloaded 37089574 bytes to /tmp/r1
- Second range request (bytes 10000000-19999999) on a fresh connection timed out after 180 seconds (exit code 124)
- GitHub appears to ignore or hang on Range requests for this archive resource
- Command ran in /tmp with curl -sL -r flags targeting https://github.com/ggml-org/llama.cpp/archive/refs/heads/master.tar.gz

## Concepts
- HTTP Range requests
- curl
- GitHub archive download

## Files
- `/tmp/r1`
- `/tmp/r2`

_Importance: 4 · Confidence: 1_
