---
type: CommandRun
title: Browser test of flat inlay colors across 3 categories
description: carlton-flat-stage session, 18 designs tested
resource: agentmemory://observation/obs_mx9fknvm_bdda918f159e
tags: ["flat color inlay", "browser automation testing", "palette validation", "commandrun"]
timestamp: 2026-12-04T20:23:01.090820+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Ran a browser automation script that verified flat-color inlay rendering across 18 designs in three categories. Every design correctly applied all 12 palette colors with zero off-palette or black-mismatch pixels, and all previews displayed as approximate inlay without fallback. The test confirms flat color mapping is working correctly.

## Facts
- Categories tested: Circular, Geometric, Art_Nouveau (6 designs each)
- All 18 designs rendered "Approximate inlay preview" for both solid and random grid styles
- Each design used exactly 12 flat colors with 0 off-palette pixels
- 0 black mismatch pixels across all designs
- No design fell back to "Original shown"
- Results saved to /tmp/hermes-verify-flat-inlay.A1vAPhJM/category-results.jsonl

## Concepts
- flat color inlay
- browser automation testing
- palette validation

## Files
- `/tmp/hermes-verify-flat-inlay.A1vAPhJM/category-results.jsonl`

_Importance: 5 · Confidence: 1_
