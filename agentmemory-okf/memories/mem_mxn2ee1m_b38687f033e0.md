---
type: Fact
title: # Qwen3 4b 128k missing from ollama

source: hermes
session_id: 20260801_105601_
description: # Qwen3 4b 128k missing from ollama

source: hermes
session_id: 20260801_105601_c81646
resource: hermes://session/20260801_105601_c81646

# Conversation

- **Session ID:** `20260801_105601_c81646`
- *
resource: agentmemory://memory/mem_mxn2ee1m_b38687f033e0
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:34:23.037Z
source: agentmemory
strength: 7
---
# Content

# Qwen3 4b 128k missing from ollama

source: hermes
session_id: 20260801_105601_c81646
resource: hermes://session/20260801_105601_c81646

# Conversation

- **Session ID:** `20260801_105601_c81646`
- **Source:** desktop
- **Model:** tencent/hy3:free
- **Started:** 2026-08-01T15:56:02Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 26
- **CWD:** `/Volumes/davec`
- **Tokens:** 60588 in / 12074 out

---

### 👤 User — 2026-08-01T15:56:03Z

Qwen3:4b-128k is not showing up in my ollama models

### 🤖 Assistant — 2026-08-01T15:56:12Z

<details><summary>Reasoning</summary>

The user says "Qwen3:4b-128k is not showing up in my ollama models". Let me investigate. I should check what models are available in Ollama. Since this is about Ollama running, let me check the Ollama setup. The user mentions it's not showing up in their ollama models list.

Let me first check the Ollama models. But wait - there might be a skill relevant here. There's a `mlops/inference` skill and `hermes-ollama-bridge` skill. Let me think about whether I need to load a skill.

Actually, the issue is likely about a model name. "Qwen3:4b-128k" - the actual Ollama model name might be different. Let me check what's available. Let me run `ollama list` and also check if the model name is valid.

Let me check ollama list first

</details>

**Tool call: terminal**

```json
{
  "command": "ollama list 2>&1 | head -50; echo \"---EXIT: $?---\""
}
```

**Tool call: terminal**

```json
{
  "command": "which ollama; ollama --version 2>&1; echo \"---\"; curl -s http://localhost:11434/api/tags 2>&1 | head -100"
}
```

### 🤖 Assistant — 2026-08-01T15:56:39Z

<details><summary>Reasoning</summary>

The user says `qwen3:4b-128k` is not showing up in their ollama models. But from `ollama list`, I can clearly see it IS there:

```
qwen3:4b-128k                                                            5fe3460aacc3    2.5 GB    3 hours ago
```

And from the API tags, it's also there. So the model exists locally.

The user probably means it's not showing up in some client/UI. Where would they expect to see it? Likely in the Hermes desktop app's model picker, or in some Ollama GUI. The model is definitely present in Ollama.

Wait — let me think about what "not showing up in my ollama models" means. Maybe they're looking at a specific client. The model name `qwen3:4b-128k` — note there's also `qwen3:4B` (uppercase B) which is the same base. 

Actually, the issue might be a tag/naming thing. In Ollama, `qwen3:4b-128k` has parent_model `qwen3:4B`. The `-128k` suffix suggests a custom modelfile that extends context to 128k. The context_length shows 262144 for `qwen3:4b-128k`.

But the model definitely exists. So the question is: in what interface is it not showing up? 

Given the context — this is the Hermes desktop app, profile "ai" which is for hermes-agent development. The user might be referring to the Hermes app's model list when configuring a provider that points to Ollama. Or it could be a different Ollama front-end.

Let me reconsider. The memory says: "Runs Hermes on PVE uses Mac Ollama over LAN". So there are multiple Ollama instances. The one I'm querying is at localhost:11434, which has the model. But the user might be pointing Hermes at a different Ollama (on pve.local) where the model isn't pulled.

Actually, the most likely scenario: Hermes has an Ollama provider configured to talk to Mac Ollama (localhost) or PVE Ollama. When they select a model, `qwen3:4b-128k` doesn't appear.

Hmm, but I should ask for clarification rather than guess. But let me think about what's actionable.

Actually, the key clue: the models were modified "3 hours ago" — all the `-128k` variants were pulled 3 hours ago. So they were just created. The user says it's not showing up. 

The most likely cause for a model existing in `ollama list` but "not showing up" in a client: the client caches the model list, or the client queries a different Ollama host (PVE vs Mac), or the client's model picker filters by some criteria.

Let me check: is there a Hermes config that lists which Ollama to use? And is the model perhaps not on pve.local's Oll
