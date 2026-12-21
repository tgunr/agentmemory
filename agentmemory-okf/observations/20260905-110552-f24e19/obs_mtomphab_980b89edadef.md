---
type: CommandRun
title: Configured Hugging Face token and dotfiles for new HF_HOME
description: Set up HF authentication for /Volumes/AI/cache/huggingface and shell sessions
resource: agentmemory://observation/obs_mtomphab_980b89edadef
tags: ["Hugging Face authentication", "HF_TOKEN environment variable", "shell dotfiles configuration", "commandrun"]
timestamp: 2026-09-05T17:00:26.419181+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

Read a 37-character Hugging Face API token (prefix hf_MeE) from ~/.cache/huggingface/token, copied authentication files to a new HF_HOME directory on an external volume, and appended HF_TOKEN exports to both .bash_profile and .zprofile for user davec. This ensures Hugging Face authentication works from the new cache location and persists across shell sessions.

## Facts
- HF token is 37 characters long with prefix hf_MeE
- Copied token and stored_tokens to /Volumes/AI/cache/huggingface/
- Appended export HF_TOKEN to /Users/davec/.startup/.bash_profile
- Appended export HF_TOKEN to /Users/davec/.startup/.zprofile
- Exit code was 0 with no errors

## Concepts
- Hugging Face authentication
- HF_TOKEN environment variable
- shell dotfiles configuration

## Files
- `~/.cache/huggingface/token`
- `~/.cache/huggingface/stored_tokens`
- `/Volumes/AI/cache/huggingface/token`
- `/Volumes/AI/cache/huggingface/stored_tokens`
- `/Users/davec/.startup/.bash_profile`
- `/Users/davec/.startup/.zprofile`

_Importance: 5 · Confidence: 1_
