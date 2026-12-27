---
type: CommandRun
title: trimesh mesh_plane cross-section script fails with origin shape error
description: python3 terminal command computing z cross-sections of standoff_bottom.stl
resource: agentmemory://observation/obs_mtadoi94_058aae2a8f07
tags: ["trimesh.intersections.mesh_plane", "STL mesh cross-section", "Python trimesh API argument shape", "commandrun"]
timestamp: 2026-08-26T17:38:58.021748+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A Python script attempted to slice an STL mesh into 20 horizontal cross-sections using trimesh.intersections.mesh_plane, but every invocation failed because the plane origin argument was a scalar (-z) rather than a length-3 point. The command completed with exit code 0 and only printed errors, so no cross-section radii were computed. The fix is to pass origin as np.array([0,0,z]) with normal np.array([0,0,1]).

## Facts
- Loaded /Users/davec/.hermes/attachments/standoff_bottom.stl with trimesh.load_mesh
- Computed 20 z levels via linspace(0, m.bounds[1][2], 20); first 12 printed
- All 12 calls to trimesh.intersections.mesh_plane(m, np.array([0,0,1]), -z) raised "Plane origin and normal must be (3,)!"
- Exit code 0, no stderr; stdout captured the repeated errors only
- Cause: plane_origin passed as scalar -z instead of a (3,) point on the plane (e.g., np.array([0,0,z]))

## Concepts
- trimesh.intersections.mesh_plane
- STL mesh cross-section
- Python trimesh API argument shape

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`

_Importance: 4 · Confidence: 1_
