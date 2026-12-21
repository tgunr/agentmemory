---
type: CommandRun
title: Monitor ollama serve file descriptors and tags_long process
description: Five 3-second snapshots of open model files plus tags_long status check
resource: agentmemory://observation/obs_mwa5wff1_ab31ce119700
tags: ["ollama", "file descriptor monitoring", "lsof", "model blobs", "manifest directories", "process monitoring", "commandrun"]
timestamp: 2026-11-10T04:00:17.668040+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

The command sampled open file descriptors of the ollama serve process every 3 seconds over 5 iterations, revealing active reads of model blob files and manifest directories for nimble and phonon models. It confirmed the tags_long process is still running, suggesting an ongoing tagging or indexing operation. Exit code 1 indicates a non-fatal condition, likely from grep finding no matches in some snapshots.

## Facts
- ollama serve process held open REG file descriptors on model blob sha256 files under /Volumes/ai/ollama/.ollama/models/blobs/ across t1-t5
- Manifest DIR descriptors observed for library/nimble and library/phonon under /Volumes/ai/ollama/.ollama/models/manifests/registry.ollama.ai/library
- tags_long process is still running (pgrep returned YES)
- /tmp/tags_long.json was checked; no content shown in output
- Command completed with exit code 1 and no error reported

## Concepts
- ollama
- file descriptor monitoring
- lsof
- model blobs
- manifest directories
- process monitoring

## Files
- `/Volumes/ai/ollama/.ollama/models/blobs/`
- `/Volumes/ai/ollama/.ollama/models/manifests/registry.ollama.ai/library/nimble`
- `/Volumes/ai/ollama/.ollama/models/manifests/registry.ollama.ai/library/phonon`
- `/tmp/tags_long.json`

_Importance: 4 · Confidence: 1_
