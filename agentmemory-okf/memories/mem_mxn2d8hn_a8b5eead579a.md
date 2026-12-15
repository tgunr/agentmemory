---
type: Fact
title: # Add cost counter to Hermes

source: hermes
session_id: 20260721_060848_6cb7c8

description: # Add cost counter to Hermes

source: hermes
session_id: 20260721_060848_6cb7c8
resource: hermes://session/20260721_060848_6cb7c8

# Conversation

- **Session ID:** `20260721_060848_6cb7c8`
- **Source
resource: agentmemory://memory/mem_mxn2d8hn_a8b5eead579a
tags: ["okf", "okf-hermes", "hermes", "/Volumes/AI/agentmemory"]
timestamp: 2026-12-14T09:32:43.107Z
source: agentmemory
strength: 7
---
# Content

# Add cost counter to Hermes

source: hermes
session_id: 20260721_060848_6cb7c8
resource: hermes://session/20260721_060848_6cb7c8

# Conversation

- **Session ID:** `20260721_060848_6cb7c8`
- **Source:** tui
- **Model:** stepfun/step-3.7-flash:free
- **Started:** 2026-07-21T11:08:48Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 390
- **CWD:** `/Volumes/AI/agentmemory`
- **Tokens:** 773050 in / 30764 out

---

### 👤 User — 2026-07-21T11:08:48Z

I want to add a counter to the bottom of the Hermes that indicates the current cost if I'm using a paid model

### 🤖 Assistant — 2026-07-21T11:08:59Z

<details><summary>Reasoning</summary>

The user wants to add a cost counter to the bottom of the Hermes UI (desktop app) that shows the current cost when using a paid model. This is about modifying the Hermes Agent desktop GUI application itself, not the agentmemory project.

Let me think about this:
1. This is a feature request for the Hermes desktop app
2. It needs to track token usage and cost
3. It should display in the UI

First, I should look at the Hermes agent codebase to understand the architecture, especially around:
- How models/providers are configured
- How token usage is tracked (if at all)
- The UI structure (likely Electron or similar)
- Where status bars / bottom indicators are rendered

I need to check the Hermes docs and then explore the codebase at /Volumes/AI/hermes-agent based on the user's profile.

Let me start by:
1. Loading the hermes-agent skill for context
2. Looking at the project structure
3. Finding relevant files for UI, model usage tracking, and cost calculation

Since the user wants me to build this, I should first understand what's available and then implement it.

Let me start with skill_view for hermes-agent and exploring the codebase.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

**Tool call: terminal**

```json
{
  "command": "cd /Volumes/AI/hermes-agent && find . -maxdepth 2 -type f \\( -name \"*.ts\" -o -name \"*.tsx\" -o -name \"*.js\" -o -name \"*.json\" -o -name \"*.md\" \\) | head -80"
}
```

### 🤖 Assistant — 2026-07-21T11:09:13Z

<details><summary>Reasoning</summary>

The user is asking about adding a counter to the bottom of Hermes that shows the current cost if they're using a paid model. This is about the Hermes Agent TUI/CLI interface.

I need to figure out where the Hermes source code actually is. The workspace says the current working directory is /Volumes/AI/agentmemory, but the user is asking about Hermes. Let me search for the Hermes repo. The skill mentions `~/.hermes/hermes-agent/` as the source code location, but the user is actively developing it at `/Volumes/AI/hermes-agent` according to the USER PROFILE memory. However, the terminal command failed because that path doesn't exist in this session.

Wait, the session workspace says:
- Root: /Volumes/AI/agentmemory
- Active Hermes profile: ai

But the user memory says they develop hermes-agent at /Volumes/AI/hermes-agent. Let me check if it exists elsewhere or if we need to work from the installed location.

Actually, looking at the AGENTS.md context in the prompt, it says "Project Context" and then lists the project as package.json, tsconfig.json with pnpm/npm, verify with pnpm run test. Wait - that's for agentmemory! But the user's question is about Hermes itself.

Let me re-read: The user says "I want to add a counter to the bottom of the Hermes that indicates the current cost if I'm using a paid model"

This is about modifying Hermes Agent itself to show a cost counter in the TUI. I need to find where the Hermes source code is.

Let me search for it. The skill says source is at `~/.hermes/hermes-agent/`. Let me check that, and also look for the TUI code. Hermes TUI is likely using Ink (React for CLI) based on the skill mentioning "Ink TUI".

Actually, I should look at what's installed or where the source is. Let me search.

</details>

**Tool call: terminal**

```json
{
  "command": "ls -la /Users/davec/.hermes/hermes-agent 2>/dev/null || echo \"NOT FOUND\"; ls -la /Volumes/AI/hermes-agent 2>/dev/null || echo \"NOT F
