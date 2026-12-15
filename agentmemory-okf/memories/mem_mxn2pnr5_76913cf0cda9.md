---
type: Fact
title: # Fixing environment variable test failures

source: hermes
session_id: 20260716
description: # Fixing environment variable test failures

source: hermes
session_id: 20260716_125137_3fc1a8
resource: hermes://session/20260716_125137_3fc1a8

# Conversation

- **Session ID:** `20260716_125137_3fc
resource: agentmemory://memory/mem_mxn2pnr5_76913cf0cda9
tags: ["okf", "okf-hermes", "hermes", "/Volumes/AI/agentmemory"]
timestamp: 2026-12-14T09:31:44.451Z
source: agentmemory
strength: 7
---
# Content

# Fixing environment variable test failures

source: hermes
session_id: 20260716_125137_3fc1a8
resource: hermes://session/20260716_125137_3fc1a8

# Conversation

- **Session ID:** `20260716_125137_3fc1a8`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-16T17:51:38Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 48
- **CWD:** `/Volumes/AI/agentmemory`
- **Tokens:** 50273 in / 5742 out
- **Est. cost:** $0.0585

---

### 👤 User — 2026-07-16T17:51:38Z

6 pre-existing env-related failures need fixing

### 🤖 Assistant — 2026-07-16T17:51:47Z

<details><summary>Reasoning</summary>

The user wants me to fix 6 pre-existing environment-related test failures. Let me first run the tests to see what's failing.

</details>

**Tool call: terminal**

```json
{
  "command": "cd /Volumes/AI/agentmemory && npm test 2>&1 | tail -80",
  "timeout": 60
}
```

### 🤖 Assistant — 2026-07-16T17:52:02Z

<details><summary>Reasoning</summary>

The user says there are 6 pre-existing env-related failures needing fixing. The test output shows 6 failures in 2 test files:
1. test/observation.test.ts - some file_read observation test
2. test/embedding-provider.test.ts - 5 failures related to embedding provider env handling

The tests are failing because:
- `createEmbeddingProvider()` returns `LocalEmbeddingProvider` even when no API keys are set, when it should return null
- It returns local instead of Gemini/OpenAI when those keys are set
- `OpenAIEmbeddingProvider` doesn't throw when no API key is provided

This suggests the env-related logic is broken. I need to look at the source code and the tests to understand what's happening. There are likely env variables set in the test environment (like OPENAI_API_KEY, GEMINI_API_KEY) that are causing the failures, or the provider code has been changed to default to local.

Let me read the relevant files.

</details>

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/test/embedding-provider.test.ts"
}
```

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/embedding-provider.ts"
}
```

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/test/observation.test.ts",
  "limit": 200
}
```

### 🤖 Assistant — 2026-07-16T17:52:09Z

<details><summary>Reasoning</summary>

The test import is from `../src/providers/embedding/index.js`, not `src/embedding-provider.ts`. The first failure about observation.test.ts isn't a file here; probably the actual failure is different. I need to look at the full test output for the first failure, not just the tail. Also need to read the embedding index and openai providers.

Let me run the full test output and capture the failure names, and read the provider files.

</details>

**Tool call: terminal**

```json
{
  "command": "cd /Volumes/AI/agentmemory && npm test 2>&1 | grep -E \"FAIL|✓|✗\" | head -60",
  "timeout": 60
}
```

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/providers/embedding/index.ts"
}
```

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/providers/embedding/openai.ts"
}
```

**Tool call: search_files**

```json
{
  "pattern": "observation",
  "path": "/Volumes/AI/agentmemory/test",
  "output_mode": "files_only"
}
```

### 🤖 Assistant — 2026-07-16T17:52:23Z

**Tool call: search_files**

```json
{
  "pattern": "obs\\.type|obs\\.title|obs\\.files|file_read|ObservationType",
  "target": "content",
  "path": "/Volumes/AI/agentmemory/test",
  "file_glob": "*.test.ts",
  "limit": 50
}
```

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/config.ts",
  "limit": 200
}
```

### 🤖 Assistant — 2026-07-16T17:52:29Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/test/auto-compress.test.ts",
  "offset": 100,
  "limit": 120
}
```

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/config.ts",
  "offset": 197,
  "limit": 150
}
```

### 🤖 Assistant — 2026-07-16T17:52:33Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/functions/observe.ts"
}
```

**Tool call: read_file**

```json
{
  "path":
