---
type: CommandRun
title: Failed skill patch on hermes-config-audit
description: skill_manage patch operation could not match old_string; rollback performed
resource: agentmemory://observation/obs_muqij70t_f1e5b8d4b2e5
tags: ["skill patching", "variable rename", "rollback on failure", "Hermes config audit", "commandrun"]
timestamp: 2026-10-02T05:18:49.418529+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A patch to the hermes-config-audit skill's audit_profile_defaults.py script failed because the old_string did not match file contents. The intended change renamed loop variable n to count and split a chained assignment. The skill manager aborted the batch and rolled back all changes; no modifications were applied.

## Facts
- Tool: skill_manage with a single patch operation on skill "hermes-config-audit"
- Operation failed: old_string not found in the target file
- Patch attempted to rename variable n to count in main(): old had "used = n = 0" and "dumps[:n]", new has "used = 0" and "dumps[:count]"
- Target script path referenced: ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py
- Failed index: 0; completed before failure: 0; all touched skills rolled back
- File preview shows YAML skill metadata (name, description, version 1.0.0, author davec, tags hermes/config/audit/defaults/profiles)

## Concepts
- skill patching
- variable rename
- rollback on failure
- Hermes config audit

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/audit_profile_defaults.py`

_Importance: 4 · Confidence: 1_
