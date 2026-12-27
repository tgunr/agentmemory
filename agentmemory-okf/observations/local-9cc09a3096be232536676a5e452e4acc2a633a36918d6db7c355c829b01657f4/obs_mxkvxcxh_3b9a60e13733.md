---
type: CommandRun
title: Searched JS bundles for print-related code
description: Terminal grep in /tmp/atomm for print context in *.js
resource: agentmemory://observation/obs_mxkvxcxh_3b9a60e13733
tags: ["JavaScript bundle inspection", "grep regex search", "craft category mapping", "minified code analysis", "exposure data logic", "commandrun"]
timestamp: 2026-12-12T20:46:15.221481+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 3
confidence: 1
---
# Summary

A terminal inspection searched JavaScript files in /tmp/atomm for occurrences of print with surrounding context. The results revealed bundled code linking print to a craft category and conditional exposure-data logic, which helps locate how print-specific behavior is implemented.

## Facts
- Ran command: cd /tmp/atomm && grep -ohE '.{160}`print`.{160}' *.js | head -4
- Command completed with exit_code 0, status ok, and no error; duration was 13534 ms.
- Output included minified/bundled JavaScript snippets around print-related identifiers, showing craft category mappings: qie_ge to cutting, diao_ke to engraving, fu_diao to relief, nei_diao to 3d, ping_mian_da_yin to print, and ci_xiu to embroidery.
- Output also showed functions Z6 and Q6 that map craft codes through a lookup table and filter/collect exposure makings, tools, collections, and hubs when the project type is projects, sort type is relevance, and crafts are not exactly the single print category.

## Concepts
- JavaScript bundle inspection
- grep regex search
- craft category mapping
- minified code analysis
- exposure data logic

## Files
- `/tmp/atomm`

_Importance: 3 · Confidence: 1_
