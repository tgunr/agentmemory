---
type: FileRead
title: Category taxonomy design artifact for CNC & laser design assets
description: Read /tmp/tax_view.md — taxonomy v0.1 with 5 orthogonal axes and normalization rules
resource: agentmemory://observation/obs_muqma8g4_9c2ddabf40b7
tags: ["category taxonomy", "CNC/laser design assets", "orthogonal axes", "tag normalization", "user overrides and deletions", "sidecar JSON data contract", "fileread"]
timestamp: 2026-10-02T07:03:49.825624+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 7
confidence: 1
---
# Summary

The file is a design artifact defining taxonomy v0.1 for CNC/laser design assets, establishing five orthogonal axes with stable UPPER_SNAKE_CASE keys and title-case labels. It documents normalization rules, missing/ambiguous handling, and a JSON sidecar data contract for child tasks implementing editable tags and similar-file feedback. No classifier pipeline exists yet.

## Facts
- File defines a category taxonomy for CNC/laser design assets on feature/classification branch, consumed by tasks t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)
- 5 orthogonal axes: process (primary), geometry_kind, material_family, machine_context, output_intent; each tag is (axis, value)
- process values: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- geometry_kind values: CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, FITTING_PAIR
- material_family values: WOOD_SOFT, WOOD_HARD, ACRYLIC, POLYCARB, ALUMINUM, STEEL, COMPOSITE_PANEL, PAPER_CARD, UNKNOWN
- machine_context values: LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, UV_FLATS
- output_intent values: PRODUCTION, PROTOTYPE, TEMPLATE, DECORATIVE, FUNCTIONAL
- Normalization: UPPER_SNAKE_CASE keys (stable), title-case labels (may change); ambiguous files may emit two process tags; below threshold 0.25 (app.py) suppresses derived process and other axes; empty classification is {} not UNCATEGORIZED
- Data contract specifies per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Material unspecified is UNKNOWN (not inferred from filename); user-added unvetted tags live in user_tags with user_added=unvetted

## Concepts
- category taxonomy
- CNC/laser design assets
- orthogonal axes
- tag normalization
- user overrides and deletions
- sidecar JSON data contract

## Files
- `/tmp/tax_view.md`

_Importance: 7 · Confidence: 1_
