---
type: FileRead
title: Read Designs Page Audit Spec
description: Analyzing the gold-on-black restyle requirements
resource: agentmemory://observation/obs_mxonhml5_e59fc00728b2
tags: ["raster image recoloring", "gold-on-black theme", "CSS variables", "IntersectionObserver", "monochrome preview logic", "fileread"]
timestamp: 2026-12-15T12:01:09.017140+00:00
source: agentmemory
session_id: local-20ba62804c6a97c0e92dba227197edb88747b27537c6cf690809421c65123e5f
importance: 7
confidence: 1
---
# Summary

The audit document identifies that while the site chrome is themed, the landing page category cards remain white/raster-based. It highlights technical limitations in the current JavaScript preview logic, specifically regarding non-monochrome images and incorrect color mapping for images with dark surrounds.

## Facts
- The landing page at /designs/ uses server-rendered raster PNGs for category cards, not SVGs or Canvas.
- The current visual defect is that the landing page cards show white panels instead of the gold-on-black theme.
- Category pages already default to a gold canvas preview for 206/227 designs, but logic fails on non-monochrome or complex backgrounds.
- Current recoloring logic (darkness to gold mapping) causes inversion errors on thumbnails with dark corners/surrounds.
- The site uses CSS variables for the gold theme: --bg:#0b0b0b; --card:#141414; --ink:#e8c766; --muted:#a9965e; --accent:#d4af37; --stage:#000000.
- All 227 thumbnails are opaque PNGs; currentColor and CSS filters like brightness(0) are ineffective for these assets.

## Concepts
- raster image recoloring
- gold-on-black theme
- CSS variables
- IntersectionObserver
- monochrome preview logic

## Files
- `designs-page-audit.md`

_Importance: 7 · Confidence: 1_
