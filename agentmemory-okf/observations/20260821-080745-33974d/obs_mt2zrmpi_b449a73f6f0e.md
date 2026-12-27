---
type: CommandRun
title: Inventory of Hermes skills: bundled vs user-owned
description: Scanned /Users/davec/.hermes/skills for SKILL.md files and metadata
resource: agentmemory://observation/obs_mt2zrmpi_b449a73f6f0e
tags: ["skill inventory", "SKILL.md metadata", "curator-managed vs user-owned skills", "commandrun"]
timestamp: 2026-08-21T13:35:05.904417+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

A Python script inventoried all SKILL.md files under the Hermes skills directory to distinguish curator-managed/bundled skills from user-owned ones. It printed each skill's path, author field, and whether it contains references/, templates/, or scripts/ subdirectories. The output reveals a mix of Hermes-managed and third-party skills across multiple categories, though output was truncated after ~25 entries.

## Facts
- Command walked /Users/davec/.hermes/skills and parsed all SKILL.md files
- Each skill entry shows relative path, author, and presence of references/templates/scripts dirs
- Skills are organized under categories: apple, research, gaming, configuration, social-media, .archive
- Authors include Hermes Agent, Teknium, davec, gamedevCloudy, SHL0MS, Orchestra Research, Ben Barclay, and unknown
- Example: apple/xcode-agent-integration has author unknown, refs=True tmpl=True scripts=True
- Example: apple/popclip-extensions has author davec, refs=True tmpl=True scripts=False
- Output was truncated at head -60, so full inventory not captured

## Concepts
- skill inventory
- SKILL.md metadata
- curator-managed vs user-owned skills

## Files
- `/Users/davec/.hermes/skills`

_Importance: 5 · Confidence: 1_
