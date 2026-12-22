---
type: CommandRun
title: Git commit adds HF_TOKEN export alongside HF_HOME
description: Terminal command in /Users/davec/.startup repository
resource: agentmemory://observation/obs_mtomsaep_96e71a06faf7
tags: ["git commit", "environment variable configuration", "HF_HOME", "HF_TOKEN", "dotfiles management", "commandrun"]
timestamp: 2026-09-05T17:02:37.486331+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

A terminal command committed changes to .bash_profile and .zprofile in the ~/.startup git repository, adding HF_TOKEN export configuration alongside the previously configured HF_HOME environment variable. The new commit e2acd06e follows commit 420775fb which set HF_HOME to /Volumes/AI/cache/huggingface. This tracks Hugging Face cache and authentication settings in dotfiles.

## Facts
- Commit e2acd06e: "Add HF_TOKEN export alongside HF_HOME", 2 files changed, 6 insertions(+)
- Previous commit 420775fb: "Set HF_HOME to /Volumes/AI/cache/huggingface"
- Files staged and committed: .bash_profile and .zprofile
- Repository path: /Users/davec/.startup
- Command exit code: 0

## Concepts
- git commit
- environment variable configuration
- HF_HOME
- HF_TOKEN
- dotfiles management

## Files
- `/Users/davec/.startup/.bash_profile`
- `/Users/davec/.startup/.zprofile`

_Importance: 5 · Confidence: 1_
