---
type: CommandRun
title: Browser regression test for multicolor random inlay stability
description: carlton-stage-regression session testing grid-style persistence on Floral.html
resource: agentmemory://observation/obs_mx9dnn2r_205e894a18f2
tags: ["ブラウザ自動化回帰テスト", "browser automation regression test", "canvas pixel hash comparison", "FNV-1a hashing", "multicolor random inlay", "grid-style persistence", "commandrun"]
timestamp: 2026-12-04T19:29:20.787546+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 6
confidence: 1
---
# Summary

Ran a browser-based regression test on Floral.html to verify multicolor random inlay behavior. The script captured canvas pixel data for solid, random, and repeat random grid styles, comparing FNV-1a hashes to confirm stability. Results show random inlay selects ~164k pixels across 742 distinct colors with even hue distribution, preserves all 2590 ink-black pixels, and produces a stable hash (2517672322) even after switching to gold and back to random, confirming the inlay effect is deterministic and repeatable.

## Facts
- Tool: browser_exec, duration 29772ms, no errors, exit code 0
- Session: carlton-stage-regression, task_id local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
- Tested grid styles in sequence: solid, random, gold, random (repeat)
- Solid grid hash: 636904898, unchanged=True
- Random grid: status='Approximate inlay preview', selected=164535, distinctColors=742
- Random hue bins: [377, 32848, 29483, 35726, 31748, 34353], inkBlack=2590/inkTotal=2590
- Random hash: 2517672322; repeat after gold produced identical hash, stable=True
- Pixel comparison uses FNV-1a hash (offset 2166136261, prime 16777619) on canvas ImageData

## Concepts
- ブラウザ自動化回帰テスト
- browser automation regression test
- canvas pixel hash comparison
- FNV-1a hashing
- multicolor random inlay
- grid-style persistence

## Files
- `http://127.0.0.1:18753/Floral.html`

_Importance: 6 · Confidence: 1_
