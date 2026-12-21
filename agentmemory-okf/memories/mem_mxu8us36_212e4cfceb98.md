---
type: Fact
title: # Fix Jev request 401 authentication error

source: hermes
session_id: 20261009_
description: # Fix Jev request 401 authentication error

source: hermes
session_id: 20261009_052405_0c4cd4
resource: hermes://session/20261009_052405_0c4cd4

# Conversation

- **Session ID:** `20261009_052405_0c4c
resource: agentmemory://memory/mem_mxu8us36_212e4cfceb98
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-19T09:58:03.890Z
source: agentmemory
strength: 7
---
# Content

# Fix Jev request 401 authentication error

source: hermes
session_id: 20261009_052405_0c4cd4
resource: hermes://session/20261009_052405_0c4cd4

# Conversation

- **Session ID:** `20261009_052405_0c4cd4`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-10-09T10:24:10Z
- **Ended:** 2026-10-09T10:25:22Z
- **Messages:** 11
- **CWD:** `/Users/davec`
- **Tokens:** 32363 in / 1950 out
- **Est. cost:** $-29056.0000

---

### 👤 User — 2026-10-09T10:24:10Z

🗜️ Compacting context — summarizing earlier conversation so I can continue...
error: Jev request failed (401): {"detail":{"error_type":"authentication_error","message":"Cannot authenticate with the server. Please check your API key and try again."}}

### 🤖 Assistant — 2026-10-09T10:24:20Z

<details><summary>Reasoning</summary>

The user's message is odd — it looks like a compaction notice plus an error: "Jev request failed (401)... authentication_error". This seems to be a system-level error message about an API key failing. Actually it appears the user pasted an error.

Let me interpret: The compaction attempt failed with a 401 authentication error for "Jev" request. The user likely wants help diagnosing. Possibly this relates to the Kilo provider ("kilo-auto/efficient" model, provider kilocode) or an inference config.

Given memory: hermes-cron-troubleshooting, hermes-config-audit skills. The error "Jev request failed (401)" — maybe "Jev" is a Hermes internal thing? Hmm. Possibly a compaction summarizer model request. "Jev" could be a typo/name of a model or an internal component.

Actually, likely this is a context-compression request to an "efficient" model remote that failed auth. The practical thing: tell the user what's happening and offer to check config/API key.

But careful: don't guess. Let me ask a focused question? Or investigate quickly. The user pasted an error with no explicit question. The best action: investigate the likely culprit — the model provider auth for the compaction/summarizer. Let me check Hermes config inference settings.

Given token discipline, I should do a small amount of investigation: check config for the summarizer/compaction model and the API key presence.

Let me look at skill hermes-cron-troubleshooting (inference-config drift) and hermes-config-audit. Quick reads.

Actually maybe "Jev" is a real model name. Hmm, "Jev" — Hermes uses "nous" models... Could be a garbled "Jev" = "J ev"? Let's search config.

Plan: read ~/.hermes/config.yaml inference section, and search for "jev" across ~/.hermes.

Let me batch: search_files for "jev" in ~/.hermes (case-insensitive), and read the config.

Careful with reading a possibly large config: read_file with limit.

Let's do it.

</details>

**Tool call: search_files**

```json
{
  "pattern": "(?i)jev",
  "path": "/Users/davec/.hermes",
  "limit": 40
}
```

**Tool call: search_files**

```json
{
  "pattern": "(?i)(compress|compact|summar)",
  "path": "/Users/davec/.hermes/config.yaml",
  "context": 3,
  "limit": 40
}
```

### 🤖 Assistant — 2026-10-09T10:24:26Z

<details><summary>Reasoning</summary>

Good — there's already a skill reference `/Users/davec/.hermes/skills/api-key-testing/references/typesafe-jev.md` documenting exactly this. The 401 is because JEVMODEL_API_KEY hits api.typesafe.ai by design. Let me read the config around line 178 to see the engine setup, and read the reference file fully.

Also check the env file for keys.

</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/skills/api-key-testing/references/typesafe-jev.md"
}
```

**Tool call: read_file**

```json
{
  "limit": 30,
  "offset": 160,
  "path": "/Users/davec/.hermes/config.yaml"
}
```

### 🤖 Assistant — 2026-10-09T10:24:36Z

<details><summary>Reasoning</summary>

So config: `context.engine: fast-jev`. But also `compression.model: kilo-auto/efficient` / provider kilocode. Wait — the error says "Jev request failed (401)". Which engine handles compaction? The `context.engine: fast-jev` is the context engine. Hmm, but the compaction summary message was "Compacting context — summarizing earlier conversation". The error "Jev requ
