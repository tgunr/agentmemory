---
type: file_edit
title: Rename Hermes project to hermes-agent in projects.yaml
description: /Users/davec/.hermes/profiles/ai/projects.yaml
resource: agentmemory://observation/obs_mt9xedrt_31b13daf6982
tags: ["YAML project configuration", "hermes-agent", "profile metadata", "file_edit"]
timestamp: 2026-08-26T10:03:11.798227+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 5
confidence: 1
---
# Summary

A patch replaced the "Hermes" project entry in projects.yaml with a "hermes-agent" entry, correcting paths, adding target repos and a modifications tag, and appending a rename note. This updates project metadata to reflect that the source checkout lives in ~/.hermes/hermes-agent (tg-main) while the development sandbox is intentionally kept outside the git repositories.

## Facts
- Project renamed from "Hermes" to "hermes-agent"
- Description updated: source checkout at ~/.hermes/hermes-agent on git branch tg-main; sandbox workspace at /Volumes/AI/ai/workspace/hermes-agent kept outside repos
- Path changed from /Users/davec/.hermes to /Volumes/AI/ai/workspace/hermes-agent
- Added tag "modifications"; added target_repos: /Users/davec/.hermes/hermes-agent and /Users/davec/.hermes
- Added note at 2026-08-26 10:02 UTC documenting the rename and correcting a previous non-existent path reference
- updated field changed to 2026-08-26T10:02:19Z; patch succeeded with lint status ok

## Concepts
- YAML project configuration
- hermes-agent
- profile metadata

## Files
- `/Users/davec/.hermes/profiles/ai/projects.yaml`

_Importance: 5 · Confidence: 1_
