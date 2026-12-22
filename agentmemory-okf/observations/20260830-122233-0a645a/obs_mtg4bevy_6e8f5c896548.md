---
type: CommandRun
title: Remote PyPI wheel URL lookup returned no URL
description: Terminal command on pve.local tried to find a llama-cpp-python CPU wheel and test download speed
resource: agentmemory://observation/obs_mtg4bevy_6e8f5c896548
tags: ["PyPI simple index", "wheel URL extraction", "curl range request", "SSH remote execution", "network connectivity diagnosis", "commandrun"]
timestamp: 2026-08-30T18:03:27.643808+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 2
confidence: 1
---
# Summary

On pve.local, a terminal command tried to locate a llama-cpp-python CPU wheel from PyPI and benchmark its download speed. The PyPI simple-page lookup produced no wheel URL, and the subsequent ranged curl request failed with HTTP 000 and zero bytes, so no speed could be measured. The command still reported exit_code 0, which may mask a connectivity or URL-resolution issue.

## Facts
- Ran an SSH command on pve.local that fetched https://pypi.org/simple/llama-cpp-python/ and tried to extract the first files.pythonhosted.org wheel URL.
- The extracted URL was empty, so no wheel URL was resolved.
- A curl ranged download for bytes 0-20971519 returned HTTP code 000, 0 bytes downloaded, and 0 download speed after a 40-second timeout setting.
- The terminal command exit_code was 0 despite the failed URL resolution and zero-byte download.

## Concepts
- PyPI simple index
- wheel URL extraction
- curl range request
- SSH remote execution
- network connectivity diagnosis

_Importance: 2 · Confidence: 1_
