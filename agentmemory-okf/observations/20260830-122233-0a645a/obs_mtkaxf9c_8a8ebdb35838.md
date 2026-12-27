---
type: CommandRun
title: Failed to start llama_proxy.py on port 9091 due to address already in use
description: SSH to pve.local; port conflict with existing python pid=2683907
resource: agentmemory://observation/obs_mtkaxf9c_8a8ebdb35838
tags: ["port binding conflict", "nohup background process", "health check endpoint", "Python server startup", "commandrun"]
timestamp: 2026-09-02T16:19:36.957577+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An attempt to launch a Llama proxy server on port 9091 via SSH to pve.local failed because the port was already occupied by an existing Python process (pid 2683907). The new instance logged an address-in-use error, shut down, and the /health endpoint did not respond. A disown warning also appeared, indicating a job-control issue with the backgrounded nohup process.

## Facts
- SSH target host: pve.local
- Script launched: /tmp/llama_proxy.py using venv at ~/.hermes/hermes-agent/venv/bin/activate
- Target port: 127.0.0.1:9091
- Existing listener: python pid=2683907, fd=14, already bound on 127.0.0.1:9091
- New process error: [Errno 98] error while attempting to bind on address ('127.0.0.1', 9091): address already in use
- Application startup completed then shut down immediately due to bind failure
- Health check curl to http://127.0.0.1:9091/health failed
- zsh disown warning: job not found: 2766253
- Log written to /tmp/llama_proxy.log

## Concepts
- port binding conflict
- nohup background process
- health check endpoint
- Python server startup

## Files
- `/tmp/llama_proxy.py`
- `/tmp/llama_proxy.log`

_Importance: 5 · Confidence: 1_
