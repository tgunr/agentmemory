---
type: Fact
title: # restart ollama

source: hermes
session_id: local-00da04fdda006df4dea98b1fcd937
description: # restart ollama

source: hermes
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
resource: hermes://session/local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c
resource: agentmemory://memory/mem_mx1mmcjf_f1c1e9d0bf3b
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-11-29T09:18:07.191Z
source: agentmemory
strength: 7
---
# Content

# restart ollama

source: hermes
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
resource: hermes://session/local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5

# Conversation

- **Session ID:** `local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5`
- **Source:** local
- **Model:** anthropic/claude-opus-4.6
- **Started:** 2026-11-27T20:34:54Z
- **Ended:** 2026-11-27T23:56:11Z
- **Messages:** 47
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 32 in / 4072 out
- **Est. cost:** $1.1158

---

### 👤 User — 2026-11-27T20:34:56Z

restart ollama

### 🤖 Assistant — 2026-11-27T20:35:01Z

<details><summary>Reasoning</summary>

Restart Ollama using launchctl based on memory notes.

</details>

**Tool call: terminal**

```json
{
  "command": "launchctl kickstart -k gui/501/com.davec.ollama-lan 2>&1"
}
```

### 🤖 Assistant — 2026-11-27T20:35:04Z

**Tool call: terminal**

```json
{
  "command": "sleep 2 && curl -s http://localhost:11434/api/version"
}
```

### 🤖 Assistant — 2026-11-27T20:35:10Z

Ollama restarted and responding — v0.40.10.

### 👤 User — 2026-11-27T20:38:27Z

Olama shows it's still trying to stop a model

### 🤖 Assistant — 2026-11-27T20:38:32Z

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:11434/api/ps | python3 -m json.tool"
}
```

### 🤖 Assistant — 2026-11-27T20:38:36Z

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:11434/api/generate -d '{\"model\":\"DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest\",\"keep_alive\":0}' | python3 -m json.tool"
}
```

### 🤖 Assistant — 2026-11-27T20:38:39Z

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:11434/api/ps | python3 -m json.tool"
}
```

### 🤖 Assistant — 2026-11-27T20:38:44Z

<details><summary>Reasoning</summary>

It's still showing. The expires_at is in the past (14:38 vs current time ~14:38). It should expire momentarily. Let me wait and check again.

</details>

**Tool call: terminal**

```json
{
  "command": "sleep 5 && curl -s http://localhost:11434/api/ps | python3 -m json.tool"
}
```

### 🤖 Assistant — 2026-11-27T20:38:54Z

**Tool call: terminal**

```json
{
  "command": "launchctl kill SIGKILL gui/501/com.davec.ollama-lan 2>&1; sleep 3 && curl -s http://localhost:11434/api/ps | python3 -m json.tool"
}
```

### 🤖 Assistant — 2026-11-27T20:39:00Z

Clean now — no models loaded, Ollama back up with an empty slate.

### 👤 User — 2026-11-27T20:39:32Z

it was clean but then when I tried to start a different model, the old one, DeepSeek, still shows it's trying to stop

### 🤖 Assistant — 2026-11-27T20:39:40Z

<details><summary>Reasoning</summary>

The user is saying that when they try to load a new model, the old DeepSeek model reappears as "stopping." This sounds like Ollama is somehow re-triggering the old model. Let me check if there's something in the Ollama config or if the model is corrupted/stuck.

Let me check current state first.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -s http://localhost:11434/api/ps | python3 -m json.tool"
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la ~/.ollama/models/manifests/registry.ollama.ai/library/ 2>/dev/null; echo \"---\"; cat ~/.ollama/Modelfile 2>/dev/null || echo \"no Modelfile\""
}
```

### 🤖 Assistant — 2026-11-27T20:39:55Z

<details><summary>Reasoning</summary>

It's back again. The DeepSeek model keeps reloading. This is likely because something (an app, Open WebUI, or another client) is making requests to Ollama that trigger the model to load. Or it could be that Ollama's model directory is on the SAMBA mount (the 16384 sizes and permissions look like SAMBA).

Wait — `~/.ollama/models/manifests/` shows `drwx------  1 davec  staff  16384` — that 16384 size is SAMBA mount characteristic. So `.ollama` is on SAMBA? Let me check.
The user said the old model shows "trying to stop" when they switch to another one, which looks like the unload step getting stuck in the Ollama app. The SAMBA mount could slow that unloading down, but a client that keeps requesting DeepSeek seems more likely. I'll check whether `~/.ollama` is on SAMBA an
