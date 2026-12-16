---
type: Search
title: Researching CLAUDE.md leaked conventions and patterns
description: Investigating best practices and security risks of agent instruction files
resource: agentmemory://observation/obs_mue97cyo_0db129e023c8
tags: ["CLAUDE.md", "AI agent instructions", "operational intelligence", "supply chain risk", "CI/CD security checks", "search"]
timestamp: 2026-09-23T15:24:26.588641+00:00
source: agentmemory
session_id: 20260923_102340_aa4d87
importance: 5
confidence: 1
---
# Summary

The user searched for information regarding the significance of CLAUDE.md files following a leak in an Apple application. The results highlight how these files serve as critical context for AI agents but pose supply chain and information disclosure risks if accidentally shipped to production.

## Facts
- CLAUDE.md files function as per-repo instruction files for Claude Code to learn project conventions, architecture rules, and review checklists.
- A leak in Apple Support app v5.13 revealed internal CLAUDE.md files which contain operational intelligence, strategic priorities, and team conventions.
- Security risks include exposure of internal naming conventions, bug bounty exclusions (e.g., "never touch authentication module"), and developer-written instructions.
- Mitigation strategies include using specific directories like .ai-instructions/ or .claude/ and implementing CI grep checks for agent-specific files before signing packages.

## Concepts
- CLAUDE.md
- AI agent instructions
- operational intelligence
- supply chain risk
- CI/CD security checks

_Importance: 5 · Confidence: 1_
