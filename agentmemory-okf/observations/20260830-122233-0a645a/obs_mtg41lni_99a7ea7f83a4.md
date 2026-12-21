---
type: CommandRun
title: PyPI wheel query for llama-cpp-python via SSH returned no results
description: Ran remote curl+grep on pve.local to list manylinux x86_64 wheels
resource: agentmemory://observation/obs_mtg41lni_99a7ea7f83a4
tags: ["PyPI simple index", "llama-cpp-python", "manylinux x86_64 wheel", "SSH remote execution", "commandrun"]
timestamp: 2026-08-30T17:55:49.850894+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH command to pve.local queried the PyPI simple page for llama-cpp-python and searched for manylinux x86_64 wheel files, but returned no matches despite a successful exit code. This indicates either no compatible pre-built wheels exist on PyPI for this package/architecture or the grep pattern did not match available files.

## Facts
- Command executed over SSH to host pve.local
- Targeted PyPI simple index for package llama-cpp-python
- Filtered for manylinux x86_64 .whl URLs from files.pythonhosted.org
- Result was empty (no matching wheel URLs found)
- Exit code 0, no error reported

## Concepts
- PyPI simple index
- llama-cpp-python
- manylinux x86_64 wheel
- SSH remote execution

_Importance: 4 · Confidence: 1_
