---
type: CommandRun
title: Point-cloud penetration sweep over z offsets
description: NumPy analysis shifting a sampled obj2 point set along z and querying an outer shape
resource: agentmemory://observation/obs_mwjea3qt_efbe9037e748
tags: ["point cloud penetration analysis", "signed distance field", "nearest-neighbor query", "NumPy array offset sweep", "commandrun"]
timestamp: 2026-11-16T15:04:48.239285+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 4
confidence: 1
---
# Summary

The sweep checked how a 1172-point subset of obj2 penetrates an outer shape as it is translated along z by -40 to +40. Penetration is nonzero throughout and peaks near +20, while minimum gap stays near zero, suggesting persistent contact/overlap that likely needs geometry or offset inspection.

## Facts
- Sampled 1172 points from inner_v[::10] as Pt2.
- For dz in np.arange(-40, 40.1, 2.0), shifted Pt2 by dz in z and queried outer, recording nearest distance D and signed distance S.
- Penetrating count used condition S < 0 and D < 2.0; counts range from 14 at dz=-40 to 542 at dz=+20, with 352 at dz=0 and many slices above 300.
- Minimum gap is essentially zero across the sweep (0.000 to 0.002), indicating contact or near contact in every offset.
- Max penalty is mostly near 1.9-2.0; notable lower values are 0.36 at dz=-40, 0.73 at dz=-16, 1.09 at dz=+8, and 1.25 at dz=+32.

## Concepts
- point cloud penetration analysis
- signed distance field
- nearest-neighbor query
- NumPy array offset sweep

_Importance: 4 · Confidence: 1_
