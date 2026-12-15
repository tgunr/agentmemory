---
type: discovery
title: New Skill Created: cad-pattern-classifier
description: Skill definition for batch DXF classification and digestion
resource: agentmemory://observation/obs_muldvmee_ded64af8a28b
tags: ["DXF classification", "vector pattern recognition", "ezdxf geometry digestion", "batch processing", "CAD metadata extraction", "discovery"]
timestamp: 2026-09-28T15:09:40.259089+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

A new skill 'cad-pattern-classifier' has been registered. It is designed to automate the analysis of vector DXF files by extracting geometric features and providing classification verdicts and visual previews.

## Facts
- Skill name: cad-pattern-classifier
- Purpose: Classify DXF drawings by type (artwork, mechanical, toolpath, etc.) using geometry digests.
- Key workflow: Discover files -> Digest with ezdxf -> Classify -> Render previews via dxf-colorize.
- Outputs: Generates <base>_digest.json and <base>_verdict.json.
- Invariant: Never overwrite source files; all outputs are adjacent or in --outdir.

## Concepts
- DXF classification
- vector pattern recognition
- ezdxf geometry digestion
- batch processing
- CAD metadata extraction

_Importance: 5 · Confidence: 1_
