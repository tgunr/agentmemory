---
type: FileRead
title: Hugging Face cache relocation verified recipe
description: Skill: ml-model-storage, file: references/huggingface-cache.md
resource: agentmemory://observation/obs_mtomylgj_778bbe4d700c
tags: ["Hugging Face cache relocation", "HF_HOME environment variable", "huggingface_hub scan_cache_dir", "blob hash deduplication", "launchctl setenv", "fileread"]
timestamp: 2026-09-05T17:07:31.742462+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

Viewed the ml-model-storage skill reference file containing a verified recipe for relocating the Hugging Face cache to another volume without re-downloads or duplicate multi-GB copies. The recipe covers cache discovery, inventory with size_on_disk, blob-hash deduplication, rsync sync, env var wiring in dotfiles and launchctl for GUI apps, and offline verification via hf_hub_download.

## Facts
- HF cache base is HF_HOME/hub; unset default is ~/.cache/huggingface/hub (macOS default is NOT ~/Library/Caches)
- Use scan_cache_dir to inventory repos; size_on_disk reports real disk usage, not logical size
- Dedupe by blob hash (shasum -a 256) before copying; identical hashes mean skip copy
- Sync missing repos with rsync -av to destination volume
- Set export HF_HOME="/Volumes/AI/cache/huggingface" in ~/.startup/.bash_profile and ~/.startup/.zprofile
- GUI-launched apps additionally need launchctl setenv HF_HOME ...
- Verify offline resolution with hf_hub_download resolving to new path with NO download
- Keep old cache as backup until proven; health check: sum(x.size_on_disk for x in r.repos)

## Concepts
- Hugging Face cache relocation
- HF_HOME environment variable
- huggingface_hub scan_cache_dir
- blob hash deduplication
- launchctl setenv

## Files
- `/Users/davec/.hermes/skills/mlops/ml-model-storage/references/huggingface-cache.md`

_Importance: 5 · Confidence: 1_
