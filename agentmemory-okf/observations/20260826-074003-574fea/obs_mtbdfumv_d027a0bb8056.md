---
type: CommandRun
title: Verified PID 37451 was not turboquant; real TQ server is PID 71209
description: Process/memory audit on macOS: turboquant serve, Ollama/llama-server, top RSS consumers, free RAM
resource: agentmemory://observation/obs_mtbdfumv_d027a0bb8056
tags: ["process memory audit", "RSS measurement", "grep false positive in ps output", "turboquant MLX server", "Ollama llama-server", "vm_stat free RAM", "Apple Silicon unified memory", "qwen3-14b-tq4 quantized model", "commandrun"]
timestamp: 2026-08-27T10:20:00.340880+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

After freeing memory, the agent audited running processes to confirm that PID 37451 was not actually holding a model; it turned out to be a false-positive grep match from its own SSH-wrapped command line. The real memory consumer is PID 71209, a turboquant_mlx.serve instance holding ~8.5 GB RSS for qwen3-14b-tq4 on port 8000, and Ollama's llama-server is confirmed gone. The output was cut off before the top-RAM-consumer list and free-RAM figures were emitted.

## Facts
- PID 37451 is NOT a turboquant process — the grep match came from the SSH wrapper command line containing "turboquant" (a false positive).
- Actual turboquant MLX server: PID 71209, PPID 1, RSS 8928176 KB (~8.5 GB), command: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.serve --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 --host 127.0.0.1 --port 8000 --metal-cache-limit-gb 4 --prompt-concurrency 1
- No llama-server processes found, so Ollama appears to be down/stopped.
- Two tui_gateway.slash_worker processes were found and are still spinning up workers: PID 23181 (python3.13, RSS ~25.8 MB, session 20260826_102819_215d61, model qwen3-14b-tq4) and PID 37187 (RSS ~46 MB, session 20260826_152548_e44258, model qwen3-8b-tq4).
- Both slash_worker PIDs are children of PID 50694; paths point at /Users/davec/MCP_Local/turboquant-mlx-work/.
- Command output was truncated before the top-15 RAM eater table and the vm_stat free-MB line, so free RAM was not reported.
- vm_stat page size assumed 16384 bytes in the awk calculation (Apple Silicon).

## Concepts
- process memory audit
- RSS measurement
- grep false positive in ps output
- turboquant MLX server
- Ollama llama-server
- vm_stat free RAM
- Apple Silicon unified memory
- qwen3-14b-tq4 quantized model

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
