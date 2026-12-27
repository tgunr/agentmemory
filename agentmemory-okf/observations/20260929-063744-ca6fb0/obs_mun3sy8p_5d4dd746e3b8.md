---
type: discovery
title: View dxf-vector-files skill documentation
description: Skill for colorizing DXF drawings with ezdxf; detect DXF-as-image uploads
resource: agentmemory://observation/obs_mun3sy8p_5d4dd746e3b8
tags: ["DXF vector drawings", "ezdxf", "CAD colorization", "DXF-as-image detection", "llm-classification", "DXF de clasificación LLM", "discovery"]
timestamp: 2026-09-29T20:03:11.829406+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

The agent viewed the dxf-vector-files skill definition, which documents how to inspect, recolor, and transform DXF vector drawings using ezdxf. It includes a six-step workflow for non-destructive colorization, guidance on detecting DXF files disguised as images, and a pattern for LLM-based part classification using a compressed feature digest rather than raw DXF text.

## Facts
- Skill name: dxf-vector-files, version 1.0.0, author hermes-curator, license MIT
- Tags: dxf, ezdxf, cad, vector, colorize, preview
- Related skills: openscad-printable, openscad-cad
- DXF-as-image detection: uploads land in /Users/davec/.hermes/images/ under image extensions regardless of true file type; use file + head -c 2000 strings to identify
- Workflow: identify type, survey structure with ezdxf (entity counts, extents, colors), colorize per entity via e.rgb/rgb2int, preview via ezdxf.addons.drawing or flattened splines, verify round-trip on saved file, deliver colorized variants non-destructively
- LLM classification: reduce DXF to numeric feature digest locally, send one chat-completions call for strict JSON, never paste raw DXF text; flatten blocks via insert.explode() before computing features
- Reference document: references/llm-classification.md for full field list, prompt contract, router-metadata handling, and code pitfalls

## Concepts
- DXF vector drawings
- ezdxf
- CAD colorization
- DXF-as-image detection
- llm-classification
- DXF de clasificación LLM

## Files
- `references/llm-classification.md`

_Importance: 5 · Confidence: 1_
