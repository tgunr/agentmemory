---
type: CommandRun
title: Python sRGB red channel comparison script executed
description: Compared old vs proposed red channel mappings across darkness values
resource: agentmemory://observation/obs_mx9dah91_f08f6dbe3c42
tags: ["sRGB color space", "gamma correction", "color channel remapping", "Python one-liner", "commandrun"]
timestamp: 2026-12-04T19:19:06.709466+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A Python one-liner compared two sRGB red channel remapping functions across 12 input darkness values. The old approach scales input by 212/255 before linearization and sRGB encoding, while the proposed approach applies a gamma-like 0.4 exponent with a floor at v<3. Results show the new mapping suppresses very low values to 0 and reaches full 255 at maximum input, whereas the old mapping caps at 212.

## Facts
- Command ran via python3 -c with duration 52111ms and exit code 0
- Old mapping: round(255 * srgb(lin(212/255) * v/255))
- New mapping: 0 if v<3 else round(255 * srgb(lin(255/255) * (v/255)^0.4))
- Table compared values 0,1,2,3,4,8,16,32,64,128,192,255
- New mapping outputs 0 for v=0,1,2 while old outputs 9,16,21
- New mapping outputs 255 at v=255, old outputs 212
- Command was flagged for -c flag script execution and auto-approved by saved 'always' approval

## Concepts
- sRGB color space
- gamma correction
- color channel remapping
- Python one-liner

_Importance: 5 · Confidence: 1_
