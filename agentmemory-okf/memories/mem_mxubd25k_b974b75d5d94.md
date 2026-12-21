---
type: Fact
title: # Update Hermes Desktop to v1.0.3

source: hermes
session_id: local-af2d60a8feee
description: # Update Hermes Desktop to v1.0.3

source: hermes
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
resource: hermes://session/local-af2d60a8feee2b8ff95c7d61a4629934bb
resource: agentmemory://memory/mem_mxubd25k_b974b75d5d94
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/hermes-agent"]
timestamp: 2026-12-19T11:08:16.151Z
source: agentmemory
strength: 7
---
# Content

# Update Hermes Desktop to v1.0.3

source: hermes
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
resource: hermes://session/local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411

# Conversation

- **Session ID:** `local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411`
- **Source:** local
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-13T17:10:32Z
- **Messages:** 173
- **CWD:** `/Users/davec/.hermes/hermes-agent`
- **Tokens:** 4080185 in / 29324 out
- **Est. cost:** $-4019576.0000

---

### 👤 User — 2026-12-13T17:11:23Z

update hermes desktop to v1.0.3

### 🤖 Assistant — 2026-12-13T17:11:30Z

<details><summary>Reasoning</summary>

The user wants to update Hermes desktop to v1.0.3. I'm working in the hermes-agent repo. The hermes-desktop skill is relevant — load it.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-desktop"
}
```

### 🤖 Assistant — 2026-12-13T17:11:36Z

<details><summary>Reasoning</summary>

The skill covers "Upgrading to an upstream release tag" — v1.0.3. I'm on... wait, memory says hermes-agent on mini is live branch `local`, main is upstream lineage. But this session is on /Users/davec/.hermes/hermes-agent on macOS (pro? host: macOS 27.0). The workspace says branch main → origin/main. The skill says: fetch upstream tags, check tag v1.0.3, backup branch, reset --hard vX.Y.Z on main, then hermes update. But also the local build restore script.

Let me check the environment first.

</details>

**Tool call: terminal**

```json
{
  "command": "git status --short && git branch --show-current && git remote -v | head -5 && git tag -l 'v1.0.3'"
}
```

### 🤖 Assistant — 2026-12-13T17:11:41Z

<details><summary>Reasoning</summary>

Tag exists locally? `git tag -l 'v1.0.3'` returned v1.0.3. Working tree clean, branch main. Check if local main has local-only commits vs upstream tag.

</details>

**Tool call: terminal**

```json
{
  "command": "git fetch upstream --tags 2>&1 | tail -2; git log --oneline main..v1.0.3 | head; echo ---; git log --oneline v1.0.3..main | head; echo ---; git describe --tags main"
}
```

### 🤖 Assistant — 2026-12-13T17:11:47Z

<details><summary>Reasoning</summary>

Local main has local-only commits (10+ shown). The skill says: reset --hard v1.0.3 on main would discard local commits — but the skill says local-only commits live on other branches but tag the base anyway. Wait — here local main itself has commits not in v1.0.3. Memory says: "Git in ~/.hermes/hermes-agent: patch stack — local `main` = upstream HEAD + personal commits; branch.main.rebase=true". So we can't just reset --hard; local commits would be lost. Better: rebase local commits onto v1.0.3? That's the patch-stack model: main = upstream + personal commits, rebased onto new upstream.

So the right move: `git rebase v1.0.3` on main, backup branch first. Then `hermes update`? Actually the skill's upgrade path says reset --hard on the branch hermes update expects. But here main has personal commits — rebasing preserves them. Let me check how many local commits: git log --oneline v1.0.3..main | wc -l.

</details>

**Tool call: terminal**

```json
{
  "command": "git log --oneline v1.0.3..main | wc -l; git log --oneline v1.0.3..main | tail -20"
}
```

### 🤖 Assistant — 2026-12-13T17:11:53Z

<details><summary>Reasoning</summary>

15 local commits on main. The patch-stack model: rebase onto v1.0.3. Create backup branch first, then rebase.

</details>

**Tool call: terminal**

```json
{
  "command": "git branch backup/pre-1.0.3-$(date +%Y%m%d) main && git rebase v1.0.3 2>&1 | tail -15"
}
```

### 🤖 Assistant — 2026-12-13T17:11:57Z

<details><summary>Reasoning</summary>

Backup exists from earlier? Check what it points to.

</details>

**Tool call: terminal**

```json
{
  "command": "git log --oneline -1 backup/pre-1.0.3-20261213; git rev-parse main backup/pre-1.0.3-20261213"
}
```

### 🤖 Assistant — 2026-12-13T17:12:06Z

<details><summary>Reasoning</summary>

Backup exists and points at current main — fine (probably from an earlier attempt today). Rebase onto v1.0.3.

</details>

**Tool call: terminal**

```json
{
  "command": "git rebase v1.0.3 2>&1 | tail -15"
}
```

### 🤖
