---
type: CommandRun
title: Attempted tailscale installation via apt failed
description: Ran apt-get update and apt-get install tailscale on Debian trixie
resource: agentmemory://observation/obs_mxuaot4y_1347ba1564dd
tags: ["apt package management", "tailscale installation", "SHA1 deprecation", "apt repository signing key", "commandrun"]
timestamp: 2026-12-19T10:49:26.146105+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

The agent attempted to install tailscale using apt on a Debian trixie system. The repository update partially failed because an LLVM signing key used SHA1, which is no longer accepted after 2026-02-01, and tailscale could not be located in the available package indexes, so installation did not complete.

## Facts
- Command executed: cd /home/davec && sudo apt-get update -qq 2&>1 | tail -2 && sudo apt-get install -y tailscale 2&>1 | tail -6
- apt-get update warned about apt.llvm.org/trixie InRelease; signing key 6084F3CF814B57C1CF12EFD515CF4D18AF4F7421 not bound due to SHA1 deprecation since 2026-02-01
- apt-get install failed with E: Unable to locate package tailscale
- Command exit code was 0 despite install failure because the pipeline succeeded
- Command duration was 3283 ms

## Concepts
- apt package management
- tailscale installation
- SHA1 deprecation
- apt repository signing key

## Files
- `/home/davec`

_Importance: 5 · Confidence: 1_
