---
type: CommandRun
title: Mobile Layout Overflow Audit
description: Testing 390px width layout via same-origin iframe injection
resource: agentmemory://observation/obs_mxosy81k_d74d341ab75d
tags: ["viewport simulation", "layout overflow detection", "same-origin iframe testing", "DOM inspection", "commandrun"]
timestamp: 2026-12-15T14:34:01.400724+00:00
source: agentmemory
session_id: local-7350fd1bc93ff9856d8553a6c895bcf6b4015adaa64d734c627bccf96965f47d
importance: 5
confidence: 1
---
# Summary

Executed a custom Python script via browser_exec to simulate a 390px mobile viewport using an iframe. The script checks for horizontal overflow and identifies elements causing width issues. Most pages appear to fit correctly within the target width.

## Facts
- Tested URLs: "/", "/pages/contact.php", and "/designs/"
- Root ("/") layout: 390px width, 375px scroll width, no overflow detected.
- "/pages/contact.php" failed to load in iframe (likely X-Frame-Options/CSP).
- "/designs/" layout: 390px width, 375px scroll width, no overflow detected.

## Concepts
- viewport simulation
- layout overflow detection
- same-origin iframe testing
- DOM inspection

## Files
- `https://carltoncrafted.com/`

_Importance: 5 · Confidence: 1_
