---
type: discovery
title: Discover skill: cad-pattern-classifier
description: Skill definition for batch DXF classification
resource: agentmemory://observation/obs_mxnqwnr6_4ca5cd788180
tags: ["CAD pattern classification", "DXF file analysis", "vector geometry digestion", "batch processing", "ezdxf", "discovery"]
timestamp: 2026-12-14T20:49:03.042430+00:00
source: agentmemory
session_id: local-17bdf9571951568db63bc2a595911ec14ce14bf6457790099b6f0cc3c47d1620
importance: 4
confidence: 1
---
# Summary

The agent retrieved the definition for the 'cad-pattern-classifier' skill. This skill provides automated categorization of vector DXF files by analyzing geometric properties and metadata.

## Facts
- The skill 'cad-pattern-classifier' is used to classify DXF drawings in batch via digests and previews.
- It uses 'ezdxf' to analyze entity type counts, closed/open ratios, extents, layers, and block explosions.
- Outputs include <base>_digest.json and <base>_verdict.json.
- The tool can integrate with 'dxf-colorize' for visual previews.
- Workflow involves file discovery, local digestion, classification (rule-based or LLM), and summarization.

## Concepts
- CAD pattern classification
- DXF file analysis
- vector geometry digestion
- batch processing
- ezdxf

## Files
- `software-development/cad-pattern-classifier/SKILL.md`

_Importance: 4 · Confidence: 1_
