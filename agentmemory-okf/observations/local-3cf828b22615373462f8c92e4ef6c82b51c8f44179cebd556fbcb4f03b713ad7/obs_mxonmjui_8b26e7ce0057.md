---
type: discovery
title: Gold-on-black CSS theme specification
description: Detailed analysis of CSS tokens and selector overrides for Carlton Crafted designs page
resource: agentmemory://observation/obs_mxonmjui_8b26e7ce0057
tags: ["CSS theming", "WCAG contrast compliance", "focus-visible states", "CSS variables", "design system tokens", "discovery"]
timestamp: 2026-12-15T12:04:58.746867+00:00
source: agentmemory
session_id: local-3cf828b22615373462f8c92e4ef6c82b51c8f44179cebd556fbcb4f03b713ad7
importance: 7
confidence: 1
---
# Summary

The observation provides a technical specification for the "gold-on-black" CSS theme implementation. It identifies specific color tokens, mapping of overrides to existing selectors, and ensures accessibility compliance for the Carlton Crafted design page.

## Facts
- Brand gold accent: `--accent: #d4af37`
- Background colors: `--bg: #0b0b0b`, `--stage: #000000`, `--card: #141414`
- Text colors: `--ink: #e8c766`, `--muted: #a9965e`
- Selectors modified include `.cat-card`, `.design`, and various focus-visible states to replace blue browser defaults with gold outlines.
- No inline SVGs are present on the page; imagery is primarily PNG thumbnails.
- WCAG contrast ratios for the theme all pass AA standards.

## Concepts
- CSS theming
- WCAG contrast compliance
- focus-visible states
- CSS variables
- design system tokens

## Files
- `/alpha/sites/cc/designs/index.php`
- `designs-page-audit.md`
- `gold-on-black-overrides.css`
- `gold-theme.patch`

_Importance: 7 · Confidence: 1_
