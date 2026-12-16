---
type: CommandRun
title: Search for HuggingFace credentials/references
description: Grepping Hermes directories for HF_TOKEN or huggingface strings
resource: agentmemory://observation/obs_mxorub5u_b558937519a0
tags: ["credential scanning", "HuggingFace", "grep search", "HF_TOKEN", "commandrun"]
timestamp: 2026-12-15T14:02:59.202336+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The system performed a recursive grep across the Hermes configuration and skill directories to locate any instances of HuggingFace tokens or related configuration strings. This was likely part of a security audit or environment setup task to identify where HF credentials might be stored.

## Facts
- Command executed: timeout 30 grep -rl \"HF_TOKEN\|huggingface\" ~/.hermes/scripts ~/.hermes/plugins ~/.hermes/skills
- Found references in several plugin and skill files including google/account.py and various markdown documentation
- Files identified include .git-auto-commit/pending-new-files.json, google/account.py, and several .md files in apple/apple-notes and audiocraft/references

## Concepts
- credential scanning
- HuggingFace
- grep search
- HF_TOKEN

## Files
- `~/.hermes/scripts/.git-auto-commit/pending-new-files.json`
- `~/.hermes/plugins/google/account.py`
- `~/.hermes/skills/.curator_ledger.jsonl`
- `~/.hermes/skills/apple/apple-notes/references/osascript-templates.md`
- `~/.hermes/skills/apple/apple-notes/SKILL.md`
- `~/.hermes/skills/.archive/audiocraft/references/troubleshooting.md`
- `~/.hermes/skills/.archive/audiocraft/SKILL.md`
- `~/.hermes/skills/.archive/lm-evaluation-harness/references/api-evaluation.md`

_Importance: 4 · Confidence: 1_
