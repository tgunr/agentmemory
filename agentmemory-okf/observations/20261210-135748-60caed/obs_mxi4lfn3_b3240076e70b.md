---
type: FileRead
title: SVG cut screening skill loaded for CNC/laser work
description: skill_view of svg-cut-screen v1.0.0 with detailed screening workflow guidance
resource: agentmemory://observation/obs_mxi4lfn3_b3240076e70b
tags: ["SVG screening", "CNC/laser cutting", "svgelements", "Shapely", "path data validation", "geometric closure detection", "adaptive flattening", "XML entity declarations", "fileread"]
timestamp: 2026-12-10T22:25:36.879808+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 3
confidence: 1
---
# Summary

The svg-cut-screen skill was loaded to guide screening of SVG artwork for CNC or laser cutting. It specifies strict validation of path data, transformed geometry, curve flattening, raw-XML hazards, raster peer matching, and manifest fingerprint refresh rules, while requiring that sources remain unmodified and that clearance not be certified before final panel dimensions are known.

## Facts
- skill_view returned the svg-cut-screen skill, version 1.0.0, author Hermes Agent, MIT license, at cnc-cam/svg-cut-screen/SKILL.md; purpose is screening SVG and raster artwork for CNC or laser issues without modifying sources.
- Related skills: dxf-vector-files and vectric-cam; tags: svg, cnc, laser, screening.
- Path validation: svgelements can silently discard malformed trailing text even with on_error='raise'; conservatively mark unsupported compact arc syntax unverified rather than claiming a defect.
- Geometry parsing: use svgelements.SVG.parse(..., reify=True, on_error='raise'); turn shapes into Path, split subpaths on Move, recognize a Close segment or exactly coincident endpoints; endpoint closure without Z is geometrically closed but must be distinguished; test nested translate/scale against independently calculated bounds.
- Curves: adaptive flattening with reported approximation limits; check individual closed contours with Shapely; distinguish open/invalid from incomplete/unsupported; viewport rectangles are not cut borders; a largest closed contour strictly containing others is only a border candidate, not proof of cut intent or pocket polarity; never certify 1/8-inch clearance before final physical panel dimensions are known.
- Raw XML inspection: embedded images, references, clipping, masks, visibility, and unsupported content are red/unverified even when a parser returns apparent vectors; a standard SVG DOCTYPE alone does not imply a geometry error; reject entity declarations before parsing.
- Raster peer matching: exact same-directory, case-sensitive stem against actual SVG/DXF files; preserve unique peer keys; peers are not passed or visually equivalent; flag zero or multiple matches.
- Manifest handling: match and fingerprint entries using exact category-relative source filenames including extension; a manifest may refresh during an audit, so re-enumerate and verify every key and SHA256 immediately before merging, and rerun affected screening if changed instead of forcing an old expected count; save only scratch artifacts and never modify sources.

## Concepts
- SVG screening
- CNC/laser cutting
- svgelements
- Shapely
- path data validation
- geometric closure detection
- adaptive flattening
- XML entity declarations
- manifest hashing SHA256
- raster peer matching
- clipping and masks
- viewport versus cut border

## Files
- `/Users/davec/.hermes/skills/cnc-cam/svg-cut-screen/SKILL.md`
- `cnc-cam/svg-cut-screen/SKILL.md`

_Importance: 3 · Confidence: 1_
