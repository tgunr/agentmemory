---
type: CommandRun
title: Verified gold preview unchanged via canvas hash
description: Browser check after selecting gold option
resource: agentmemory://observation/obs_mx9fn5yn_d0daa6388238
tags: ["visual regression check", "canvas pixel hash", "browser automation", "commandrun"]
timestamp: 2026-12-04T20:24:57.839013+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

Browser automation selected the gold option and captured a canvas hash of the rendered preview. The hash matched the expected baseline, confirming the gold preview remained unchanged with status "Gold preview".

## Facts
- Selected dialog input with value "gold" in browser session "carlton-flat-stage".
- Computed a hash over canvas image data; result was 1224160503.
- Hash matched the expected baseline, confirming the preview was unchanged.
- Preview status text was "Gold preview".

## Concepts
- visual regression check
- canvas pixel hash
- browser automation

_Importance: 4 · Confidence: 1_
