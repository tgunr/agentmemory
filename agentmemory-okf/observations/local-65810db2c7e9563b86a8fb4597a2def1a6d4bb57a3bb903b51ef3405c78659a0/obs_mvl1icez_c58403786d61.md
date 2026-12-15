---
type: discovery
title: TypeSafe AI Jev 1.14.0 Release Details
description: Web search for TypeSafe AI blog posts from October 2026
resource: agentmemory://observation/obs_mvl1icez_c58403786d61
tags: ["multimodality", "bounding box type", "danger zone flags", "System One Models", "composable images", "discovery"]
timestamp: 2026-10-23T14:03:07.733895+00:00
source: agentmemory
session_id: local-65810db2c7e9563b86a8fb4597a2def1a6d4bb57a3bb903b51ef3405c78659a0
importance: 7
confidence: 1
---
# Summary

The search identified a recent blog post regarding the Jev 1.14.0 release. The update introduces experimental multimodal capabilities and a new 'box' type, accessible via specific API headers for non-production/dreamer use cases.

## Facts
- Jev version 1.14.0 released with experimental "danger zone" features.
- New experimental features require the header `TypeSafe-Danger-Zone-Images: true`.
- Multimodality (composable images) is supported via find-and-replace in `assets` within the JSON interface (`state`, `instructions`, or `criteria`).
- New primitive type `box` introduced for returning single bounding boxes.
- Jev 1.14.0 is required for the `box` type.
- Case study shows Jack & Jill replaced Gemini 3.1 Flash Lite with Jev for candidate matching.

## Concepts
- multimodality
- bounding box type
- danger zone flags
- System One Models
- composable images

## Files
- `https://typesafe.ai/blog/jev-1-14?full=1`

_Importance: 7 · Confidence: 1_
