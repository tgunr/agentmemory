---
type: file_edit
title: Patched hermes-workspace-context skill documentation on project-context injection
description: skill_manage patch to SKILL.md updating Hermes project-context mechanics
resource: agentmemory://observation/obs_mtk2up4o_a6300f4ccf08
tags: ["Hermes project-context injection", "AGENTS.md directory chain resolution", "skill patch documentation", "file_edit"]
timestamp: 2026-09-02T12:33:32.853581+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the hermes-workspace-context skill's SKILL.md to correct and expand the project-context injection documentation. Key changes: AGENTS.md resolution is a git-root-to-cwd directory chain (not cwd-only), AGENTS.override.md takes priority per directory, an install-tree fallback skip was documented (#64590), and a reference file was added for cwd resolution semantics. This matters because it defines exactly how Hermes discovers and injects project rules into the system prompt.

## Facts
- Patched skill 'hermes-workspace-context' SKILL.md with 1 replacement; success returned.
- Updated docs clarify .hermes.md/HERMES.md walks up to git root via _load_hermes_md.
- AGENTS.md/agents.md is now a directory CHAIN from git root DOWN to cwd (_agents_md_directory_chain), per-directory priority AGENTS.override.md > AGENTS.md > agents.md, with dedup of identical content.
- Install-tree fallback skip (#64590): if cwd resolution fell back into ~/.hermes/hermes-agent, project-context discovery is skipped unless allow_install_tree_fallback=True.
- AGENTS.override.md is the sanctioned untracked/gitignored way to add personal rules without editing a tracked AGENTS.md.
- Reference document: references/agents-md-resolution-source.md covers _launch_configured_cwd fallback chain and cwd-placeholder semantics.

## Concepts
- Hermes project-context injection
- AGENTS.md directory chain resolution
- skill patch documentation

## Files
- `skills/hermes-workspace-context/SKILL.md`
- `references/agents-md-resolution-source.md`

_Importance: 5 · Confidence: 1_
