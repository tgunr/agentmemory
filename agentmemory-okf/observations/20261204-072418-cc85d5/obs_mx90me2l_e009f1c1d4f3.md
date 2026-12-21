---
type: discovery
title: Loaded visual-design skill for generating visual artifacts
description: Skill metadata and decision guide retrieved via skill_view (call_95d01d2d859e4d0abfe6afcb766aa98b)
resource: agentmemory://observation/obs_mx90me2l_e009f1c1d4f3
tags: ["visual-design skill", "SVG diagrams", "infographics", "HTML/CSS design", "design tokens (DESIGN.md)", "Excalidraw diagrams", "pixel art palettes", "ComfyUI workflows", "discovery"]
timestamp: 2026-12-04T13:24:27.453819+00:00
source: agentmemory
session_id: 20261204_072418_cc85d5
importance: 2
confidence: 1
---
# Summary

The agent loaded the visual-design skill documentation to learn available tooling for creating diagrams, infographics, HTML/CSS mockups, and design tokens. The skill provides a decision guide mapping task types to specific reference workflows. This matters because it defines which generator/approach to use for future visual artifact requests.

## Facts
- Skill name: visual-design, version 1.0.0, author Hermes Agent, license MIT, path /Users/davec/.hermes/skills/creative/visual-design/SKILL.md
- Description: generate SVG diagrams, infographics, HTML/CSS designs, hand-drawn diagrams, design tokens, web mockups, and browser demos
- Skill sections: architecture-diagram (dark-themed SVG cloud/infra diagrams as standalone HTML), baoyu-infographic (21 layouts x 21 styles, HTML/CSS), claude-design (single-file landing pages/prototypes), design-md (Google DESIGN.md token spec), baoyu-comic (educational comics), pixel-art (period-correct palettes NES/Game Boy/PICO-8/SNES/PS1/N64), comfyui (image/video/audio via comfy-cli and REST/WebSocket API), excalidraw (hand-drawn JSON diagrams), popular-web-designs (54 real design systems like Stripe, Linear, Vercel), sketch (rapid 2-3 HTML mockups), pretext (@chenglou/pretext creative browser demos)
- Decision guide mapping: infra diagram to architecture-diagram, data viz to baoyu-infographic, quick landing page to claude-design, design tokens to design-md, hand-drawn diagram to excalidraw, game sprite to pixel-art, ComfyUI generation to comfyui, brand matching to popular-web-designs, 2-3 design comparison to sketch, creative experiment to pretext; laser engraving points to a separate laser-engraving skill
- Output was truncated after the linked_files reference list, but success=true and no errors

## Concepts
- visual-design skill
- SVG diagrams
- infographics
- HTML/CSS design
- design tokens (DESIGN.md)
- Excalidraw diagrams
- pixel art palettes
- ComfyUI workflows
- Pretext browser demos

## Files
- `/Users/davec/.hermes/skills/creative/visual-design/SKILL.md`
- `/Users/davec/.hermes/skills/creative/visual-design/references/popular-web-designs.md`

_Importance: 2 · Confidence: 1_
