---
type: Observation
title: Python script for ground quality metric measurement
description: Analyzing design thumbnails to distinguish photo-based textures from line artwork
resource: agentmemory://observation/obs_mxorpcuy_82def8ba92fb
tags: ["luminance flatness", "image metrics", "discriminator", "ground quality", "observation"]
timestamp: 2026-12-15T13:59:08.122971+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 5
confidence: 1
---
# Summary

The user provided a Python script designed to audit design thumbnails. The script measures luminance flatness and distribution to identify if a design has a separable "ground" (background) or is a full-bleed texture/photo.

## Facts
- The script calculates "flatness" metrics based on luminance neighborhood spread.
- It uses a 'goldmap' module to identify ground candidates in the luminance profile.
- Goal is to find a discriminator to separate full-bleed photo/texture sources from real line artwork.
- Metrics include flat_frac, band_flat, best_flat_band, and unique_lum.
- Input: CSV from /Users/davec/.hermes/kanban/workspaces/t_5d16d3de/deliverables/acceptance.csv
- Output: JSON to /Users/davec/.hermes/kanban/workspaces/t_49098b7d/work/metrics.json

## Concepts
- luminance flatness
- image metrics
- discriminator
- ground quality

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/deliverables/acceptance.csv`
- `/Users/davec/.hermes/kanban/workspaces/t_49098b7d/work/metrics.json`
- `/Users/davec/.hermes/kanban/workspaces/t_db00fc3f/audit/thumbs`

_Importance: 5 · Confidence: 1_
