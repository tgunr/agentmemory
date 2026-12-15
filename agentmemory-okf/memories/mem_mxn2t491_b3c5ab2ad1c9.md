---
type: Fact
title: # llama.cpp configured as Hermes provider

source: hermes
session_id: 20260801_1
description: # llama.cpp configured as Hermes provider

source: hermes
session_id: 20260801_110155_a90f10
resource: hermes://session/20260801_110155_a90f10

# Conversation

- **Session ID:** `20260801_110155_a90f1
resource: agentmemory://memory/mem_mxn2t491_b3c5ab2ad1c9
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:34:25.310Z
source: agentmemory
strength: 7
---
# Content

# llama.cpp configured as Hermes provider

source: hermes
session_id: 20260801_110155_a90f10
resource: hermes://session/20260801_110155_a90f10

# Conversation

- **Session ID:** `20260801_110155_a90f10`
- **Source:** desktop
- **Model:** tencent/hy3:free
- **Started:** 2026-08-01T16:01:55Z
- **Ended:** 2026-08-03T17:28:36Z
- **Messages:** 203
- **CWD:** `/Volumes/davec`
- **Tokens:** 165678 in / 55983 out

---

### 👤 User — 2026-08-01T16:01:55Z

I want to configure llama.cpp as a provider

### 🤖 Assistant — 2026-08-01T16:02:08Z

<details><summary>Reasoning</summary>

The user wants to configure llama.cpp as a provider. Let me think about this context. The user is the developer of Hermes agent. There's a skill for llama.cpp: `mlops/inference: llama-cpp: llama.cpp local GGUF inference + HF Hub model discovery.` and `hermes-ollama-bridge` but that's ollama. 

The user wants to configure llama.cpp as a provider — likely in the Hermes agent context, as an LLM provider. Let me load the relevant skill. There's also `local-model-providers: Configure local OpenAI-compatible inference servers` which might be relevant.

Let me reconsider — "configure llama.cpp as a provider" is vague. In the Hermes agent context, providers are configured in config. There's a skill `mlops/inference: llama-cpp` and `local-model-providers`. The most relevant for "configure as a provider" in Hermes would be the local-model-providers skill. But llama.cpp itself — the user may want to run llama.cpp server (which is OpenAI-compatible) and add it as an OpenAI-compatible provider.

Let me load the relevant skills first. I should load both `local-model-providers` and `mlops/inference: llama-cpp` to understand. Actually let me load `local-model-providers` since it's about configuring local OpenAI-compatible inference servers (llama.cpp server is OpenAI compatible). And `llama-cpp` for running the server.

Let me load these skills.

</details>

**Tool call: skill_view**

```json
{
  "name": "local-model-providers"
}
```

**Tool call: skill_view**

```json
{
  "name": "llama-cpp"
}
```

### 🤖 Assistant — 2026-08-01T16:02:20Z

<details><summary>Reasoning</summary>

The user wants to configure llama.cpp as a provider in Hermes. Let me figure out where they are in this process. The skills give me a lot of context. I need to know:

1. Is llama.cpp installed? (the server binary `llama-server` or `server`)
2. What model do they want to serve?
3. Their Hermes config location

Let me approach this practically. The local-model-providers skill tells me exactly how to configure Hermes with a llama.cpp server. The key steps:
1. Install llama.cpp (`brew install llama.cpp` gives `llama-server`)
2. Start the server with a GGUF model on a port
3. Configure Hermes config.yaml with the custom provider pointing to `http://localhost:PORT/v1`
4. Important pitfalls: include `/v1` in base_url, llama.cpp may not support reasoning params

Let me check the current state: is llama.cpp installed, what's in their Hermes config, etc. Let me gather facts before asking questions. I should check:
- Is llama-server in PATH?
- Current Hermes config
- Whether they have a model already

Let me do these in parallel. Also I should ask about which model they want. But first gather environment.

Let me check the config file and whether llama.cpp is installed.

</details>

**Tool call: terminal**

```json
{
  "command": "which llama-server server 2>/dev/null; echo \"---brew---\"; brew list llama.cpp 2>/dev/null | head -5; echo \"---config---\"; ls -la ~/.hermes/config.yaml 2>/dev/null && echo \"exists\" || echo \"no config.yaml\""
}
```

**Tool call: search_files**

```json
{
  "pattern": "*.gguf",
  "target": "files",
  "path": "/Users/davec",
  "limit": 20
}
```

### 🤖 Assistant — 2026-08-01T16:03:31Z

<details><summary>Reasoning</summary>

`llama-server` is installed via Homebrew (version 10050). No GGUF found yet via the broad search (timed out due to scanning a huge tree). Let me check the config and look for models in the standard locations. Let me read the current config to understand the structure, and check for GGUF models in common paths.

