---
type: discovery
title: Inspect basic-memory vault structure and content
description: Exploring the summary directory and git status of the memory vault
resource: agentmemory://observation/obs_mtg0llp4_fde104e7911e
tags: ["markdown frontmatter", "git repository", "LLM benchmarking", "Ollama", "discovery"]
timestamp: 2026-08-30T16:19:24.562668+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 3
confidence: 1
---
# Summary

The user inspected the ~/.startup/basic-memory/ directory to understand the structure of the long-term memory storage. They identified the presence of markdown-based summaries and confirmed the vault is managed via git.

## Facts
- Memory vault is located at ~/.startup/basic-memory/
- The vault is a git repository.
- Summary notes follow a specific markdown frontmatter format with title, type, and permalink.
- A sample summary note 'ollama_test_results_summary.md' contains performance benchmarks for various Ollama models on Mac Mini M4.
- Testing showed deepseek-coder-v2:16b and qwen2.5-coder performed well for code gen but failed some bug fix tasks.

## Concepts
- markdown frontmatter
- git repository
- LLM benchmarking
- Ollama

## Files
- `~/.startup/basic-memory/summary/ollama_test_results_summary.md`

_Importance: 3 · Confidence: 1_
