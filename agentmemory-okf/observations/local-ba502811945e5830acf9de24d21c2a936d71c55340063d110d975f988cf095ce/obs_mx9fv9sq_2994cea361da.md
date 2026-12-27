---
type: CommandRun
title: Browser verification of floral flat-inlay rendering
description: Ran browser_exec on Floral.html depth1, comparing solid vs random grid styles across first 6 designs
resource: agentmemory://observation/obs_mx9fv9sq_2994cea361da
tags: ["flat inlay verification", "browser automation testing", "pixel-level image comparison", "Floral panel designs", "commandrun"]
timestamp: 2026-12-04T20:31:16.058655+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Verified flat-inlay rendering for the first six Floral designs by capturing mask data under solid grid style, switching to random, and comparing pixel-level inlay output. All designs rendered "Approximate inlay preview" with 12 flat colors, zero off-palette pixels, and zero black mismatches, indicating consistent inlay behavior. Results were appended to category-verified.jsonl with Floral replacing prior entries.

## Facts
- Tool: browser_exec on session carlton-flat-stage, exit_code 0, success true, duration ~16.7s
- Tested first 6 .design elements on http://127.0.0.1:18754/Floral.html?v=depth1
- All 6 designs show status "Approximate inlay preview" for both solid and random grid styles
- Each design has 12 flat colors, 0 off-palette pixels, 0 black mismatch
- Inlay pixel counts: 164535, 155210, 183242, 108060, ... (truncated)
- Results merged into /tmp/hermes-verify-flat-inlay.A1vAPhJM/category-verified.jsonl, replacing Floral entries from category-final.jsonl
- Summary computed: count, categoryCount, valid (inlay>0), multicolor (flatColors>1), offPalettePixels, blackMismatch, fallback (Original shown in random)

## Concepts
- flat inlay verification
- browser automation testing
- pixel-level image comparison
- Floral panel designs

## Files
- `/tmp/hermes-verify-flat-inlay.A1vAPhJM/category-final.jsonl`
- `/tmp/hermes-verify-flat-inlay.A1vAPhJM/category-verified.jsonl`

_Importance: 5 · Confidence: 1_
