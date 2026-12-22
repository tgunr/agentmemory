---
type: file_edit
title: Patched huggingface-cache.md with token migration section
description: skill_manage applied patch to ml-model-storage skill knowledge file
resource: agentmemory://observation/obs_mtomyv0x_2782055603af
tags: ["Hugging Face cache relocation", "HF_HOME environment variable", "HF_TOKEN authentication", "macOS launchctl setenv", "dotfile management", "file_edit"]
timestamp: 2026-09-05T17:07:44.140371+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

A patch was applied to references/huggingface-cache.md via the skill_manage tool for the ml-model-storage skill. The edit added section 5b covering auth token migration alongside cache relocation, warned that short Hugging Face fine-grained tokens (~36 chars) are valid rather than truncated placeholders, and provided a curl-based verification command as an alternative to hf auth whoami. The operation completed successfully.

## Facts
- File edited: references/huggingface-cache.md
- Skill: ml-model-storage
- Action: patch (old_string replaced with new_string)
- Added section 5b covering moving HF auth token with relocated cache
- Added guidance: short hf_ fine-grained tokens (~36 chars) are valid, not placeholders
- Added curl verification method for HF_TOKEN since hf auth whoami can be garbled
- Operation succeeded: 1 operation applied

## Concepts
- Hugging Face cache relocation
- HF_HOME environment variable
- HF_TOKEN authentication
- macOS launchctl setenv
- dotfile management

## Files
- `references/huggingface-cache.md`

_Importance: 5 · Confidence: 1_
