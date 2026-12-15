---
type: file_edit
title: Update model selection routing documentation
description: Adding guidance on provider stability and endpoint routing
resource: agentmemory://observation/obs_mxnnbpbf_3d5c3b7bdcad
tags: ["model selection routing", "provider resolution", "endpoint routing", "file_edit"]
timestamp: 2026-12-14T19:08:46.443872+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 5
confidence: 1
---
# Summary

The documentation for model selection routing was updated to warn against relying on unstable provider IDs. It emphasizes using base_url for routing to prevent silent matching failures during configuration changes.

## Facts
- Provider IDs are unstable labels (e.g., changing from 'kilocode' to 'custom:kilocode').
- Routing should prioritize resolving providers by their endpoint host (base_url) rather than name.
- Provider name should only be treated as a hint for resolution.
- Identified issue where pick_model() returning models[0] renders the rest of the list ineffective.

## Concepts
- model selection routing
- provider resolution
- endpoint routing

_Importance: 5 · Confidence: 1_
