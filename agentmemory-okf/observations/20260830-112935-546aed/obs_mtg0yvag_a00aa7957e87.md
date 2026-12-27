---
type: WebFetch
title: Basic Memory knowledge format and wikilink graph structure
description: Documentation on how Basic Memory stores knowledge as markdown with wikilinks and relations
resource: agentmemory://observation/obs_mtg0yvag_a00aa7957e87
tags: ["wikilinks", "knowledge graph", "markdown frontmatter", "permalinks", "Basic Memory", "webfetch"]
timestamp: 2026-08-30T16:29:43.523505+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

Web search returned Basic Memory's official documentation on its knowledge format. Notes are plain markdown with YAML frontmatter and wikilink connections that form a traversable knowledge graph. Permalinks provide stable identifiers and relations can reference not-yet-created notes.

## Facts
- Basic Memory stores knowledge as plain markdown files with YAML frontmatter (title, type, tags, permalink, created)
- Wikilinks [[Note Name]] create connections between notes; relations can be typed (implements, inspired_by, blocks, part_of, contrasts_with)
- Permalinks are stable identifiers derived from file path and stay unchanged when files are renamed or moved
- Relations can link to notes that do not exist yet; connections form when those notes are created later
- Wikilinks resolve by exact identity in order: permalink, title, then file path
- build_context traverses the knowledge graph following connections across notes

## Concepts
- wikilinks
- knowledge graph
- markdown frontmatter
- permalinks
- Basic Memory

## Files
- `https://docs.basicmemory.com/concepts/knowledge-format`

_Importance: 5 · Confidence: 1_
