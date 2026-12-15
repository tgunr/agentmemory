---
type: Fact
title: # I keep getting this error:

source: hermes
session_id: local-ca515ec0e18bcef06
description: # I keep getting this error:

source: hermes
session_id: local-ca515ec0e18bcef068b5bf658d14f30cf2892b8282426d432721f169694bb2b4
resource: hermes://session/local-ca515ec0e18bcef068b5bf658d14f30cf2892b8
resource: agentmemory://memory/mem_mx7cd56j_3a5df445a38c
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Software"]
timestamp: 2026-12-03T09:17:38.535Z
source: agentmemory
strength: 7
---
# Content

# I keep getting this error:

source: hermes
session_id: local-ca515ec0e18bcef068b5bf658d14f30cf2892b8282426d432721f169694bb2b4
resource: hermes://session/local-ca515ec0e18bcef068b5bf658d14f30cf2892b8282426d432721f169694bb2b4

# Conversation

- **Session ID:** `local-ca515ec0e18bcef068b5bf658d14f30cf2892b8282426d432721f169694bb2b4`
- **Source:** local
- **Model:** anthropic/claude-opus-4.6
- **Started:** 2026-12-01T16:48:23Z
- **Ended:** 2026-12-03T07:41:03Z
- **Messages:** 9
- **CWD:** `/Volumes/projects/Software`
- **Tokens:** 7 in / 1017 out
- **Est. cost:** $0.7484

---

### 👤 User — 2026-12-01T16:48:45Z

I keep getting this error:
Model switched: satgeze/gemma4-12b-uncensored-1.5m:latest
    Provider: Custom endpoint
    Context: 262,144 tokens
    ⚠ Note: could not reach this Ollama endpoint's `/api/tags` model listing to validate `satgeze/gemma4-12b-uncensored-1.5m:latest`. Hermes will save the model name, but local Ollama model discovery could not verify it.

### 🤖 Assistant — 2026-12-01T16:48:55Z

<details><summary>Reasoning</summary>

The user is getting an error when trying to switch to an Ollama model. The warning says it can't reach the Ollama endpoint's `/api/tags` to validate the model. Let me check the relevant skills and then investigate the configuration.

</details>

**Tool call: skill_view**

```json
{
  "name": "model-switch"
}
```

**Tool call: skill_view**

```json
{
  "name": "local-model-providers"
}
```

### 🤖 Assistant — 2026-12-01T16:49:03Z

<details><summary>Reasoning</summary>

The error is about Hermes not being able to reach the Ollama endpoint's `/api/tags` to validate the model. Let me check the Ollama configuration and connectivity.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -s -o /dev/null -w '%{http_code} %{time_total}s' --max-time 5 http://127.0.0.1:11434/api/tags && echo; curl -s -o /dev/null -w '%{http_code} %{time_total}s' --max-time 5 http://127.0.0.1:11434/api/version && echo"
}
```

**Tool call: terminal**

```json
{
  "command": "hermes config get model.base_url 2>/dev/null; hermes config get model.provider 2>/dev/null; hermes config get model.default 2>/dev/null"
}
```

**Tool call: terminal**

```json
{
  "command": "pgrep -fl ollama"
}
```

### 🤖 Assistant — 2026-12-01T16:49:36Z

<details><summary>Reasoning</summary>

The `/api/tags` endpoint timed out (000 status, 5s), but `/api/version` responded instantly (200, 0.005s). This matches the skill's diagnostic: "Model listing waits on in-flight generations" — `/api/tags` serializes behind active inference. The model is currently running (`ollama run` is active with that model), and `/api/tags` is blocked waiting for the generation to finish.

Also, the model store is on `/Volumes/AI/ollama/.ollama/models/blobs/` which is likely a network/external volume, so `/api/tags` has to enumerate disk and that's slow.
I'm now seeing that the `ollama run` process is still active, so an in-flight generation is probably what's holding up `/api/tags`.



</details>

This is a known Ollama behavior, not a Hermes config problem. Here's what's happening:

1. **`/api/version` responds instantly** (0.005s) — Ollama is healthy
2. **`/api/tags` times out** (5s+, HTTP 000) — this is the endpoint Hermes uses to validate model names

The cause: **`/api/tags` serializes behind active inference**. You have `ollama run satgeze/gemma4-12b-uncensored-1.5m:latest` running right now (PID 99667). While that model is loaded and serving, `/api/tags` blocks until any in-flight generation finishes. Additionally, your model blobs live on `/Volumes/AI/ollama/` — `/api/tags` enumerates that disk, so network/external volume latency compounds it.

**The warning is cosmetic.** Hermes saved the model name and will use it. The model is clearly installed and running — Hermes just couldn't confirm it via the listing endpoint because Ollama was busy.

If you want to suppress it in the future, make sure no active `ollama run` session is generating when you switch models. Or just ignore it — the ⚠ is informational, not an error.
