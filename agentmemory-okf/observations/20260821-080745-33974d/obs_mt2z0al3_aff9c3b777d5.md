---
type: discovery
title: Git history: optimize skill added then removed; classify now owns /optimize
description: Skills repo at ~/.hermes/skills
resource: agentmemory://observation/obs_mt2z0al3_aff9c3b777d5
tags: ["skill lifecycle", "quick_commands exec", "model routing", "MCP classification", "YAML config editing", "discovery"]
timestamp: 2026-08-21T13:13:50.482961+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

The /optimize command's ownership moved from a standalone optimize skill into the classify skill. The standalone skill was deliberately removed so /optimize resolves through quick_commands exec like /route. Recent classify work guards model switches against unconfigured providers and warns against full YAML re-dumps when editing config.

## Facts
- optimize/ directory was tracked then removed in commit 1c18b85 ("remove redundant optimize skill so /optimize resolves via quick_commands exec (matching /route)")
- optimize skill originally added in 6252bf5 to surface /optimize combined routing+classification as slash command
- classify skill added /optimize in b1810fd ("combined model routing + MCP classification, apply both on accept")
- Latest classify commits include acf2273 guarding model switch against unconfigured providers and 14760d1 documenting config-edit pitfall (avoid full YAML re-dump)
- classify has maintenance note about syncing label→server table across port and Kilo source (6c5e0a1)
- model-selection-routing skill only has "Updated skills" commit (8afba11)

## Concepts
- skill lifecycle
- quick_commands exec
- model routing
- MCP classification
- YAML config editing

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/`

_Importance: 5 · Confidence: 1_
