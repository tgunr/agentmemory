---
type: Fact
title: # Start tq-serve-debug session

source: hermes
session_id: 20260827_055322_afac7
description: # Start tq-serve-debug session

source: hermes
session_id: 20260827_055322_afac71
resource: hermes://session/20260827_055322_afac71

# Conversation

- **Session ID:** `20260827_055322_afac71`
- **Sour
resource: agentmemory://memory/mem_mxn2vmiz_6500ba386c49
tags: ["okf", "okf-hermes", "hermes", "/Volumes"]
timestamp: 2026-12-14T09:36:22.101Z
source: agentmemory
strength: 7
---
# Content

# Start tq-serve-debug session

source: hermes
session_id: 20260827_055322_afac71
resource: hermes://session/20260827_055322_afac71

# Conversation

- **Session ID:** `20260827_055322_afac71`
- **Source:** desktop
- **Model:** tencent/hy3:free
- **Started:** 2026-08-27T10:53:23Z
- **Ended:** 2026-08-30T03:23:13Z
- **Messages:** 35
- **CWD:** `/Volumes`
- **Tokens:** 51388 in / 22107 out

---

### 👤 User — 2026-08-27T10:53:24Z

[IMPORTANT: The user has invoked the "tq-serve-debug" skill, indicating they want you to follow its instructions. The full skill content is loaded below.]

---
name: tq-serve-debug
description: Use when any TQ local model (/tq8,/tq14,/tq27) server hangs or returns 500.
version: 1
author: davec
license: MIT
metadata:
  hermes:
    tags: [turboquant, mlx, local-model, debugging, macos]
    related_skills: [turboquant-mlx-run, hermes-config-audit]
---

# tq-serve-debug — TurboQuant-MLX local server hangs (any model size: 8B / 14B / 27B)

## When to Use
- Any `/tq8` / `/tq14` / `/tq27` "hangs forever", or the chat connects but never returns after a model switch.
- `POST /v1/chat/completions` returns **500** or **times out**, while `/health` and `/v1/models` still respond.
- User reports "TurboQuant model not responding" / generation never completes.

This applies to ALL sizes — 8B, 14B, and 27B share the same `tq_switch.sh`,
same `:8000` port, and the same double-spawn/memory-pressure failure modes.
Only the model id changes (see MODELS array in tq_switch.sh).

## Trigger
- Any `/tq8` / `/tq14` / `/tq27` "hangs forever", or the chat connects but never returns after a model switch.
- `POST /v1/chat/completions` returns **500** or **times out**, while `/health` and `/v1/models` still respond.
- User reports "TurboQuant model not responding" / generation never completes.

(Applies to all sizes — 8B, 14B, 27B. The worked example below uses 14B; just
substitute the model id for the size you switched to.)

The server is `turboquant_mlx.serve` (or `serve_vlm` for 27B) launched by
`/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`, bound on **:8000**
(127.0.0.1), kept alive by launchd plist `com.turboquant.serve` (KeepAlive).

## Root causes (in priority order)

### 1. Config points at a dead port (most common — chat hangs instantly)
The `turboquant` provider in the profile may point at `:8080` while the server
binds `:8000`. Nothing listens on 8080 → chat hangs forever.
- Check every profile: `grep -rEn 'turboquant|8080|8000' ~/.hermes/profiles/*/config.yaml`
- The **live gateway reads the GLOBAL** `~/.hermes/config.yaml`, NOT a
  `profiles/<name>/` sub-config — check both.
- Fix: set the provider `api:` / `base_url:` to `http://127.0.0.1:8000/v1`.
- `tq_switch.sh` and `turboquant-serve.sh` hardcode PORT=8000 — source of truth.

### 2. Double-spawn → wedged orphan (server "up" but generation dead)
Over SSH, `launchctl load` I/O-errors, so the script's old `|| nohup …`
fallback fired too, launching TWO serves fighting for :8000. One binds, the
other crashes `OSError: [Errno 48] Address already in use` and leaves a ghost
process (~8 GB resident, NO listening socket). `/health` + `/v1/models` answer
(because a sibling holds the socket) but every `chat/completions` 500s/hangs.
- Symptom in log: `[Errno 48] Address already in use` in turboquant-serve.err.
- FIX (already applied to tq_switch.sh): load best-effort, only `nohup` the
  manual instance if the port is still free:
  ```bash
  launchctl load "$LA" 2>/dev/null || true
  sleep 2
  if ! curl -s "http://127.0.0.1:$PORT/v1/models" >/dev/null 2>&1; then
    nohup /bin/bash .../turboquant-serve.sh >>.../turboquant-serve.log 2>&1 &
  fi
  ```

### 3. Memory pressure wedge (rare, under ~100 MB free)
If the box is starved (Ollama + GUI apps + 8B/9B siblings all loaded), the 14B
worker crash-loops: log shows `Replaced N layers with PolarQuantized versions`
repeatedly + `chat/completions → 500`. Free RAM via `/mini-suspend` run ON THE
MINI (see pitfall 4), or unload sibling models.

## Diagnostic steps (run in order)
1. **Probe the real port:**
   `curl -s --max-time 5 http://127.0.0.1:8000/healt
