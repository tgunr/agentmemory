---
type: Fact
title: # Fixing hermes-agent working directory

source: hermes
session_id: 20260729_082
description: # Fixing hermes-agent working directory

source: hermes
session_id: 20260729_082859_a06fab
resource: hermes://session/20260729_082859_a06fab

# Conversation

- **Session ID:** `20260729_082859_a06fab`
resource: agentmemory://memory/mem_mxn2s8q4_a193333aaa47
tags: ["okf", "okf-hermes", "hermes", "/Volumes/AI/agentmemory"]
timestamp: 2026-12-14T09:33:44.510Z
source: agentmemory
strength: 7
---
# Content

# Fixing hermes-agent working directory

source: hermes
session_id: 20260729_082859_a06fab
resource: hermes://session/20260729_082859_a06fab

# Conversation

- **Session ID:** `20260729_082859_a06fab`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-29T13:31:06Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 6
- **CWD:** `/Volumes/AI/agentmemory`
- **Tokens:** 17718 in / 1060 out
- **Est. cost:** $0.0173

---

### 👤 User — 2026-07-29T13:31:07Z

This project "hermes-agent" has the wrong working folder, it should be using ~/.hermes/hermes-agent and not /Volumes/AI/agentmemory

### 🤖 Assistant — 2026-07-29T13:31:29Z

<details><summary>Reasoning</summary>

The user is saying that the current session is running in the wrong working directory. They're saying the project "hermes-agent" should be using `~/.hermes/hermes-agent` and not `/Volumes/AI/agentmemory`.

Looking at my session context, I can see:
- Current working directory: /Volumes/AI/agentmemory
- The workspace root is /Volumes/AI/agentmemory

But the user is saying this should be the hermes-agent project, which lives at `~/.hermes/hermes-agent` (i.e., `/Users/davec/.hermes/hermes-agent`).

From my memory, I know:
- The `ai` profile is for hermes-agent development at /Volumes/AI/hermes-agent
- The user actively develops the hermes-agent repo at /Volumes/AI/hermes-agent on a `local` branch

Wait, but the user is saying it should be `~/.hermes/hermes-agent`. Let me check - my memory says the user develops at `/Volumes/AI/hermes-agent`. But maybe there's a different copy at `~/.hermes/hermes-agent` that's the one they want to work on.

Actually, looking more carefully at the memory:
- "Hermes worktree testing: ~/.local/bin/hermes is a bash wrapper that hardcodes /Users/davec/.hermes/hermes-agent/venv/bin/hermes"

So `~/.hermes/hermes-agent` is the main hermes-agent install. And `/Volumes/AI/hermes-agent` is where they develop it.

But the user is saying the working folder should be `~/.hermes/hermes-agent` not `/Volumes/AI/agentmemory`. 

This seems like the session was started with the wrong working directory. The current working directory is `/Volumes/AI/agentmemory` which is the agentmemory project, not hermes-agent.

I think the user is pointing out that this session's working directory is wrong - it should be pointing to the hermes-agent project, not agentmemory.

I should clarify - do they want me to:
1. Change the working directory for this session to ~/.hermes/hermes-agent?
2. Start a new session with the correct working directory?
3. Something else?

Actually, I can't change the working directory of the current session mid-stream easily. The workspace was set at session start. I should let them know that the session was started with the wrong working directory and suggest they start a new session from the correct location.

Wait - let me re-read. The user says "This project 'hermes-agent' has the wrong working folder". They're saying this session/project context is wrong. The session was started in /Volumes/AI/agentmemory but should have been started in ~/.hermes/hermes-agent (or /Volumes/AI/hermes-agent based on my memory).

I should acknowledge this and explain that the session's working directory was set at startup and I can't change it mid-session. They'd need to start a new session from the correct directory.


</details>

You're right — this session was started with the wrong working directory. It's currently set to `/Volumes/AI/agentmemory` (the agentmemory project), but you're saying it should be `~/.hermes/hermes-agent` (the hermes-agent project).

Unfortunately, the working directory is fixed at session start and I can't change it mid-session. You'll need to start a new session from the correct location.

To do that, either:

1. **From terminal:** `cd ~/.hermes/hermes-agent && hermes chat`
2. **From Hermes desktop:** Open a new chat and navigate to the correct project folder before starting

This will ensure the session picks up the right project context, git state, and workspace settings for hermes-agent development.

### 👤 User — 2026-07-29T13:32:09Z

cd ~/.hermes/herm
