---
type: CommandRun
title: Browser regression test: ambiguous drawings fall back safely
description: Tested Layered and MonsteryPodkladki categories on local stage server
resource: agentmemory://observation/obs_mx9b90dq_22c49c1bc891
tags: ["inlay preview fallback", "regression testing", "browser automation", "commandrun"]
timestamp: 2026-12-04T18:21:58.958288+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Ran a browser automation regression test on the carlton-stage server verifying that drawings with ambiguous/unclear inlay areas safely fall back to showing the original instead of producing bad previews. Layered designs all fell back to original; MonsteryPodkladki mostly produced approximate previews with two falling back. No errors occurred.

## Facts
- Layered category produced 2 design cards, both status "Original shown — inlay areas unclear"
- MonsteryPodkladki category produced 8 design cards: 6 with "Approximate inlay preview", 2 with "Original shown — inlay areas unclear"
- Test URL base: http://127.0.0.1:18753/{category}-black.html
- Tool completed successfully with exit code 0 after ~17s

## Concepts
- inlay preview fallback
- regression testing
- browser automation

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
