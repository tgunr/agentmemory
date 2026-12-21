---
type: CommandRun
title: skill_manage batch failed on ml-model-storage create due to description length
description: Batch aborted, all changes rolled back after 3 prior patches succeeded
resource: agentmemory://observation/obs_mtom13z3_1e8e7faf70b2
tags: ["skill management", "batch operations", "atomic rollback", "macOS ML model storage", "Samba mount", "skill description length limit", "commandrun"]
timestamp: 2026-09-05T16:41:29.428523+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

The skill_manage tool attempted a batch of 4 operations. The first three patches (updating samba-mount-access mount documentation and dotfile-management shell startup guidance) succeeded, but the fourth operation—creating an ml-model-storage skill—was rejected because its YAML description was 146 characters, exceeding the 60-character limit for system-prompt skill descriptions. Because the batch is atomic, all changes were rolled back despite the prior successes.

## Facts
- skill_manage batch contained 4 operations: 3 patches followed by 1 create
- Operation index 3 (create skill 'ml-model-storage', category mlops) failed: description was 146 chars, exceeding the 60-char system-prompt budget
- Error requires new skill descriptions to be one sentence, trigger first, ending with a period; longer descriptions are truncated to 57 chars + '...', destroying routing signal
- Batch is atomic: all touched skills rolled back, including the 3 completed patches
- Patched skills: samba-mount-access (twice: mount access pitfalls and case-insensitive shadowing warning), dotfile-management (shell startup order and GUI app env var note)
- Create target was ml-model-storage skill about relocating HF/Ollama/LM Studio/ComfyUI caches on /Volumes/AI (Samba share //davec@SAMBA/ai, read/write from SSH backend)

## Concepts
- skill management
- batch operations
- atomic rollback
- macOS ML model storage
- Samba mount
- skill description length limit

## Files
- `samba-mount-access`
- `dotfile-management`
- `ml-model-storage`

_Importance: 5 · Confidence: 1_
