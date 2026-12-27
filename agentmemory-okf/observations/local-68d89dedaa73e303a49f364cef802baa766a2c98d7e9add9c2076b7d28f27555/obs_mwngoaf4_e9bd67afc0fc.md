---
type: CommandRun
title: build_card_back.py fails due to missing system font
description: terminal execution in card-back directory
resource: agentmemory://observation/obs_mwngoaf4_e9bd67afc0fc
tags: ["missing font", "build script failure", "commandrun"]
timestamp: 2026-11-19T11:22:54.013150+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 5
confidence: 1
---
# Summary

The python build script build_card_back.py could not execute because the required system font /Library/Fonts/Arial.ttf is missing, resulting in a non-zero exit code and halting the build process.

## Facts
- Command attempted: cd to card-back directory, run python3 build_card_back.py, then ls -la
- Error: missing font /Library/Fonts/Arial.ttf
- Exit code: 1
- Working directory: /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back

## Concepts
- missing font
- build script failure

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back`

_Importance: 5 · Confidence: 1_
