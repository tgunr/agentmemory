---
type: CommandRun
title: SSH to pve.local: kill git clone, rm llama.cpp, fetch tarball via codeload
description: Fallback to GitHub codeload tarball download after slow/blocked git clone of llama.cpp
resource: agentmemory://observation/obs_mtg3ky9p_c88bbba17720
tags: ["SSH remote command execution", "llama.cpp installation", "GitHub codeload tarball download", "curl transfer metrics", "recursive delete cleanup", "smart approval auto-approve", "build from source fallback", "commandrun"]
timestamp: 2026-08-30T17:42:53.048909+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The agent abandoned a git clone of the llama.cpp repository on pve.local and switched to downloading the master tarball directly from the codeload CDN as a fast path. It cleaned up the partial checkout and scheduled a 120-second-bounded curl with transfer metrics plus a size check, but the captured stdout was empty despite a zero exit code, leaving the actual download result unverified.

## Facts
- Command executed over SSH against host pve.local
- Killed lingering process matching "git clone.*llama.cpp" via pkill, then slept 1s
- Removed existing directory ~/llama.cpp with rm -rf (recursive delete)
- Downloaded tarball from https://codeload.github.com/ggml-org/llama.cpp/tar.gz/refs/heads/master to /tmp/llamacpp.tar.gz
- curl flags: -sL --max-time 120, with -w format reporting http code, size_download, speed_download, output piped through tail -3
- Post-download ls -la of /tmp/llamacpp.tar.gz to verify file size
- exit_code 0 but captured output was empty (no echo headers, timing or ls output returned)
- Command flagged as recursive delete and auto-approved by smart approval

## Concepts
- SSH remote command execution
- llama.cpp installation
- GitHub codeload tarball download
- curl transfer metrics
- recursive delete cleanup
- smart approval auto-approve
- build from source fallback

## Files
- `~/llama.cpp`
- `/tmp/llamacpp.tar.gz`

_Importance: 5 · Confidence: 1_
