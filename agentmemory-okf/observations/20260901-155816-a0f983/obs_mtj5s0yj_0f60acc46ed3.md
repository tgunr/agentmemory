---
type: FileRead
title: Read okf_to_agentmemory.py lines 40-75
description: Inspect constants and frontmatter parsing in OKF-to-agentmemory importer
resource: agentmemory://observation/obs_mtj5s0yj_0f60acc46ed3
tags: ["frontmatter parsing", "secret resolution", "OKF import", "fileread"]
timestamp: 2026-09-01T21:07:40.887065+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 2
confidence: 1
---
# Summary

The sed command displayed lines 40-75 of ~/.hermes/scripts/okf_to_agentmemory.py, revealing default paths/URL and two helper functions. load_secret implements a multi-source secret resolution that prefers the last .env entry to support placeholder-then-real configurations. parse_frontmatter extracts YAML-like frontmatter metadata and body from OKF documents.

## Facts
- DEFAULT_BUNDLE points to ~/data/consolidated-okf/bundle
- DEFAULT_STATE points to ~/data/consolidated-okf/indexed.json
- DEFAULT_URL is http://localhost:3111
- load_secret prefers explicit arg, then reads ~/.agentmemory/.env taking the LAST AGENTMEMORY_SECRET= line (handles placeholder-then-real pattern), then falls back to AGENTMEMORY_SECRET env var
- parse_frontmatter returns (meta dict, body) for text starting with ---; splits on first colon, strips quotes from values

## Concepts
- frontmatter parsing
- secret resolution
- OKF import

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 2 · Confidence: 1_
