---
type: Error
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage create for macos-memory-optimization failed validation
resource: agentmemory://observation/obs_mt5l13im_5cef546bcef5
tags: ["skill creation validation", "description length budget", "macOS memory optimization", "osascript", "vm_stat", "launchctl blocked by gateway", "Ollama launchd job", "error"]
timestamp: 2026-08-23T09:05:51.877551+00:00
source: agentmemory
session_id: 20260823_033321_4f95ae
importance: 4
confidence: 1
---
# Summary

The macos-memory-optimization skill creation was rejected because its frontmatter description was 373 characters, far over the 60-character system-prompt budget for new skills. The fix is to shorten the description to a single trigger-first sentence ending in a period and move the procedural detail (osascript quit workflow, vm_stat parsing, launchctl gateway restriction) into the body, then retry the create.

## Facts
- Action: skill_manage create, category "macos", skill name "macos-memory-optimization"
- Failure reason: frontmatter description was 373 chars; new skills must fit a 60-char system-prompt budget
- Validation rule: one sentence, trigger first, ends with a period
- Skill index truncates longer descriptions to 57 chars + '...', destroying the routing signal
- Guidance: move detail into the skill body
- Draft content documented: osascript GUI app quit over SSH with protected set (Hermes, Finder), vm_stat memory-available proxy (strip trailing dot from page counts, e.g. 525030.), launchctl bootout/unload/load/bootstrap blocked by gateway static content guard, Ollama launchd job net.polymicro.ollama with KeepAlive=true, host guard requiring hostname match, note that ollama list/ps can hang
- Content was truncated in the input payload, so the tail of the skill body is not captured

## Concepts
- skill creation validation
- description length budget
- macOS memory optimization
- osascript
- vm_stat
- launchctl blocked by gateway
- Ollama launchd job

_Importance: 4 · Confidence: 1_
