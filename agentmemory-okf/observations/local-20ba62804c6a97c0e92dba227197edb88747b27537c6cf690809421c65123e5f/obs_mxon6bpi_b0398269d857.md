---
type: CommandRun
title: Analyze pixel statistics for background risk
description: Running diagnostic script on audit JSON data
resource: agentmemory://observation/obs_mxon6bpi_b0398269d857
tags: ["luminance analysis", "color risk assessment", "automated visual audit", "pixel statistics", "commandrun"]
timestamp: 2026-12-15T11:52:21.702170+00:00
source: agentmemory
session_id: local-20ba62804c6a97c0e92dba227197edb88747b27537c6cf690809421c65123e5f
importance: 5
confidence: 1
---
# Summary

Executed a Python script to categorize image assets based on their color luminance and corner brightness. This identifies which assets might fail visual quality checks when mapped to specific background color schemes (e.g., gold backgrounds).

## Facts
- Analyzed `audit/pixel_stats.json` and `audit/inventory_raw.json`
- Identified 129 images with 'A light-bg ok' status
- Identified 69 images with 'D dark-corners>=2' risk (potential gold inversion issues)
- Identified 21 images with 'C colored-fallback' risk
- Identified 6 images with 'L light-gray/offwhite dominant' risk
- Identified 2 images with 'D1 one dark corner' risk

## Concepts
- luminance analysis
- color risk assessment
- automated visual audit
- pixel statistics

## Files
- `audit/pixel_stats.json`
- `audit/inventory_raw.json`

_Importance: 5 · Confidence: 1_
