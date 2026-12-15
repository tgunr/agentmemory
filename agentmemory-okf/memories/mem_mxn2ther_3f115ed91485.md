---
type: Fact
title: # Adding Useful Ollama Models to llama.cpp

source: hermes
session_id: 20260802_
description: # Adding Useful Ollama Models to llama.cpp

source: hermes
session_id: 20260802_094845_1a983a
resource: hermes://session/20260802_094845_1a983a

# Conversation

- **Session ID:** `20260802_094845_1a98
resource: agentmemory://memory/mem_mxn2ther_3f115ed91485
tags: ["okf", "okf-hermes", "hermes", "/Volumes/AI"]
timestamp: 2026-12-14T09:34:42.338Z
source: agentmemory
strength: 7
---
# Content

# Adding Useful Ollama Models to llama.cpp

source: hermes
session_id: 20260802_094845_1a983a
resource: hermes://session/20260802_094845_1a983a

# Conversation

- **Session ID:** `20260802_094845_1a983a`
- **Source:** desktop
- **Model:** poolside/laguna-s-2.1:free
- **Started:** 2026-08-02T14:48:45Z
- **Ended:** 2026-08-03T17:28:36Z
- **Messages:** 688
- **CWD:** `/Volumes/AI`
- **Tokens:** 3562970 in / 63672 out

---

### 👤 User — 2026-08-02T14:48:46Z

Add other pertinent ollama models to llama.cpp that would be useful for coding and general questions

### 🤖 Assistant — 2026-08-02T14:48:52Z

<details><summary>Reasoning</summary>

The user wants me to add other pertinent Ollama models to llama.cpp that would be useful for coding and general questions. Let me look at the skills available related to llama.cpp and local model providers to understand the context better.

Let me check the relevant skills first.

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

### 🤖 Assistant — 2026-08-02T14:49:02Z

<details><summary>Reasoning</summary>

Now let me look at your current Hermes profile config and check what models/servers are already configured, and look at the custom provider recipe reference for the exact format.

</details>

**Tool call: terminal**

```json
{
  "command": "hermes config path 2>/dev/null; echo \"---\"; cat ~/.hermes/config.yaml 2>/dev/null; echo \"===\"; ls ~/.hermes/profiles/ 2>/dev/null | head -20"
}
```

**Tool call: skill_view**

```json
{
  "name": "local-model-providers",
  "file_path": "references/hermes-custom-provider-recipe.md"
}
```

**Tool call: terminal**

```json
{
  "command": "cat ~/.hermes/profiles/ai/config.yaml 2>/dev/null; echo \"=== llama.cpp launchd? ===\"; ls ~/Library/LaunchAgents/*llama* 2>/dev/null; ls ~/Library/LaunchAgents/*llamacpp* 2>/dev/null; echo \"=== running servers? ===\"; lsof -nP -iTCP:8080 -sTCP:LISTEN 2>/dev/null | head; lsof -nP -iTCP:8081 -sTCP:LISTEN 2>/dev/null | head; lsof -nP -iTCP:11434 -sTCP:LISTEN 2>/dev/null | head"
}
```

### 🤖 Assistant — 2026-08-02T14:49:10Z

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Library/LaunchAgents/com.davec.llamacpp.plist"
}
```

**Tool call: skill_view**

```json
{
  "file_path": "templates/llamacpp-launchd.plist",
  "name": "local-model-providers"
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la ~/.cache/llama/ 2>/dev/null; echo \"=== ollama blobs (model GGUFs) ===\"; ls -la ~/.ollama/models/blobs/ 2>/dev/null | grep -i 'sha256-' | head -40; echo \"=== ollama manifests ===\"; find ~/.ollama/models/manifests -type f 2>/dev/null | head -30"
}
```

### 🤖 Assistant — 2026-08-02T14:49:30Z

<details><summary>Reasoning</summary>

Now I understand the current state. Let me summarize what I've found:

1. **llama.cpp server** is running on port 8081, currently serving `llama3.2:3b` (symlinked from an Ollama blob)
2. **Ollama** is running on port 11434 with many models already available
3. The launchd plist currently points to a single model: `llama3.2-3b.gguf`
4. There are many GGUF blobs already downloaded in `~/.ollama/models/blobs/`

The current setup only serves one model through llama.cpp. I need to:
1. Find useful coding/general-purpose GGUF models available as Ollama blobs
2. Set up llama.cpp to serve multiple models (using `--mlock` and `--alias` per model, or better, using the `--multi-user` flag or multiple server instances)

Actually, looking at the launchd plist, it only starts with `-ngl 99 -c 65536` and a single `--model`. To serve multiple models, I need to either:
- Run multiple llama-server instances on different ports
- Use a newer llama.cpp that supports multiple models from a directory

Let me check the llama.cpp version and see if it supports directory-based model loading.

Actually, the better approach: llama.cpp's `llama-server` with `-hf` flag can pull models from HuggingFace directly, and newer versions support `--model-draft` and loading from a directory. But the most practical approach for serving multiple GGUFs is to either:
