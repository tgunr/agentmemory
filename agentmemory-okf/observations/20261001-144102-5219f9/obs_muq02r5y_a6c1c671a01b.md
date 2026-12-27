---
type: FileRead
title: CNC/laser category taxonomy design artifact
description: Read CATEGORY_TAXONOMY.md on feature/classification
resource: agentmemory://observation/obs_muq02r5y_a6c1c671a01b
tags: ["CNC/laser asset taxonomy", "orthogonal classification axes", "JSON sidecar metadata", "classifier confidence threshold", "user overrides and deletions", "similar-file feedback", "fileread"]
timestamp: 2026-10-01T20:42:09.278759+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 7
confidence: 1
---
# Summary

The read documents an unbuilt taxonomy design for classifying CNC and laser fabrication assets using five independent axes and a JSON sidecar data contract for editable tags, overrides, deletions, and future similar-file feedback. It is important because downstream child tasks depend on its normalization rules and schema.

## Facts
- The file is a design artifact for a CNC and laser asset category taxonomy with no classifier pipeline yet; it was added on feature/classification and feeds child tasks t_5dcb6595 for editable tags and persistence and t_f8d7ce26 for similar-file feedback influence.
- Design principle: a CNC/laser design file is a fabrication plan, not a photo; the taxonomy has 5 orthogonal axes and any tag is an axis-value pair, so a user can override one axis without touching the rest and feedback compares changed axes only.
- The 5 axes are process (primary), geometry_kind, material_family (advisory), machine_context (advisory), and output_intent.
- process values are PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, and STENCIL.
- geometry_kind values are CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, and FITTING_PAIR.
- material_family values are WOOD_SOFT, WOOD_HARD, ACRYLIC, POLYCARB, ALUMINUM, STEEL, COMPOSITE_PANEL, PAPER_CARD, and UNKNOWN.
- machine_context values are LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, and UV_FLATS; output_intent values are PRODUCTION, PROTOTYPE, TEMPLATE, DECORATIVE, and FUNCTIONAL.
- Normalization: keys are UPPER_SNAKE_CASE and stable while labels are title-case and may change; axis is separated from value.
- An ambiguous file may emit two process tags; user confirmation selects the primary with user_confirmed and the deleted axis is persisted as user_deleted so future similar-file scans suppress it.
- Missing format produces empty category tags and lists the file by the scanner; missing process below threshold also produces empty tags.
- Conflicting scores such as PROFILE_CUT 0.42 versus ENGRAVE 0.41 are both emitted and the edit picks a primary and deletes the other; unspecified material becomes UNKNOWN rather than being inferred from the filename.
- A score below the default threshold of 0.25 in app.py suppresses derived process and other axes; empty classification is empty object rather than synthetic UNCATEGORIZED, and the UI treats empty as needs user input.
- User-added unvetted tags are marked user_added=unvetted until promoted and live only in user_tags.
- Data contract: a per-file JSON sidecar alongside .xmp or .imgtagplus.json includes file_hash as sha256, filename, derived_tags with axis key label confidence or null, user_tags with confirmed_by user and set_at_utc, user_deletions list, user_overrides old/new/reason, and feedback_for_future_scans.similar_file_hash_pattern; the source content is truncated after that field.
- Example data shows derived POCKET_MILL 0.78, INNER_POCKET 0.72, and COMPOSITE_PANEL 0.33 with machine_context and output_intent null; user tags PROFILE_CUT, INNER_POCKET, and FUNCTIONAL; deletions ENGRAVE and STENCIL; and a material override from ALUMINUM to COMPOSITE_PANEL with reason fixture, not part.

## Concepts
- CNC/laser asset taxonomy
- orthogonal classification axes
- JSON sidecar metadata
- classifier confidence threshold
- user overrides and deletions
- similar-file feedback

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 7 · Confidence: 1_
