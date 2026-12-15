---
type: Fact
title: # Update Hermes desktop to 1.0.3

source: hermes
session_id: 20261213_084704_10f
description: # Update Hermes desktop to 1.0.3

source: hermes
session_id: 20261213_084704_10fa10
resource: hermes://session/20261213_084704_10fa10

# Conversation

- **Session ID:** `20261213_084704_10fa10`
- **So
resource: agentmemory://memory/mem_mxn304h8_9caa0b9451f7
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Desktop"]
timestamp: 2026-12-14T09:39:51.243Z
source: agentmemory
strength: 7
---
# Content

# Update Hermes desktop to 1.0.3

source: hermes
session_id: 20261213_084704_10fa10
resource: hermes://session/20261213_084704_10fa10

# Conversation

- **Session ID:** `20261213_084704_10fa10`
- **Source:** desktop
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-13T14:47:05Z
- **Ended:** 2026-12-13T20:44:18Z
- **Messages:** 38
- **CWD:** `/Users/davec/Desktop`
- **Tokens:** 60519 in / 4485 out
- **Est. cost:** $-28925.0000

---

### 👤 User — 2026-12-13T14:47:05Z

Update hermes desktop to version 1.0.3 to use the new UI.

### 🤖 Assistant — 2026-12-13T14:48:12Z

<details><summary>Reasoning</summary>

The user wants to update Hermes desktop to 1.0.3. Load hermes-desktop skill.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-desktop"
}
```

### 🤖 Assistant — 2026-12-13T14:48:13Z

<details><summary>Reasoning</summary>

User wants update hermes desktop to 1.0.3. Likely `hermes update`? Check current version and what 1.0.3 is.

</details>

**Tool call: terminal**

```json
{
  "command": "hermes --version 2>&1; ls -la /Applications/Hermes.app 2>&1 | head -2; cat ~/.hermes/desktop-build-stamp.json 2>&1"
}
```

### 🤖 Assistant — 2026-12-13T14:48:16Z

<details><summary>Reasoning</summary>

"Update hermes desktop to version 1.0.3 to use the new UI." This host is viewer (pro.local? actually cwd /Users/davec, this seems to be... memory says viewer=pro.local). Local build is custom. Check what 1.0.3 means — maybe a released desktop version. Check `hermes update` or GitHub releases.

</details>

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent && git log --oneline -3 && cat apps/desktop/package.json | grep '\"version\"' && git fetch origin --tags 2>&1 | tail -5; git tag | sort -V | tail -5"
}
```

### 🤖 Assistant — 2026-12-13T14:48:19Z

<details><summary>Reasoning</summary>

No v1.0.3 tag locally. Maybe releases on GitHub. Check gh release list.

</details>

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent && git remote -v && gh release list --limit 10 2>&1 | head -20"
}
```

### 🤖 Assistant — 2026-12-13T14:48:21Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent && gh release list --repo NousResearch/hermes-agent --limit 10 2>&1 | head"
}
```

### 🤖 Assistant — 2026-12-13T14:48:23Z

<details><summary>Reasoning</summary>

gh unauthorized. Use web_search or web_extract for releases.

</details>

**Tool call: web_search**

```json
{
  "limit": 5,
  "query": "NousResearch hermes-agent desktop release 1.0.3"
}
```

### 🤖 Assistant — 2026-12-13T14:48:25Z

<details><summary>Reasoning</summary>

User wants to update desktop to 1.0.3 for the new UI. Local checkout is a git install at v0.22.5-ish upstream 97b7187 — way behind; local has local-only commits. `hermes update` would ff-only... but local branch `main` = upstream + personal commits; rebase may conflict. This is risky. Also the local app is a local build with local-only features; updating via `hermes update` will wipe local build and replace with upstream prebuilt — known pitfall. The user asked to update to 1.0.3 to use new UI. Presumably wants official 1.0.3.

This machine — which host? cwd /Users/davec, this is likely pro.local (viewer). Memory says hermes-agent on mini is on `local` branch; here it's `main` with rebase=true. Let me check status and how far behind.

</details>

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent && git status -sb && git log --oneline origin/main..HEAD | head -20 && echo --- && git fetch upstream --tags 2>&1 | tail -3; git rev-list --count HEAD..upstream/main 2>&1"
}
```

### 🤖 Assistant — 2026-12-13T14:48:29Z

<details><summary>Reasoning</summary>

27,384 commits behind upstream/main?! Interesting — this checkout is ancient (Sep 2026 build). Local branch main == origin/main (tgunr fork), but upstream has moved massively. `hermes update` does its own thing. The safest path per skill: run `hermes update` — but it will replace local desktop build with upstream prebuilt, wiping local-only features. But user explicitly wants the new UI (1.0.3). Local desktop is a de
