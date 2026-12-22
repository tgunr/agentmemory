---
type: Error
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage create 'macos-quicklook' in category macos
resource: agentmemory://observation/obs_muh42twi_6dc29f7c78c4
tags: ["skill management", "description length constraint", "macOS Quick Look", "UTI", "qlmanage", "lsregister", "mdls", "error"]
timestamp: 2026-09-25T15:24:15.711631+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the macos-quicklook skill because its description was 120 characters, exceeding the 60-character system-prompt budget. The system requires a single-sentence description starting with the trigger and ending with a period; longer text is truncated to 57 chars plus ellipsis, which destroys routing signal. The entire batch was rolled back with no skills completed.

## Facts
- Action: create skill 'macos-quicklook', category: macos, version: 1.0.0
- Error: description field is 120 chars; new skills must fit 60-char system-prompt budget (one sentence, trigger first, ends with period)
- Skill index truncates descriptions to 57 chars + '...', destroying routing signal
- Batch aborted; all touched skills rolled back; completed_before_failure: 0
- Skill body covers macOS Quick Look UTI mapping, plugin conflicts, qlmanage, lsregister, mdls diagnosis workflow

## Concepts
- skill management
- description length constraint
- macOS Quick Look
- UTI
- qlmanage
- lsregister
- mdls

_Importance: 3 · Confidence: 1_
