---
type: CommandRun
title: Disable multiple hermes tools via terminal
description: Disabled video_gen, video, image_gen, x_search, tts, todo, context_engine, web-search-plus
resource: agentmemory://observation/obs_muqifcwn_ec008288fb09
tags: ["hermes tools", "disable tools", "tool configuration", "agent capabilities", "commandrun"]
timestamp: 2026-10-02T05:15:50.420584+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A terminal command iterated over eight hermes tools and disabled each one successfully, then listed remaining enabled tools. The disabled set covered media generation, search, TTS, todo, context engine, and web-search-plus capabilities. Despite being disabled in the loop, context_engine appeared as enabled in the final listing, indicating possible re-enablement or state inconsistency between the disable and list operations.

## Facts
- Command executed: cd ~ && for t in video_gen video image_gen x_search tts todo context_engine web-search-plus; do hermes tools disable $t >/dev/null 2&>1 && echo "disabled $t"; done; echo "--- remaining enabled ---"; hermes tools list 2&>1 | grep -E "✓ enabled" | head -30
- All eight target tools reported as disabled: video_gen, video, image_gen, x_search, tts, todo, context_engine, web-search-plus
- Exit code was 0 with no error output
- Remaining enabled tools included web, browser, terminal, file, code_execution, vision, skills, kanban, memory, context_engine, session_search, connections, clarify, delegation, cronjob, computer_use
- context_engine appeared both in the disabled list and in the final enabled listing

## Concepts
- hermes tools
- disable tools
- tool configuration
- agent capabilities

_Importance: 5 · Confidence: 1_
