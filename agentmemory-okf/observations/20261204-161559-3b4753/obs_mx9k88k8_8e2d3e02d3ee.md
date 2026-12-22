---
type: Observation
title: Patched dxf-vector-files geometry screening guidance
description: Skill patch updated DXF vector topology, validity, audit, and manufacturing verification guidance.
resource: agentmemory://observation/obs_mx9k88k8_8e2d3e02d3ee
tags: ["DXF vector geometry screening", "numerical tolerance and epsilon handling", "polygonization and topology review", "Shapely validity checks", "ezdxf audit metadata warnings", "CNC/laser manufacturing verification", "observation"]
timestamp: 2026-12-04T22:33:19.448068+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 7
confidence: 1
---
# Summary

A skill_manage patch successfully updated the dxf-vector-files skill with stricter guidance for screening assembled DXF linework, separating ring validity from numerical area, handling ezdxf audit proxy-object warnings narrowly, and avoiding treating unknown finished size as automatic failure. This refines verification behavior before publishing and manufacturing checks.

## Facts
- skill_manage patched skill "dxf-vector-files" successfully with operations_applied 1; the patch replaced the old linework-screening text.
- New guidance: screen assembled linework, not each entity's closed flag; flatten with an explicit drawing-relative tolerance and normalize only numerical noise in the in-memory approximation using flat = 1e-5 * bbox_diagonal and eps = min(64 * ulp(max(abs(XY_bounds), bbox_diagonal)), 1e-6 * flat).
- Removal/joining rules: remove consecutive samples within eps; join endpoints within eps using existing coordinates and pairwise-bounded clusters, never transitive chains; flag ambiguous clusters or a 64-ULP threshold exceeding the cap as unverified; keep gaps larger than eps open; track removals and adjustments and never alter the source.
- After flattening, polygonize the resulting linework and retain real self-intersections, dangles, overlaps, unsupported entities, nesting, and non-planar/width geometry as review concerns.
- Separate ring validity from numerical area: Shapely explain_validity can report Valid Geometry for a very small valid polygon, so do not label it invalid merely because area is below a numerical threshold; count a fully sub-epsilon speck separately and describe a valid long hairline with numerically negligible area as an uncertain degeneracy; do not suppress actual invalid or self-intersecting rings.
- Keep unrelated metadata audit warnings distinct: after screening, ezdxf.audit() may flag only code-12 ACAD_PROXY_OBJECT entries in ACAD_VISUALSTYLE, a display-style dictionary; record these narrowly identified fixes as metadata warnings rather than cutting defects, preserve every other audit error or proposed fix as unverified, and do not use audit in-memory repairs for the geometry screen.
- Do not make unknown finished size a universal red flag: no_issue_detected means only that the approximate topology screen found no issue, not that CNC or laser manufacture is certified; check final scale, tool/kerf, material, and toolpaths separately, re-enumerate the live manifest, and verify every source key and hash immediately before publishing.

## Concepts
- DXF vector geometry screening
- numerical tolerance and epsilon handling
- polygonization and topology review
- Shapely validity checks
- ezdxf audit metadata warnings
- CNC/laser manufacturing verification

_Importance: 7 · Confidence: 1_
