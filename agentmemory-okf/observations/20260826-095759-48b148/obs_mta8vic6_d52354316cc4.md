---
type: CommandRun
title: Checked macOS RAM and turboquant-mlx serve RSS
description: Diagnostic command for the TQ model server listening on port 8000
resource: agentmemory://observation/obs_mta8vic6_d52354316cc4
tags: ["macOS vm_stat memory reporting", "turboquant-mlx serving", "MLX metal cache limit", "process RSS monitoring", "localhost port 8000", "commandrun"]
timestamp: 2026-08-26T15:24:26.632991+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 2
confidence: 1
---
# Summary

A terminal diagnostic inspected macOS memory pages and searched for the turboquant-mlx serving process. It found the TQ server on 127.0.0.1:8000 with a small RSS of about 38 MB, much lower than the large active and inactive memory totals, so the server itself was not the apparent memory consumer.

## Facts
- vm_stat-derived memory: usable free plus speculative 120.8 GB, wired 0.0 GB, active 280.0 GB, inactive 250.3 GB, purgeable 0.8 GB.
- TCP port 8000 listener PID was 74253, reported RSS 38432 KB (rounded to 0 GB); process listing showed 38272 KB.
- The matching process was /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.serve --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 --host 127.0.0.1 --port 8000 --metal-cache-limit-gb 4 --prompt-concurrency 1.
- It was the only python/MLX/turboquant process shown by the grep filter.
- TQ was not among the top memory consumers; top entries were macOS/system processes and apps around 0.1-0.2 GB, with one python3.13 at 0.0 GB.

## Concepts
- macOS vm_stat memory reporting
- turboquant-mlx serving
- MLX metal cache limit
- process RSS monitoring
- localhost port 8000

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 2 · Confidence: 1_
