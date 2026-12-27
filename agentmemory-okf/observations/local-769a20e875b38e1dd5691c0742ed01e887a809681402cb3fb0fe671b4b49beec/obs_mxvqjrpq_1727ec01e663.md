---
type: discovery
title: ClawHub macOS Disk Cleaner skill documentation extracted
description: Browser_exec retrieved page content about OpenClaw skill for macOS disk reclamation
resource: agentmemory://observation/obs_mxvqjrpq_1727ec01e663
tags: ["macOS disk cleanup", "ClawHub skills", "OpenClaw plugin", "Mole disk analysis tool", "discovery"]
timestamp: 2026-12-20T11:01:11.053307+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 5
confidence: 1
---
# Summary

Extracted page content from ClawHub detailing the macOS Disk Cleaner skill by @wusuiling-if. The skill provides safety-first disk analysis and cleanup recommendations for macOS using the Mole tool, with strict prohibitions against dangerous commands and requirements for explicit user confirmation before deletions. The documentation includes a decision tree, Mole pre-flight checks, and detailed cleanup workflow steps.

## Facts
- Skill name: macOS Disk Cleaner, author: @wusuiling-if, platform: ClawHub / OpenClaw desktop app
- Version 1.0.0, updated May 11, 2026, License: MIT-0
- Purpose: Analyze and reclaim macOS disk space with intelligent cleanup recommendations
- Primary analysis tool: Mole (install via brew install tw93/tap/mole)
- Core safety principle: analyze thoroughly, present findings, require explicit user confirmation before any deletions
- Absolute prohibitions include no docker prune commands (except docker builder prune), no rm -rf without confirmation, no skipping analysis steps
- Workflow: Quick Diagnosis → Deep Analysis → Present Findings → User Confirms → Execute Cleanup → Verify Results
- Content extracted via JavaScript from document.body.innerText on ClawHub skill page

## Concepts
- macOS disk cleanup
- ClawHub skills
- OpenClaw plugin
- Mole disk analysis tool

## Files
- `browser_exec output (ClawHub webpage)`

_Importance: 5 · Confidence: 1_
