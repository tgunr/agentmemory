---
type: file_edit
title: Changed strip font from BOLD to REG and added STRIP_MAX print in build_card_back.py
description: post_tool_call patch on card-back build script
resource: agentmemory://observation/obs_mwngtrh7_e68c8218914b
tags: ["font weight change BOLD to REG", "card back layout", "print debug statement", "file_edit"]
timestamp: 2026-11-19T11:27:09.397757+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 5
confidence: 1
---
# Summary

A patch edited build_card_back.py to switch the strip font from BOLD to REG and introduced a STRIP_MAX usable-width calculation with a debug print. The change affects how strip width is computed in the card-back layout script and passed lint checks.

## Facts
- Replaced font(BOLD, STRIP_PT) with font(REG, STRIP_PT) in strip_w calculation
- Added STRIP_MAX = CARD_W - 2 * MARGIN_X
- Added print("strip usable: %.2f mm" % STRIP_MAX)
- File modified: /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py
- Patch applied successfully, lint status ok

## Concepts
- font weight change BOLD to REG
- card back layout
- print debug statement

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`

_Importance: 5 · Confidence: 1_
