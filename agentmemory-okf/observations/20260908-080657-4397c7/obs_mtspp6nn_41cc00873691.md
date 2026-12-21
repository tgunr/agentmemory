---
type: Observation
title: ML Model Storage skill loaded for relocating/locating local model caches
description: Skill reference for ML cache relocation and deduplication (mlops category)
resource: agentmemory://observation/obs_mtspp6nn_41cc00873691
tags: ["ML model cache relocation", "Hugging Face cache (HF_HOME)", "huggingface_hub.scan_cache_dir", "content-based deduplication with shasum -a 256", "rsync -av syncing missing repos", "Samba mount detection via mount | grep", "launchctl setenv for GUI app env vars", "observation"]
timestamp: 2026-09-08T13:35:16.178705+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 3
confidence: 1
---
# Summary

The ml-model-storage skill was loaded to guide relocating or finding local ML model caches. Its core guidance is to dedupe models by content hash before copying and to configure cache env vars correctly in dotfiles and for Finder-launched apps. This matters because re-copying multi-GB models wastes time and disk, and cache misconfiguration causes silent misses.

## Facts
- Skill ml-model-storage is category mlops and triggers when relocating or locating local ML model caches; models are multi-GB and may already exist on another volume under a different name, so dedupe before copying.
- HF cache defaults: HF_HOME sets base; unset falls back to ~/.cache/huggingface (not ~/Library/Caches/...); models land in <HF_HOME>/hub, one directory per repo+revision.
- Ollama: ~/.ollama/models or OLLAMA_MODELS; LM Studio: ~/.cache/lm-studio/models; ComfyUI: models/ under the ComfyUI dir or wherever --output-directory points.
- Relocation workflow: confirm destination volume type first with mount | grep (a /Volumes path may be a Samba share and macOS /Volumes is case-insensitive, so /Volumes/AI equals /Volumes/ai); see samba-mount-access skill.
- Inventory destination with huggingface_hub.scan_cache_dir(dir) or ls; dedupe by content, not filename—hash actual .safetensors/.gguf blobs with shasum -a 256 before copying (e.g., a 5.6 GB model already present should not be re-copied).
- Sync only missing repos with rsync -av, validate via scan_cache_dir expected repos/size, set env vars (HF_HOME, OLLAMA_MODELS, etc.) in login dotfiles per dotfile-management, and remember Finder-launched apps need launchctl setenv.
- Verify with a real resolution call such as hf_hub_download returning a cache hit/no network, not just echo $VAR.

## Concepts
- ML model cache relocation
- Hugging Face cache (HF_HOME)
- huggingface_hub.scan_cache_dir
- content-based deduplication with shasum -a 256
- rsync -av syncing missing repos
- Samba mount detection via mount | grep
- launchctl setenv for GUI app env vars

## Files
- `mlops/ml-model-storage/SKILL.md`
- `mlops/ml-model-storage/references/huggingface-cache.md`

_Importance: 3 · Confidence: 1_
