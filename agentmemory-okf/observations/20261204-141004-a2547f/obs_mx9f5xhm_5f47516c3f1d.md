---
type: Error
title: browser_exec failed during JS validation
description: JavaScript evaluation error in browser_use_shot.py
resource: agentmemory://observation/obs_mx9f5xhm_5f47516c3f1d
tags: ["JavaScript evaluation", "browser automation testing", "determinism verification", "pixel integrity", "error"]
timestamp: 2026-12-04T20:11:33.706987+00:00
source: agentmemory
session_id: 20261204_141004_a2547f
importance: 5
confidence: 1
---
# Summary

An attempt to run a complex JavaScript validation script in the browser failed. The error indicates that the JavaScript expression provided to the harness could not be evaluated, likely due to missing context or syntax errors in the injected script.

## Facts
- The tool attempt was to verify shuffle determinism, mask integrity, and timing using a JS snippet.
- The execution failed with a RuntimeError: "JavaScript evaluation failed".
- The JS snippet attempted to use `cases.real`, `prep()`, and `partition()` within a browser context.
- The error occurred within the `browser_harness` helper during `_js_evaluate`.

## Concepts
- JavaScript evaluation
- browser automation testing
- determinism verification
- pixel integrity

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_shot.py`

_Importance: 5 · Confidence: 1_
