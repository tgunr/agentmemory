---
type: Fact
title: # TurboQuant: Ollama teardown logic + wedged TQ serve fix

source: hermes
sessio
description: # TurboQuant: Ollama teardown logic + wedged TQ serve fix

source: hermes
session_id: 20260826_095759_48b148
resource: hermes://session/20260826_095759_48b148

# Conversation

- **Session ID:** `20260
resource: agentmemory://memory/mem_mxn2fi3f_6159c4a1a222
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/MCP_Local/turboquant-mlx-work"]
timestamp: 2026-12-14T09:36:06.531Z
source: agentmemory
strength: 7
---
# Content

# TurboQuant: Ollama teardown logic + wedged TQ serve fix

source: hermes
session_id: 20260826_095759_48b148
resource: hermes://session/20260826_095759_48b148

# Conversation

- **Session ID:** `20260826_095759_48b148`
- **Source:** tui
- **Model:** tencent/hy3:free
- **Started:** 2026-08-26T14:58:05Z
- **Ended:** 2026-08-27T12:29:47Z
- **Messages:** 141
- **CWD:** `/Users/davec/MCP_Local/turboquant-mlx-work`
- **Tokens:** 189790 in / 60463 out

---

### 👤 User — 2026-08-26T14:58:05Z

hello

### 👤 User — 2026-08-26T15:04:06Z

[System: The active model for this chat has changed to tencent/hy3:free via provider nous. From this point forward, use this runtime metadata when answering questions about what model/provider is active.]

### 👤 User — 2026-08-26T15:04:32Z

why is ollama sill running, it should have been shutdown entirely

### 🤖 Assistant — 2026-08-26T15:04:37Z

<details><summary>Reasoning</summary>

The user is asking why Ollama is still running when it should have been shut down entirely. Let me investigate the current state of Ollama processes on the system.

Let me check what's running. I'll look at processes related to o

</details>

**Tool call: terminal**

```json
{
  "command": "ps aux | grep -i ollama | grep -v grep"
}
```

**Tool call: terminal**

```json
{
  "command": "launchctl list | grep -i ollama"
}
```

### 🤖 Assistant — 2026-08-26T15:05:03Z

<details><summary>Reasoning</summary>

So Ollama is still running. There are two processes:
1. `/usr/local/bin/ollama serve` (PID 1345) - the main Ollama service
2. `/Applications/Ollama.app/Contents/Resources/llama-server` (PID 25936) - a model server instance running a specific model on port 63025

The launchctl shows `com.ollama.ollama` with status 0 (running). 

The user expects Ollama to have been shut down entirely. From memory: `/tq-stop unloads + restores cloud.` So the expectation is that `/tq-stop` or similar should have stopped Ollama. But it's still running.

Let me understand the situation. The user said "it should have been shutdown entirely." 

The memory mentions: "tq_switch.sh + model_edit.py" and "/tq-stop unloads + restores cloud." So there's a workflow where `/tq14` etc. switch to local TurboQuant, and `/tq-stop` unloads and restores cloud.

But Ollama is still running. Why? Possibly:
- The launchctl service `com.ollama.ollama` is still loaded and running.
- There's a llama-server running a model (the TurboQuant model probably).

Let me check what's going on. The user wants to know WHY it's still running. Let me investigate:

1. Is `com.ollama.ollama` loaded via launchctl? The `launchctl list` shows it with status 0. But is it actually loaded as a LaunchAgent? Let me check `launchctl list` more carefully - it just shows it's in the list. Status 0 means it's running.

2. The `/tq-stop` should have unloaded it. Let me check if there's a tq_stop.sh.

Actually, let me think about what the user wants. They want Ollama shut down entirely. There seem to be two things:
- The Ollama serve daemon (PID 1345)
- A llama-server running a specific model (PID 25936) - this is a model instance, probably from tq_switch or the TurboQuant serving.

Wait, the memory says TurboQuant models serve on :8000 via tq_switch.sh. But here llama-server is on port 63025, not 8000. So this might be a different thing - maybe Ollama serving a model directly.

Actually `/usr/local/bin/ollama serve` is the Ollama app's server. The llama-server is a child spawned by ollama serve to serve a model. So Ollama is serving a model.

The question is WHY is it still running when it should have been shut down. Let me check if maybe /tq-stop was supposed to be run but wasn't, or if there's a separate launchagent keeping it alive.

Let me check the tq scripts and the launchagent plist. Let me look at:
- The tq_stop.sh / tq_switch.sh
- launchctl for the user: `launchctl list | grep ollama` shows com.ollama.ollama running.
- Is there a launchagent plist? `launchctl print gui/$(id -u)/com.ollama.ollama` or check `~/Library/LaunchAgents` and `/Library/LaunchAgents`.

Actually, the key insight: the user says "it should have been shutdown entirely." The mech
