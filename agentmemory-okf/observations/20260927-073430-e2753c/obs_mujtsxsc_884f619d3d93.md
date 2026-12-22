---
type: CommandRun
title: Searched compaction usage in kilo-strings.txt
description: Python regex scan of /tmp/kilo-strings.txt for compaction-related code
resource: agentmemory://observation/obs_mujtsxsc_884f619d3d93
tags: ["context window compaction", "agent handover subagent", "ContextOverflowError", "compaction threshold percent", "commandrun"]
timestamp: 2026-09-27T12:59:56.553008+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

A Python script scanned /tmp/kilo-strings.txt for occurrences of "compaction", finding 343 hits. The extracted contexts reveal a compaction system that auto-triggers based on context window percentage thresholds, includes a reserved safety buffer, hands off to a dedicated "compaction" subagent with a small model, marks compaction messages with role/mode "compaction", and raises ContextOverflowError when input exceeds the model context limit. This matters for understanding how context compaction is configured and invoked in the codebase.

## Facts
- Total 'compaction' hits: 343
- Compaction threshold percent read via h.cfg.compaction?.threshold_percent
- Auto compaction enabled when h.cfg.compaction?.auto !== false and threshold is a number
- Reserved buffer defaults to Math.min(tiB, dO.maxOutputTokens(model, outputTokenMax))
- Compaction agent handover uses agent name "compaction" with mode "subagent" and small: true
- Compaction messages have role "assistant", mode "compaction", agent "compaction", summary: true
- ContextOverflowError thrown when input exceeds model context window (needsCompaction=true)
- Experimental trigger "experimental.compaction.autocontinue" exists

## Concepts
- context window compaction
- agent handover subagent
- ContextOverflowError
- compaction threshold percent

## Files
- `/tmp/kilo-strings.txt`

_Importance: 5 · Confidence: 1_
