---
type: discovery
title: Inspect Grok conversation markdown bundle
description: Analyzing file count and metadata structure in consolidated-okf bundle
resource: agentmemory://observation/obs_mtk1gxkg_c895c9eb6877
tags: ["YAML frontmatter", "markdown data bundle", "grok conversation schema", "discovery"]
timestamp: 2026-09-02T11:54:50.986598+00:00
source: agentmemory
session_id: 20260902_065339_cb61ba
importance: 3
confidence: 1
---
# Summary

The agent inspected the contents of the ~/data/consolidated-okf/bundle/ directory to understand the data format. This confirms the existence of 121 Grok conversation files and provides the schema for their metadata and content structure.

## Facts
- There are 121 markdown files matching the pattern grok__*.md in the bundle directory.
- Files use YAML frontmatter containing type, title, description, resource, tags, timestamp, session_id, and source.
- The resource URI scheme follows the pattern grok://conversation/{uuid}.

## Concepts
- YAML frontmatter
- markdown data bundle
- grok conversation schema

## Files
- `~/data/consolidated-okf/bundle/grok__*.md`

_Importance: 3 · Confidence: 1_
