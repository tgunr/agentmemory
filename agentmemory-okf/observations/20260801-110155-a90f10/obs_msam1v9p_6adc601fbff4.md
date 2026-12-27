---
type: file_write
title: Failed launchd plist write for llama-server
description: skill_manage write_file to templates/llamacpp-launchd.plist errored: skill '' not found
resource: agentmemory://observation/obs_msam1v9p_6adc601fbff4
tags: ["launchd plist", "llama-server", "macOS background service", "skill_manage", "skill creation", "file_write"]
timestamp: 2026-08-01T16:53:36.008910+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 2
confidence: 1
---
# Summary

A launchd plist template for running llama-server as a macOS background service was submitted for writing, but the skill_manage operation failed because the target skill did not exist in the 'ai' profile. No file was created; the next step is to create the skill with action='create' or use skills_list() to inspect available skills.

## Facts
- Attempted action: skill_manage write_file with file_path templates/llamacpp-launchd.plist
- The file content was a launchd plist for com.davec.llamacpp running /opt/homebrew/bin/llama-server with model /Users/davec/.cache/llama/MODEL.gguf, alias MODEL, host 127.0.0.1, port 8081, -ngl 99, -c 65536, RunAtLoad and KeepAlive true, logs at /tmp/llamacpp.out.log and /tmp/llamacpp.err.log
- The write failed with error: Skill '' not found in active profile 'ai'. Use skills_list() to see available skills. Create it first with action='create'.

## Concepts
- launchd plist
- llama-server
- macOS background service
- skill_manage
- skill creation

## Files
- `templates/llamacpp-launchd.plist`

_Importance: 2 · Confidence: 1_
