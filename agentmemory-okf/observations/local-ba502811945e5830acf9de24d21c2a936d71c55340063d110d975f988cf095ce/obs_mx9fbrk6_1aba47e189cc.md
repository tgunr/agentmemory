---
type: file_edit
title: Inline BFS neighbor helper in PHP flood fill
description: Performance patch at /tmp/hermes-verify-flat-inlay.A1vAPhJM/index.php line 378
resource: agentmemory://observation/obs_mx9fbrk6_1aba47e189cc
tags: ["BFS flood fill", "function inlining", "PHP performance optimization", "code patch", "file_edit"]
timestamp: 2026-12-04T20:16:05.958352+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A patch inlined the add(q) helper function inside a BFS flood-fill loop in index.php, replacing four function calls with direct conditional statements that check bounds and enqueue matching neighbors. This micro-optimization removes per-iteration function call overhead in the hot loop that processes grid cells (x=p%w, y=(p/w)|0). The edit succeeded with no errors; PHP linting was skipped.

## Facts
- Replaced inline helper function add(q) with four direct conditional blocks for left/right/up/down neighbors
- File: /private/tmp/hermes-verify-flat-inlay.A1vAPhJM/index.php (input path /tmp/hermes-verify-flat-inlay.A1vAPhJM/index.php)
- Change removes function call overhead in tight BFS loop processing queue[head++]
- Patch applied successfully; lint skipped because no linter for .php files
- Old code used function add(q){if(selected[q]===id&&!owners[q]){owners[q]=code;queue[tail++]=q;}}; new code inlines q assignment and conditionals

## Concepts
- BFS flood fill
- function inlining
- PHP performance optimization
- code patch

## Files
- `/tmp/hermes-verify-flat-inlay.A1vAPhJM/index.php`

_Importance: 5 · Confidence: 1_
