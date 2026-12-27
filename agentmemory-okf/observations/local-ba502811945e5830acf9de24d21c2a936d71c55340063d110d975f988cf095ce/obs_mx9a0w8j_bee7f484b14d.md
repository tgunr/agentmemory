---
type: CommandRun
title: Record gold-on-black baseline preview on carltoncrafted.com
description: Browser regression capture for Floral category design
resource: agentmemory://observation/obs_mx9a0w8j_bee7f484b14d
tags: ["visual regression testing", "canvas pixel hashing", "browser automation baseline", "commandrun"]
timestamp: 2026-12-04T17:47:40.723081+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A browser regression step captured the current "gold" grid-style preview of a Floral design on the production site. The rendered design image (400x786) hashed to 1110024545 and displayed "Gold preview" status, establishing a baseline for future comparison.

## Facts
- URL: https://carltoncrafted.com/designs/?cat=Floral
- Selected grid-style radio value "gold"
- Canvas image dimensions: 400x786
- FNV-style pixel hash: 1110024545
- Preview status text: "Gold preview"
- Session: carlton-prod-regression
- Execution succeeded with no error

## Concepts
- visual regression testing
- canvas pixel hashing
- browser automation baseline

_Importance: 5 · Confidence: 1_
