---
type: FileRead
title: Streaming TurboQuant converter uses memory-bounded shard writer
description: Read of convert_streaming.py documenting sharded safetensors conversion
resource: agentmemory://observation/obs_mt934wbe_8ae46dc001b1
tags: ["streaming sharded conversion", "safetensors shards", "MLX quantization", "memory-bounded model conversion", "model.safetensors.index.json", "fileread"]
timestamp: 2026-08-25T19:56:00.788671+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

The read documented a streaming converter that avoids materializing the full quantized model by writing and freeing shards during quantization. This is relevant because it changes memory limits for large MoE conversion while preserving the standard converter output.

## Facts
- convert_streaming.py implements a memory-bounded sharded-streaming TurboQuant conversion path.
- The standard turboquant_mlx.convert converter materializes the entire quantized model in RAM before saving, limiting practical conversion to about 130B params on a 64 GB Mac.
- Streaming writes each quantized layer to a safetensors shard and frees it during the quantization loop, keeping peak memory near one shard of about 5 GB plus the single layer being processed.
- The streaming path is intended to enable 200B+ MoE conversions on a 64 GB machine.
- Output is identical to convert.py: same quantization and seeds, only the timing of tensor writes to disk differs.
- The file defines StreamingShardWriter, which buffers tensors in mlx-lm style and flushes a shard when the buffer would exceed max_file_size_gb.
- StreamingShardWriter.__init__ accepts dst_path and max_file_size_gb default MAX_FILE_SIZE_GB, creates the destination directory, and sets max_bytes to int(max_file_size_gb * (2 ** 30)) so tests can pass fractional GB values.
- add calls mx.eval(arr), uses arr.nbytes, starts a new shard before adding a tensor that would overflow the current buffer, records name-to-shard mapping, and accumulates total_size and total_params.
- _flush writes temporary files named __tq_shard_{shard_idx:05d}.safetensors with mx.save_safetensors and metadata format mlx, then clears the buffer and increments the shard index.
- finalize flushes remaining tensors, raises RuntimeError if no tensors were written, renames one shard to model.safetensors or multi shards to model-{i+1:05d}-of-{n:05d}.safetensors, and builds the model.safetensors.index.json weight map sorted by tensor name.
- Imports include mlx.core, mlx.utils.tree_flatten, mlx_lm.utils functions MAX_FILE_SIZE_GB, create_model_card, hf_repo_to_path, load, and save_config, plus turboquant_mlx.compat patches, is_local_kimi_k3, TurboQuantConfig, and turboquant_quantize.

## Concepts
- streaming sharded conversion
- safetensors shards
- MLX quantization
- memory-bounded model conversion
- model.safetensors.index.json

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/convert_streaming.py`

_Importance: 3 · Confidence: 1_
