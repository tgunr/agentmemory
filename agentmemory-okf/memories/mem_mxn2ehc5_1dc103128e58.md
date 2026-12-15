---
type: Fact
title: # Commit message for Hermes skill updates

source: hermes
session_id: 20260801_1
description: # Commit message for Hermes skill updates

source: hermes
session_id: 20260801_113143_0431f2
resource: hermes://session/20260801_113143_0431f2

# Conversation

- **Session ID:** `20260801_113143_0431f
resource: agentmemory://memory/mem_mxn2ehc5_1dc103128e58
tags: ["okf", "okf-hermes", "hermes", "/"]
timestamp: 2026-12-14T09:34:31.434Z
source: agentmemory
strength: 7
---
# Content

# Commit message for Hermes skill updates

source: hermes
session_id: 20260801_113143_0431f2
resource: hermes://session/20260801_113143_0431f2

# Conversation

- **Session ID:** `20260801_113143_0431f2`
- **Source:** cli
- **Model:** kilo-auto/efficient
- **Started:** 2026-08-01T16:31:48Z
- **Ended:** 2026-08-01T16:32:15Z
- **Messages:** 6
- **CWD:** `/`
- **Tokens:** 22758 in / 381 out
- **Est. cost:** $0.0174

---

### 👤 User — 2026-08-01T16:31:48Z

Write a single concise git commit message (one line, ≤72 chars) summarizing these changes.
Use conventional-commits style if it fits (e.g. "chore:", "fix:", "feat:"). Be specific, not generic.

Repository: .hermes
Files changed:
- config.yaml
- skills/.bundled_manifest
- skills/software-development/plan/SKILL.md

Diff stat:


Diff (truncated):


Reply with ONLY the commit message line, nothing else.

### 🤖 Assistant — 2026-08-01T16:31:56Z

<details><summary>Reasoning</summary>

The user wants me to look at the actual changes in the repo to write a commit message. Let me check the git diff to see what changed.

</details>

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/.hermes && git diff --stat && echo \"---\" && git diff"
}
```

### 🤖 Assistant — 2026-08-01T16:32:07Z

<details><summary>Reasoning</summary>

The git diff only shows a hermes-agent submodule update, but the user said the changed files are config.yaml, skills/.bundled_manifest, and skills/software-development/plan/SKILL.md. Let me check those specifically.

</details>

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/.hermes && git diff HEAD -- config.yaml skills/.bundled_manifest skills/software-development/plan/SKILL.md 2>/dev/null; echo \"===CACHED===\"; git diff --cached --stat 2>/dev/null"
}
```

### 🤖 Assistant — 2026-08-01T16:32:15Z

<details><summary>Reasoning</summary>

Let me analyze the changes:

1. config.yaml: Added qwen3 128k model variants to ollama provider, and added a new llamacpp provider (local llama.cpp server)
2. skills/.bundled_manifest: Updated skill manifest - removed some skills (audiocraft, heartmula, jupyter-live-kernel→renamed, petdex, segment-anything-model, yuanbao), updated plan and inspecting-hermes-desktop-dom
3. skills/software-development/plan/SKILL.md: Simplified the plan skill description

The dominant theme is config changes (adding qwen3 128k variants and a llamacpp provider) plus skill manifest/bundled updates. The biggest substantive change is config.yaml adding providers/models. The skill changes are manifest bookkeeping.

Let me write a concise commit message.

</details>

chore(config): add qwen3 128k variants and llamacpp provider, update skill manifest
