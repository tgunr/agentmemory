---
type: Fact
title: # Compare Hermes desktop and webapp

source: hermes
session_id: local-0dd90113f2
description: # Compare Hermes desktop and webapp

source: hermes
session_id: local-0dd90113f27d7e4715909806d4d68d9e6ce42e68e0e0b3c8d20665080ccd8cb3
resource: hermes://session/local-0dd90113f27d7e4715909806d4d68d9e
resource: agentmemory://memory/mem_mxua7jb0_bead100d2b87
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-19T10:35:57.778Z
source: agentmemory
strength: 7
---
# Content

# Compare Hermes desktop and webapp

source: hermes
session_id: local-0dd90113f27d7e4715909806d4d68d9e6ce42e68e0e0b3c8d20665080ccd8cb3
resource: hermes://session/local-0dd90113f27d7e4715909806d4d68d9e6ce42e68e0e0b3c8d20665080ccd8cb3

# Conversation

- **Session ID:** `local-0dd90113f27d7e4715909806d4d68d9e6ce42e68e0e0b3c8d20665080ccd8cb3`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T09:39:41Z
- **Ended:** 2026-12-18T10:47:48Z
- **Messages:** 11
- **CWD:** `/Users/davec`
- **Tokens:** 49120 in / 1470 out

---

### 👤 User — 2026-12-18T09:39:44Z

what are the differences between hermes desktop and webapp? Why use one over the other?

### 🤖 Assistant — 2026-12-18T09:39:55Z

**Tool call: web_search**

```json
{
  "query": "Hermes Agent desktop app vs web UI docs nousresearch"
}
```

**Tool call: search_files**

```json
{
  "pattern": "*web*",
  "target": "files",
  "path": "/Users/davec/.hermes/hermes-agent/apps",
  "limit": 30
}
```

### 🤖 Assistant — 2026-12-18T09:40:01Z

**Tool call: search_files**

```json
{
  "pattern": "desktop.md",
  "target": "files",
  "path": "/Users/davec/.hermes/hermes-agent/apps/docs/content/en"
}
```

**Tool call: web_extract**

```json
{
  "urls": [
    "https://hermes-agent.nousresearch.com/docs/user-guide/desktop"
  ]
}
```

### 🤖 Assistant — 2026-12-18T09:40:05Z

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/hermes-agent/apps/docs/content/en/user-guide/desktop.md"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/hermes-agent/apps/docs/content/en/user-guide/multi-connection-desktop.md"
}
```

### 🤖 Assistant — 2026-12-18T09:40:19Z

Both are the same agent and the same workspace UI — the difference is the shell around it.

## What they are

| | **Desktop app** (`hermes desktop`) | **Webapp** (`hermes webapp`) |
|---|---|---|
| Form | Native Electron app, self-contained — runs its own backend | The *same* Desktop workspace, served by the gateway to any browser |
| Access | The machine you're sitting at | Any browser: this box, phone, another computer, over Tailscale/Cloudflare Tunnel/lan |
| Auth | None needed (local) | One-use launch link on loopback; sign-in gate (Nous OAuth, password, OIDC) once bound beyond `127.0.0.1` |
| Native extras | Global shortcuts, always-on-top overlays, OS-window inspection, external-terminal launch, app updater, voice/mic | None of those — they stay in Electron |
| Best for | Working from one machine, full feature set, configuring Web Access | Reaching a running gateway from elsewhere, headless/SSH hosts, working across several machines |

Everything else is shared: same sessions, agents, skills, memory, tools, cron, artifacts, file tree, terminal rail. You can start a chat in one and resume it in the other.

## Why pick one

**Use the Desktop app** when you're on the machine running Hermes and want everything: dictation/live voice, notifications, clipboard paste, global hotkeys, the updater, and the Settings → Web Access panel (which only the native app may change). It's also the only place you can turn the Webapp on for other devices.

**Use the Webapp** when the agent (or your work) is somewhere else:
- From your phone or a second laptop against the gateway on `mini.local`/`pro.local`.
- On a headless box over SSH (run `hermes webapp --no-open` and keep the printed link private).
- To browse sessions, artifacts, git review, or a terminal on a machine without installing anything.
- Because it's the same UI, you lose nothing ergonomically by using the browser version for a given task.

Constraints worth remembering: over plain HTTP on another host, browsers disable the microphone, clipboard reads, notifications and the Agent Screen viewer (use HTTPS via a tunnel/reverse proxy, or SSH-forward to `127.0.0.1:9120`). And a signed-in Webapp user has effectively shell access on the host, so never expose port 9120 without a sign-in provider and TLS.

(Separately, "Hermes Web" on the website is the *cloud* offering: an always-on agent in Nous's infrastructure that keeps working with your laptop closed. That's a different thing from the self-hosted Webapp above.)
