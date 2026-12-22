---
type: file_edit
title: Updated cli-dispatch.md with $1 substitution pitfall documentation
description: Patched reference doc for model-selection-routing skill
resource: agentmemory://observation/obs_mt32u2sd_c0be3f952605
tags: ["shell variable substitution", "shlex.quote", "quick_commands type: exec", "command dispatch", "file_edit"]
timestamp: 2026-08-21T15:00:58.904800+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A patch operation updated the cli-dispatch.md reference document to clarify that $1/$@ substitution is performed by the gateway and CLI via shlex.quote rather than pure shell expansion. A new pitfall section was added documenting what happens when $1 is not substituted in quick_commands type: exec commands, affecting four slash commands. The change was successful with no linting performed on markdown files.

## Facts
- File edited: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/cli-dispatch.md
- Replaced explanation of $1 shell expansion with note that gateway and CLI substitute $1/$@ using shlex.quote
- Added pitfall section for $1 not substituted in quick_commands type: exec affecting /optimize, /route, /classify, /action
- Cross-references optimize/references/dispatch.md for the same pitfall and fix
- Patch applied successfully; lint skipped for .md files

## Concepts
- shell variable substitution
- shlex.quote
- quick_commands type: exec
- command dispatch

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/cli-dispatch.md`

_Importance: 5 · Confidence: 1_
