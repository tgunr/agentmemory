---
type: Fact
title: Understanding Hermes AI — Abacus ChatLLM session, 2026-06-13
source: abacus | se
description: Understanding Hermes AI — Abacus ChatLLM session, 2026-06-13
source: abacus | session: abacus:670602b58 | date: 2026-06-13 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: ch
resource: agentmemory://memory/mem_myd5lxwo_4251653e7c46
tags: ["abacus", "conversation", "chatllm", "abacus-session:670602b58", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:34:45.826Z
source: agentmemory
strength: 7
---
# Content

Understanding Hermes AI — Abacus ChatLLM session, 2026-06-13
source: abacus | session: abacus:670602b58 | date: 2026-06-13 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH, OPENAI_GPT5_2, CLAUDE_V4_6_SONNET
raw: ~/data/abacus-export/raw/670602b58.json | transcript: /home/davec/data/abacus-export/normalized/markdown/670602b58.md
record-sha256: dd1d8eb9 9b0951b1 2b39870f f36fa843 3337221e 6d86accc ce83d42f fec239b0 | content-sha256: 836cd9a9 56517836 f2a467b5 ed09df99 013c87de 9d2058e4 262c7a24 fd142372
USER [2026-06-13 05:36:57]: What is Hermes? How is it used? How does it learn?

ASSISTANT [2026-06-13 05:37:09]: ### What is Hermes?

Hermes (specifically **Hermes Agent**) is a prominent open-source, autonomous AI agent developed by **Nous Research**. Released in early 2026, it is designed to move beyond the "amnesia" of standard chatbots by serving as a persistent personal assistant that lives on a user's local machine or server. Unlike stateless models that reset after every session, Hermes is built on the principle of a **"closed learning loop,"** meaning it retains memory, evolves its own capabilities, and adapts its behavior the more a person interacts with it.

It is model-agnostic, meaning it can be powered by various Large Language Models (LLMs) such as those from OpenAI (GPT-4), Anthropic (Claude), or local open-weight models like **Qwen 3.6** or **DeepSeek**. Its popularity surged quickly in 2026 due to its emphasis on privacy, self-improvement, and deep integration with daily communication tools.

---

### How is it Used?

Hermes is used as a highly capable automation and research layer that operates across multiple "surfaces":

*   **Multi-Platform Interaction**: Users typically interact with their Hermes instance through a **Gateway**, which connects the agent to messaging apps like **Telegram, Discord, Slack, and WhatsApp**. This allows you to start a task via your phone and check global progress later via a terminal on your computer.
*   **Autonomous Workflows**: It is frequently used for long-running tasks such as longitudinal research (tracking a topic over weeks), technical debugging, and codebase management. 
*   **Scheduled Automation**: It features a built-in "cron" scheduler that can run tasks on a loop—for example, generating a daily morning news briefing or a weekly audit of a GitHub repository and sending the summary to a private Slack channel.
*   **Parallel Sub-Agents**: For complex requests, Hermes can spawn "sub-agents." It breaks a large problem into smaller pieces, gives each piece to a short-lived, isolated worker, and then synthesizes the results.

---

### How Does it Learn?

Hermes "learns" through three primary mechanisms that create a compounding value loop:

#### 1. Autonomous Skill Creation
This is the most distinctive feature of Hermes. When the agent successfully completes a complex task, it performs a post-execution evaluation. It identifies the winning sequence of logic and tool calls it used and writes a **Skill**—a structured Markdown file. This file acts as a "playbook" for the future. The next time it faces a similar task, it loads that skill first to avoid starting from scratch.

#### 2. Persistent Layered Memory
Hermes uses a tiered memory system to maintain context without bloating the prompt window:
*   **MEMORY.md**: A "cheat sheet" of general facts and project conventions injected into every session.
*   **USER.md**: A deepening psychological and professional model of the user (preferences, technical level, and working style).
*   **SQLite Database**: A massive archive of every turn in every conversation that it can query using full-text search (FTS5) to recall specific details from months prior.

#### 3. Behavioral Refinement (Honcho modeling)
Hermes employs **Honcho dialectic user modeling** to analyze the "vibe" and specific nuances of a user’s feedback. It doesn't just remember *what* you said; it learns *how* you want it to act. An internal "Curator" process also runs periodically to grade the agent's self-created skills—pruning ineffective ones and refining those that consistently lead to successful outcomes.

For technical documentation and setup guides, you can visit the [Official Hermes Agent Website](https://hermes-agent.org/) or the [Nous Research GitHub repository](https://github.com/NousResearch/hermes-agent).

USER [2026-06-13 05:41:56]: How large and how rapidly does the database grow? Can it reside on Linux where I have more storage and RAM and use my Mac as a client?

ASSISTANT [2026-06-13 05:42:30]: ### How large / how fast does Hermes’s SQLite DB grow?

Hermes keeps full session history in a local SQLite database, commonly at `~/.hermes/state.db`, with an FTS5 full‑text index for search ([LumaDock](https://lumadock.com/tutorials/hermes-memory-architecture-explained)).

What that means in practice:

- **Growth is roughly proportional to how much you chat + how much tool output gets logged.** Long tool outputs (web page extracts, logs, etc.) will grow it faster than short Q&A.
- A concrete datapoint from the Hermes docs shows **142 sessions / 3,847 messages** with **“Database size: 12.4 MB”** ([Hermes docs – Sessions](https://hermes-agent.nousresearch.com/docs/user-guide/sessions)). That’s on the order of **a few KB per message** on average (including indexes/metadata).
- A practical rule of thumb from a hands-on breakdown: “**A few KB per turn plus the FTS5 indexes**,” and over “**six months of normal use, expect ~20 to 100 MB**” ([LumaDock](https://lumadock.com/tutorials/hermes-memory-architecture-explained)).

If you’re doing heavy automation/research (lots of scraped text), it can be more; if you mostly use it for short messages, it’ll be less.

**Can you control it?** Yes—because it’s SQLite on disk, you can back it up, vacuum it, or prune old rows (carefully). LumaDock describes querying it directly with `sqlite3` and notes pruning is feasible ([LumaDock](https://lumadock.com/tutorials/hermes-memory-architecture-explained)).

---

### Can the DB live on Linux (big storage/RAM) while you use your Mac as the client?

Yes. The cleanest pattern is:

- **Run Hermes on your Linux box** (that’s where `~/.hermes/` and `state.db` live).
- **Use your Mac only as an interface** via:
  1. **Messaging gateway** (Telegram/Slack/Discord/WhatsApp, etc.) so your Mac is just the chat endpoint, while the agent + DB live on Linux (Hermes describes this “gateway” model on its site: [hermes-agent.org](https://hermes-agent.org/)).
  2. **SSH into Linux** from your Mac and run Hermes in a remote terminal (often inside `tmux`), so again all state stays on Linux.

#### One important caveat (about “client”)
Running Hermes on Linux means it has **Linux-local access** (Linux filesystem, Linux network environment, any Docker/SSH backends you configure there). It **won’t automatically be able to read/write files that only exist on your Mac** unless you explicitly expose them (e.g., mount a shared folder, use git, sync via cloud storage, etc.).

---

### Quick recommendation (most people’s setup)
- Put Hermes + `~/.hermes/` on Linux.
- Enable the gateway so you can message it from macOS.
- Periodically back up `state.db` (plus your skills/memory files) since that’s the compounding value.

If you tell me how you plan to interact (SSH-only vs Telegram/Slack) and whether Hermes needs access to Mac-local files, I can suggest the simplest topology.

USER [2026-06-13 05:45:42]: I do primary development on Mac and also need to use codebases on Linux mounted on Mac with Samba shares.

ASSISTANT [2026-06-13 05:46:03]: Given your setup (primary dev on **Mac**, but the codebases you need are on **Linux** and **mounted on Mac via Samba/SMB**), the main design goal is:

- **Hermes should run where the files “really” live** (Linux), so it has fast, reliable filesystem access.
- You should still be able to **drive it from the Mac** as the “client”.

### Recommended topology (best reliability): Hermes on Linux + you chat/drive from Mac

#### Why this fits your Samba workflow
If the repos are physically on the Linux server and your Mac mounts them via SMB, then:

- Your Mac edits files over SMB.
- Hermes (running on Linux) reads/writes the *same* working tree locally (no SMB in the loop for Hermes).
- You avoid a common failure mode: **SQLite DB or agent state living on an SMB mount** (can cause locking/perf weirdness).

#### How you use it from the Mac
Pick either:
- **SSH + `tmux`** into Linux and interact with Hermes in a terminal, or
- Hermes “gateway” to a chat app (Slack/Telegram/Discord/etc.) so your Mac is just the chat endpoint.

### How to make this smooth with SMB-mounted repos on your Mac

#### 1) Keep Hermes “workspace paths” Linux-native
On Linux, the repo path might be like:
- `/srv/repos/myproject` or `/home/you/repos/myproject`

On macOS, the SMB mount path will look different (e.g. `/Volumes/myproject`).

That’s fine—just make sure when you tell Hermes to open/edit/run things, you refer to **Linux paths**, because Hermes is executing on Linux.

#### 2) Avoid putting Hermes state/database on SMB
Even if it’s tempting to “share” `state.db` to your Mac, don’t put:
- `~/.hermes/state.db`
- skills/memory files
on an SMB mount.

Keep that on the Linux machine’s local disk (or a Linux-native network FS if you really need to relocate it).

#### 3) Decide who runs builds/tests/formatters
You have two viable patterns:

- **Pattern A (cleanest): Linux is source-of-truth for execution**
  - You 

… [3754 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/670602b58.md] …


- Results come back over SSH to Hermes Desktop

This is exactly how most CI systems work — it's reliable and avoids any "which copy is canonical" confusion.

---

### What to configure in Hermes Desktop

1. **Add your Linux box as an SSH target** in Hermes settings (host, user, key path)
2. **Tell Hermes about your project topology** in `USER.md` or via a session prompt, e.g.:
   - "Projects in `~/repos/projectA` build on Linux at `user@linuxbox`"
   - "Projects in `~/repos/projectB` build locally on Mac"
3. **Let Hermes write Skills** for each project's build/test pattern — after the first run it'll remember the right commands and where to run them

---

### One caveat: Hermes Desktop maturity

Hermes Desktop is newer than the CLI version. If you hit a rough edge (missing feature, instability), the **SSH fallback is fully capable** — you'd just run Hermes in a `tmux` session on Linux and interact from your Mac terminal. The `state.db` would then live on Linux, which is fine given your storage situation there.

---

### Summary recommendation

| Component | Where |
|---|---|
| Hermes process | Mac (Desktop app) |
| `state.db` / memory | Mac (`~/.hermes/`) |
| Mac repo clones | Mac |
| Linux repo clones | Linux |
| Mac builds/tests | Run locally by Hermes Desktop |
| Linux builds/tests | Run via Hermes SSH tool on Linux |

Start with Hermes Desktop. If it feels limiting, flip to running Hermes on Linux and SSH-ing in from Mac — the topology is almost identical, just mirrored.
