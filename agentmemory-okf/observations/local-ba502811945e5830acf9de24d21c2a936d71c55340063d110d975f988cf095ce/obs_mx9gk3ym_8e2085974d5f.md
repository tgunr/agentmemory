---
type: file_edit
title: Adjust inlay region width filter in pocket verifier
description: Changed inlay detection condition from remainder-2 widths to divisible-by-4 widths
resource: agentmemory://observation/obs_mx9gk3ym_8e2085974d5f
tags: ["pocket verification", "inlay detection", "region filtering", "file_edit"]
timestamp: 2026-12-04T20:50:34.894127+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A patch updated the pocket verification logic so inlay regions are selected when their width is at least 4 and divisible by 4, instead of at least 2 with a remainder of 2 modulo 4. This likely refines classification of inlay regions while leaving the single panel field requirement unchanged.

## Facts
- File: /tmp/hermes-verify-real-pockets.iRFg1XEt/index.php
- Line around 418 changed inlay filter to wd[r.id] >= 4 && wd[r.id] % 4 === 0
- Previous condition was wd[r.id] >= 2 && wd[r.id] % 4 === 2
- panelField filter remains wd[r.id] === 2
- Patch succeeded; no linter available for PHP

## Concepts
- pocket verification
- inlay detection
- region filtering

## Files
- `/tmp/hermes-verify-real-pockets.iRFg1XEt/index.php`

_Importance: 5 · Confidence: 1_
