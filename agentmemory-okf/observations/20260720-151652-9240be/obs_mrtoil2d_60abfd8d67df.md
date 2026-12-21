---
type: FileRead
title: Read memory consolidation prompt definitions
description: /Volumes/AI/agentmemory/src/prompts/consolidation.ts
resource: agentmemory://observation/obs_mrtoil2d_60abfd8d67df
tags: ["memory consolidation", "semantic merge prompt", "procedural extraction", "episodic memories", "prompt engineering", "fileread"]
timestamp: 2026-07-20T20:30:30.172069+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Read the consolidation.ts file containing two LLM prompt templates: SEMANTIC_MERGE_SYSTEM for distilling episodic memories into stable facts with confidence scores, and PROCEDURAL_EXTRACTION_SYSTEM for deriving reusable workflows from repeated patterns. These prompts define the core memory consolidation logic for the agent memory system.

## Facts
- File defines SEMANTIC_MERGE_SYSTEM prompt for extracting stable facts from overlapping episodic memories using XML output format
- File defines PROCEDURAL_EXTRACTION_SYSTEM prompt for extracting reusable procedures from recurring patterns seen 2+ times
- buildSemanticMergePrompt(episodes) takes an array of {title, narrative, concepts} and builds a consolidation prompt
- buildProceduralExtractionPrompt(patterns) takes an array of {content, frequency} and builds a procedure extraction prompt
- Semantic merge rules: extract facts appearing in 2+ episodes, confidence reflects support across episodes, skip ephemeral details like error messages
- Procedural extraction rules: only extract procedures observed 2+ times, steps must be concrete/actionable, trigger must be specific
- File is 48 lines, 1838 bytes, not truncated or binary

## Concepts
- memory consolidation
- semantic merge prompt
- procedural extraction
- episodic memories
- prompt engineering

## Files
- `/Volumes/AI/agentmemory/src/prompts/consolidation.ts`

_Importance: 5 · Confidence: 1_
