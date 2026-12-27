---
type: CommandRun
title: Checked curator ledger for skill management status
description: Verified whether skills are curator-managed via .curator_ledger.jsonl
resource: agentmemory://observation/obs_mt2zuksm_f56a7c3e2f99
tags: ["curator ledger", "skill management", "git author tracking", "commandrun"]
timestamp: 2026-08-21T13:37:23.395731+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to determine whether specific AI agent skills are managed by a curator system. The script checked for a curator ledger JSONL file at the Hermes skills directory. Since no ledger exists, the skills were created directly in the skills/ directory rather than through curator management, and git author metadata would be used to identify agent-created skills instead.

## Facts
- Curator ledger path checked: /Users/davec/.hermes/skills/.curator_ledger.jsonl
- No curator ledger exists — skills are created directly in the skills/ directory
- Skills investigated: classify, model-selection-routing, optimize, web-scraping
- If no ledger, git authors for classify, model-selection-routing, optimize would be checked via git log
- Command exited with code 0, no errors

## Concepts
- curator ledger
- skill management
- git author tracking

## Files
- `/Users/davec/.hermes/skills/.curator_ledger.jsonl`

_Importance: 4 · Confidence: 1_
