---
type: file_edit
title: Update font paths in build_card_back.py to system supplemental fonts directory
description: macOS font path migration from /Library/Fonts to /System/Library/Fonts/Supplemental
resource: agentmemory://observation/obs_mwngohfr_b6c15f242813
tags: ["font path configuration", "macOS system fonts", "os.path.join", "patch edit", "file_edit"]
timestamp: 2026-11-19T11:23:03.106380+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 4
confidence: 1
---
# Summary

A patch edited build_card_back.py to update the Arial font file paths from /Library/Fonts/ to /System/Library/Fonts/Supplemental on macOS. The edit introduced a SUP directory constant and switched to os.path.join for path construction. The modification succeeded with lint passing.

## Facts
- Modified /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py
- Replaced hardcoded REG = "/Library/Fonts/Arial.ttf" and BOLD = "/Library/Fonts/Arial Bold.ttf"
- Added SUP = "/System/Library/Fonts/Supplemental" constant
- Changed REG and BOLD to use os.path.join(SUP, "Arial.ttf") and os.path.join(SUP, "Arial Bold.ttf")
- Patch applied successfully, lint status ok

## Concepts
- font path configuration
- macOS system fonts
- os.path.join
- patch edit

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`

_Importance: 4 · Confidence: 1_
