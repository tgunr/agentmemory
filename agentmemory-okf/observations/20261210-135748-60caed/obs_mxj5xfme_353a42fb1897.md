---
type: file_write
title: Peek-A-Pair box-top render script (3 concepts, 300 dpi)
description: Python/PIL generator for 127.5x82.2mm box tops + side strip
resource: agentmemory://observation/obs_mxj5xfme_353a42fb1897
tags: ["PIL image generation", "box packaging design", "SVG base64 extraction", "image cropping heuristic", "file_write"]
timestamp: 2026-12-11T15:50:42.518271+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

A Python rendering script was written to generate three Peek-A-Pair box-top concept images plus a side strip. It uses PIL and numpy to composite tilted animal cards, a double-border frame, title ribbon, and scattered scene elements at 300 dpi, sourcing animal art from SVGs with embedded base64 PNGs.

## Facts
- Script renders three box-top concepts to box/ideas/idea-{1,2,3}.png at 300 dpi
- Box dimensions 127.5 x 82.2 mm; side strip 76.7 x 33.0 mm
- Style reference is Memory Top.svg: double border, big title, ribbon, tilted animal cards, scattered scene
- animal() loads animals/{name}.svg embedded base64 PNG, crops bottom dark name band via numpy row analysis
- 24 animal names in ORDER list: hen, pheasant, peacock, goose, turkey, duck, owl, ram, horse, rabbit, hedgehog, llama, donkey, cat, bull, buffalo, pig, dog, goat, rooster, cow, bee, sheep, chick
- Palette: RED (149,36,29), TEAL (45,104,104), MUSTARD, CORAL, MINT, SKY, PINK, CREAM, WHITE
- Fonts: Brush Script (title), DIN Condensed Bold (caps), Bradley Hand Bold, SF Pro Rounded Heavy/Medium
- Layout helpers: mm(), fit() font sizing, center(), tracked() letter spacing, frame() double rounded border, ribbon()
- Title "Peek-A-Pair", slogan "LIFT, LOOK, REMEMBER", rules list for gameplay

## Concepts
- PIL image generation
- box packaging design
- SVG base64 extraction
- image cropping heuristic

## Files
- `box/ideas/idea-{1,2,3}.png`

_Importance: 5 · Confidence: 1_
