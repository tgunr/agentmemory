---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design doc (commit 2f735fc)
description: 5-axis CNC/laser design-file taxonomy specification
resource: agentmemory://observation/obs_mupvur4t_1d7990f991a6
tags: ["taxonomy design", "CNC/laser design files", "orthogonal axes", "user feedback loop", "derived vs user tags precedence", "fileread"]
timestamp: 2026-10-01T18:43:57.531070+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 8
confidence: 1
---
# Summary

The committed CATEGORY_TAXONOMY.md specifies a 5-axis taxonomy for CNC/laser design files with orthogonal axes, normalization rules, missing/ambiguous handling, a per-file JSON sidecar data contract, and precedence rules favoring user-confirmed tags over derived tags. The document was read via git show at commit 2f735fc; git status and diff stat output was truncated in the observation.

## Facts
- Taxonomy defines 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- process values: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- geometry_kind values: CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, FITTING_PAIR
- material_family values: WOOD_SOFT, WOOD_HARD, ACRYLIC, POLYCARB, ALUMINUM, STEEL, COMPOSITE_PANEL, PAPER_CARD, UNKNOWN
- machine_context values: LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, UV_FLATS
- output_intent values: PRODUCTION, PROTOTYPE, TEMPLATE, DECORATIVE, FUNCTIONAL
- Normalization: UPPER_SNAKE_CASE keys (stable), title-case labels (may change); axis separated from value
- Score below threshold (default 0.25 in app.py) → no derived process; other axes also suppressed
- Ambiguous file may emit two process tags; user confirmation selects primary (user_confirmed); deleted axis persisted (user_deleted) to suppress on future similar scans
- No format recognized by scanner → no category tags ({}); taxonomy applied only after format detection
- Empty classification is {} not synthetic UNCATEGORIZED; UI treats empty as "needs user input"
- User-added unvetted tags → user_added=unvetted; live only in user_tags
- Material unspecified → UNKNOWN (not inferred from filename)
- Per-file JSON sidecar contract: derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Precedence: per-axis user_tags with confirmed_by: user always wins over derived_tags

## Concepts
- taxonomy design
- CNC/laser design files
- orthogonal axes
- user feedback loop
- derived vs user tags precedence

## Files
- `CATEGORY_TAXONOMY.md`

_Importance: 8 · Confidence: 1_
