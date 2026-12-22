---
type: FileRead
title: Hugging Face CLI reference guide viewed via skill_view
description: mlops-tools skill displaying references/huggingface-hub.md
resource: agentmemory://observation/obs_mtomuzrx_1beef7a1210b
tags: ["Hugging Face CLI", "hf command", "MLOps tools", "fileread"]
timestamp: 2026-09-05T17:04:43.660717+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

The skill_view tool retrieved and displayed the Hugging Face CLI reference guide from references/huggingface-hub.md within the mlops-tools skill. The document provides a comprehensive reference for the hf CLI, covering installation, authentication, repository management, datasets, models, discussions, infrastructure, storage automation, and advanced usage patterns.

## Facts
- The hf command replaces the deprecated huggingface-cli command
- Installation: curl -LsSf https://hf.co/cli/install.sh | bash -s
- Core commands include hf download, hf upload, hf upload-large-folder, hf sync, hf env, hf version
- Authentication via hf auth login/logout/list/switch/whoami using HF_TOKEN or --token flag
- Repository management supports create, delete, duplicate, move, branch, tag, delete-files
- Datasets support SQL queries via DuckDB with hf datasets sql
- Global flags include --format json for machine-readable output and -q/--quiet for IDs only
- Extensions and skills can be managed with hf extensions install and hf skills add

## Concepts
- Hugging Face CLI
- hf command
- MLOps tools

## Files
- `references/huggingface-hub.md`

_Importance: 3 · Confidence: 1_
