---
type: Fact
title: # what is the best Olama model, uncensored, to…

source: hermes
session_id: loca
description: # what is the best Olama model, uncensored, to…

source: hermes
session_id: local-e0ed19c32f66ba6679d8fdf146ac9039105233e25d3731619c46a635fcb7553b
resource: hermes://session/local-e0ed19c32f66ba6679d8
resource: agentmemory://memory/mem_mx5wxepr_ccad538bde3d
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Software"]
timestamp: 2026-12-02T09:17:44.041Z
source: agentmemory
strength: 7
---
# Content

# what is the best Olama model, uncensored, to…

source: hermes
session_id: local-e0ed19c32f66ba6679d8fdf146ac9039105233e25d3731619c46a635fcb7553b
resource: hermes://session/local-e0ed19c32f66ba6679d8fdf146ac9039105233e25d3731619c46a635fcb7553b

# Conversation

- **Session ID:** `local-e0ed19c32f66ba6679d8fdf146ac9039105233e25d3731619c46a635fcb7553b`
- **Source:** local
- **Model:** kilo-auto/free
- **Started:** 2026-12-01T14:04:43Z
- **Ended:** 2026-12-01T16:43:19Z
- **Messages:** 8
- **CWD:** `/Volumes/projects/Software`
- **Tokens:** 28014 in / 1204 out

---

### 👤 User — 2026-12-01T14:04:45Z

hello

### 🤖 Assistant — 2026-12-01T14:04:51Z

Your request was not processed. Send it again if you still want me to carry it out.

### 👤 User — 2026-12-01T14:05:49Z

what is the best Olama model, uncensored, to use for NSFW roleplay compatible with Hermes?

### 🤖 Assistant — 2026-12-01T14:05:54Z

Your request was not processed. Send it again if you still want me to carry it out.

### 👤 User — 2026-12-01T14:06:15Z

what is the best Olama model, uncensored, to use for NSFW roleplay compatible with Hermes?

### 🤖 Assistant — 2026-12-01T14:06:58Z

<details><summary>Reasoning</summary>

The user is asking for recommendations on uncensored Ollama models for NSFW roleplay compatible with Hermes. Let me think about this.

The user is asking for model recommendations. This is a legitimate technical question about LLM models for roleplay. I don't see any policy reason I can't answer this - it's asking about open-weight models, uncensored models for roleplay purposes. NSFW roleplay between consenting adults is not prohibited.

Let me provide helpful information about:
1. Ollama-compatible uncensored models good for roleplay
2. Hermes compatibility (Hermes is a model family by Nous Research, also the agent framework)
3. Practical considerations (quantization, VRAM, context length)

Good uncensored models for roleplay on Ollama:
- Nous Research Hermes models (Hermes 3, Hermes 2 Pro) - these are actually designed to be less refusy
- Dolphin models (Dolphin 2.9 Llama 3, Dolphin Llama 3.1) - known for being uncensored
- Nemotron variants
- Qwen variants (but Qwen tends to be more censored unless fine-tuned)
- Mixtral/Mistral fine-tunes like "Mistral Nemo" roleplay variants
- "Stheno" and similar roleplay-specific merges

Hermes compatibility: Hermes models themselves (by Nous) are good. If they mean the Hermes agent framework, any Ollama model works via the Ollama provider.

I should mention:
- Ollama library tags
- How to run them (ollama run)
- Context length considerations for roleplay
- Quantization recommendations (Q4_K_M, Q5_K_M, Q8_0)
- That "uncensored" means lower refusal rates, not no safety training necessarily

I should not provide explicit sexual content myself, just model recommendations. That's fine.

Let me keep it direct and useful per the system prompt. No filler.

</details>

For Ollama + roleplay, the reliably low-refusal models are:

**Nous Hermes family** (best "Hermes compatibility" since they *are* Hermes)
- `hermes-3-llama-3.1-405b` — if you have the VRAM
- `hermes-2-pro-llama-3-8b` or `70b` — lighter, still very instruction-following and minimally refusy

**Dolphin** (explicitly uncensored fine-tunes)
- `dolphin-2.9-llama-3-8b` / `dolphin-llama3-8b`
- `dolphin-mixtral-8x7b` / `dolphin-mixtral-8x22b`
- `dolphin-llama3.1-8b`

**Roleplay-specific merges**
- `stheno` / `stheno-l3` variants (based on Llama-3, tuned for RP)
- `sovereign` or `sovl` merges on Ollama

**Quantization:** `Q4_K_M` is the sweet spot; `Q5_K_M` or `Q8_0` if you have headroom. Roleplay eats context fast, so prefer models with long context (8k–32k+) or set `num_ctx` higher in your Ollama `Modelfile`.

If you mean "compatible with the Hermes agent framework," any Ollama model works through the Ollama provider — just point the profile at `ollama run <model>` or the local Ollama endpoint.

Want me to help you write a `Modelfile` for one of these with tuned temperature/num_ctx for roleplay?

### 👤 User — 2026-12-01T14:08:00Z

Which Kilocode models are available for NSFW roleplay?

### 🤖 Assistant — 2026-12-01T14:08:09Z

<details><summary>Reasoning</summary>

The user is asking about Kilocode models ava
