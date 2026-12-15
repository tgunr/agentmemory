---
type: Fact
title: # Verify mini version 1.0.3 update

source: hermes
session_id: 20261213_093525_7
description: # Verify mini version 1.0.3 update

source: hermes
session_id: 20261213_093525_713bd6
resource: hermes://session/20261213_093525_713bd6

# Conversation

- **Session ID:** `20261213_093525_713bd6`
- **
resource: agentmemory://memory/mem_mxn308kh_7009c2ed787d
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Desktop"]
timestamp: 2026-12-14T09:39:57.111Z
source: agentmemory
strength: 7
---
# Content

# Verify mini version 1.0.3 update

source: hermes
session_id: 20261213_093525_713bd6
resource: hermes://session/20261213_093525_713bd6

# Conversation

- **Session ID:** `20261213_093525_713bd6`
- **Source:** desktop
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-13T15:35:26Z
- **Ended:** 2026-12-13T20:44:18Z
- **Messages:** 31
- **CWD:** `/Users/davec/Desktop`
- **Tokens:** 42316 in / 9046 out

---

### 👤 User — 2026-12-13T15:35:26Z

check that mini is up to date with version 1.0.3

### 🤖 Assistant — 2026-12-13T15:35:37Z

<details><summary>Reasoning</summary>

The user wants me to check that "mini" is up to date with version 1.0.3. Mini is mini.local — the Hermes agent runtime machine. Version 1.0.3 of what? Probably Hermes Agent? Let me check. Memory says: Hermes 2-Mac: viewer=pro.local (GUI); agent runtime on mini.local. hermes-agent on mini: live branch is `local`... but also memory says Git in ~/.hermes/hermes-agent: patch stack — local `main` = upstream HEAD + personal commits; Old `local` branch retired.

Version 1.0.3 — could be hermes-agent version. Let me check mini's installed version and compare.

Let me do this via SSH to mini.local. Batch: check installed version (pip show / hermes --version), git describe on ~/.hermes/hermes-agent, and possibly the desktop app.

Let me first check what machine this is — we're on pro.local? Memory says viewer=pro.local (GUI); agent runtime on mini.local. Current host is macOS 27.0, user davec, cwd /Users/davec/Desktop. Probably pro.local. So ssh mini.local.

Let's run commands.

</details>

**Tool call: terminal**

```json
{
  "command": "ssh mini.local 'hostname; which hermes; hermes --version 2>&1 | tail -3; echo \"---pip---\"; pip show hermes-agent 2>/dev/null | head -5; echo \"---git---\"; cd ~/.hermes/hermes-agent 2>/dev/null && git describe --tags --always 2>&1; git log -1 --format=\"%H %d %ci %s\" 2>&1; git status -sb 2>&1 | head -5' 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "ssh mini.local 'ls -ld ~/.hermes/hermes-agent 2>/dev/null; echo \"---tags---\"; cd ~/.hermes/hermes-agent 2>/dev/null && git tag --sort=-v:refname 2>&1 | head -15; echo \"---branches---\"; git branch -vv 2>&1 | head -20' 2>&1"
}
```

### 🤖 Assistant — 2026-12-13T15:35:46Z

<details><summary>Reasoning</summary>

Mini's repo: main at 97b7187a78, dated 2026-11-15. There's a backup/pre-1.0.3-20261213 branch created today. So mini is NOT at 1.0.3. Let's check what 1.0.3 is — where does it live? Probably on pro.local (this machine) or in the desktop app. Let's check this machine's repo and whether tags v1.0.3 exist upstream.

Let me check locally (pro) for the version, and fetch remote tags on mini.

</details>

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent 2>/dev/null && { echo \"=== PRO repo ===\"; git log -1 --format=\"%H %d %ci %s\"; git describe --tags --always; echo \"--- tags 1.0.x ---\"; git tag --sort=-v:refname | grep -i \"1\\.0\" | head -20; echo \"--- branches ---\"; git branch -vv | head -25; } 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent && echo \"=== version files (pro) ===\"; grep -rn \"version\" pyproject.toml 2>/dev/null | head -10; echo \"--- desktop pkg ---\"; grep -n '\"version\"' apps/desktop/package.json 2>/dev/null | head -3; echo \"--- remotes ---\"; git remote -v"
}
```

### 🤖 Assistant — 2026-12-13T15:36:00Z

<details><summary>Reasoning</summary>

Interesting — both pro and mini appear to be the SAME machine? Wait, the first ssh mini.local returned "Mini.local" hostname but then `git log` in ~/.hermes/hermes-agent gave the same commit and branches as pro. Actually the second command `ssh mini.local 'ls -ld ~/.hermes/hermes-agent'` returned Dec 13 09:31 date — and local pro also has identical branches. Hmm, but pro's cwd... Actually the first command output shows `backup/pre-1.0.3-20261213` on mini too. So both machines have the same repo state? That's suspicious. Maybe ~/.hermes is synced, or maybe ssh mini.local actually connects to... let me check hostname properly. The first output said "Mini.local". But `hermes 
