---
type: file_edit
title: Add HF_HOME to .zprofile for external model cache
description: Patch to /Users/davec/.startup/.zprofile sets HF_HOME=/Volumes/AI/cache/huggingface
resource: agentmemory://observation/obs_mtolulti_53ee405b5a39
tags: ["environment variable configuration", "Hugging Face cache / HF_HOME", "zsh startup profile (.zprofile)", "external volume mount /Volumes/AI", "file_edit"]
timestamp: 2026-09-05T16:36:25.956113+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

A patch appended an environment configuration to the user's zsh startup profile so Hugging Face model downloads are cached on the external /Volumes/AI volume rather than the default local cache. This matters for disk space and persistence across restarts on this machine.

## Facts
- Edited /Users/davec/.startup/.zprofile (path resolved to /Users/davec/.startup/.zprofile)
- Added a comment and export line: HF_HOME="/Volumes/AI/cache/huggingface"
- Existing content preserved: PATH includes $HOME/.local/bin and comment "# Hermes Agent — ensure ~/.local/bin is on PATH"
- Patch applied successfully; lint skipped (no linter for shell profile files)

## Concepts
- environment variable configuration
- Hugging Face cache / HF_HOME
- zsh startup profile (.zprofile)
- external volume mount /Volumes/AI

## Files
- `/Users/davec/.startup/.zprofile`

_Importance: 5 · Confidence: 1_
