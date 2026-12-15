---
type: Error
title: Memory consolidation failure
description: Failed to update memory with system infrastructure facts
resource: agentmemory://observation/obs_mxmvh0wx_94a96208ec0c
tags: ["SAMBA latency", "macOS launchctl headless", "llama.cpp configuration", "LaunchAgent", "rsync synchronization", "error"]
timestamp: 2026-12-14T06:09:05.505600+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The attempt to consolidate multiple infrastructure and environment facts into memory failed after 4 retries. This includes critical details about SAMBA latency, macOS launchctl headless commands, and local LLM configurations.

## Facts
- Pro.local mounts 10 SAMBA shares via ~/bin/mount-samba-shares.sh; SAMBA latency (~30ms/op) is too high for the skill-scan hot path.
- Shared-skills are mirrored to ~/.hermes/shared-skills via rsync from SAMBA using LaunchAgent com.davec.hermes-shared-skills-sync.
- macOS headless launchctl usage: use `launchctl bootstrap user/$(id -u) <plist>` instead of gui/501 to avoid error 125/134.
- pve.local local LLM: llama.cpp on 127.0.0.1:8080, CPU-only, Qwen2.5-14B q4_K_M, n_ctx 131072.
- Agents tab user sections are display-only folders (bot ui_meta) under gateway groups.

## Concepts
- SAMBA latency
- macOS launchctl headless
- llama.cpp configuration
- LaunchAgent
- rsync synchronization

## Files
- `~/bin/mount-samba-shares.sh`

_Importance: 5 · Confidence: 1_
