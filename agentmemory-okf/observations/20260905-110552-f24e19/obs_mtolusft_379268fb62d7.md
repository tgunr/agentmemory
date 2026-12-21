---
type: CommandRun
title: Set HF_HOME and committed dotfile changes
description: Verified HF_HOME in fresh bash and zsh login shells and committed startup config in ~/.startup
resource: agentmemory://observation/obs_mtolusft_379268fb62d7
tags: ["HF_HOME environment variable", "login shell initialization", "bash and zsh startup files", "dotfiles git commit", "commandrun"]
timestamp: 2026-09-05T16:36:34.549027+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

The command confirmed that HF_HOME is set correctly in fresh login shells for both bash and zsh. It then committed the updated startup files in the ~/.startup repository. This ensures the Hugging Face cache location is applied consistently across login shells.

## Facts
- bash login shell reports HF_HOME=/Volumes/AI/cache/huggingface
- zsh login shell reports HF_HOME=/Volumes/AI/cache/huggingface
- git commit 420775fb was created in /Users/davec/.startup with message "Set HF_HOME to /Volumes/AI/cache/huggingface"
- The commit changed 2 files, adding 6 insertions, covering .bash_profile and .zprofile

## Concepts
- HF_HOME environment variable
- login shell initialization
- bash and zsh startup files
- dotfiles git commit

## Files
- `/Users/davec/.startup/.bash_profile`
- `/Users/davec/.startup/.zprofile`

_Importance: 4 · Confidence: 1_
