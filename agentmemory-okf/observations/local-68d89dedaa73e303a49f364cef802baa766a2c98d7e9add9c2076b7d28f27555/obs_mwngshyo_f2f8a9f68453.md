---
type: Error
title: Code execution failed with NameError on persum variable
description: Re-running card-back layout math without executing file-writing script
resource: agentmemory://observation/obs_mwngshyo_f2f8a9f68453
tags: ["Python f-string walrus operator", "PIL ImageFont text measurement", "layout math validation", "error"]
timestamp: 2026-11-19T11:26:10.411595+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 4
confidence: 1
---
# Summary

A Python snippet intended to verify the label/example text-fitting math from build_card_back.py crashed before printing any results. The f-string used a walrus operator assignment persum:=... which raised NameError, indicating the assignment expression did not bind the variable as expected in this execution context. No usable measurements were produced, so the layout validation must be rerun with corrected syntax.

## Facts
- Code attempted to re-run layout math from build_card_back.py without executing it (to avoid file writes)
- Failed with NameError: name 'persum' is not defined at line 20 of the cell
- Error occurred in f-string using walrus assignment persum:=persglyph_sum if False else round(perglyph_sum,2)
- Exit code 1, no stdout captured; kernel state reset after error
- Used PIL ImageFont to measure label and example text widths in mm for four card-back rows
- Target script path: /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py

## Concepts
- Python f-string walrus operator
- PIL ImageFont text measurement
- layout math validation

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`

_Importance: 4 · Confidence: 1_
