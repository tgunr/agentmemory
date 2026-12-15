---
type: Fact
title: # Troubleshoot Hermes desktop version discrepancy

source: hermes
session_id: lo
description: # Troubleshoot Hermes desktop version discrepancy

source: hermes
session_id: local-09a88c3af84e95e5526b8b90dfbada3e5b2846896001c12df51ef56f7e5905da
resource: hermes://session/local-09a88c3af84e95e552
resource: agentmemory://memory/mem_mxom8kiq_270db3323647
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-15T11:26:04.636Z
source: agentmemory
strength: 7
---
# Content

# Troubleshoot Hermes desktop version discrepancy

source: hermes
session_id: local-09a88c3af84e95e5526b8b90dfbada3e5b2846896001c12df51ef56f7e5905da
resource: hermes://session/local-09a88c3af84e95e5526b8b90dfbada3e5b2846896001c12df51ef56f7e5905da

# Conversation

- **Session ID:** `local-09a88c3af84e95e5526b8b90dfbada3e5b2846896001c12df51ef56f7e5905da`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-14T17:03:46Z
- **Ended:** 2026-12-14T18:35:29Z
- **Messages:** 13
- **CWD:** `/Users/davec`
- **Tokens:** 30442 in / 2657 out
- **Est. cost:** $0.0055

---

### 👤 User — 2026-12-14T17:03:49Z

This hermes desktop does not look like v1.0.3

### 🤖 Assistant — 2026-12-14T17:03:59Z

**Tool call: terminal**

```json
{
  "command": "ls -d /Applications/Hermes*.app ~/Applications/Hermes*.app 2>/dev/null; for a in /Applications/Hermes*.app ~/Applications/Hermes*.app; do [ -d \"$a\" ] && echo \"== $a\" && /usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' \"$a/Contents/Info.plist\" 2>/dev/null && /usr/libexec/PlistBuddy -c 'Print :CFBundleVersion' \"$a/Contents/Info.plist\" 2>/dev/null; done"
}
```

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent 2>/dev/null && git branch --show-current && git log --oneline -3 && echo \"--- desktop pkg version\" && grep -m3 '\"version\"' apps/desktop/package.json 2>/dev/null; ls -lt apps/desktop/release 2>/dev/null | head"
}
```

### 🤖 Assistant — 2026-12-14T17:04:07Z

**Tool call: terminal**

```json
{
  "command": "ps -Ao pid,command | grep -i 'Hermes.*\\.app/Contents/MacOS' | grep -v grep | head; echo ---; cd ~/.hermes/hermes-agent && git tag --list 'v1*' | tail -20; echo ---; git log --oneline --all --grep='1\\.0\\.3' | head"
}
```

**Tool call: terminal**

```json
{
  "command": "for a in \"/Applications/Hermes.app\" \"/Applications/Hermes 2.app\"; do echo \"== $a\"; /usr/libexec/PlistBuddy -c 'Print :CFBundleIdentifier' \"$a/Contents/Info.plist\"; ls -ld \"$a\"; stat -f '%Sm %N' \"$a/Contents/Info.plist\"; done"
}
```

### 🤖 Assistant — 2026-12-14T17:04:21Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent && echo \"HEAD: $(git rev-parse --short HEAD) $(git log -1 --format=%ci HEAD)\"; echo \"v1.0.3: $(git rev-parse --short v1.0.3) $(git log -1 --format=%ci v1.0.3)\"; git merge-base --is-ancestor v1.0.3 HEAD && echo \"v1.0.3 IS ancestor of HEAD\" || echo \"v1.0.3 NOT ancestor of HEAD\"; echo \"ahead of tag: $(git rev-list --count v1.0.3..HEAD)  behind: $(git rev-list --count HEAD..v1.0.3)\"; git describe --tags HEAD 2>/dev/null; git status --short | head -20"
}
```

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent/apps/desktop && ls -l release/mac-arm64/Hermes.app/Contents/Resources/app.asar && /usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' release/mac-arm64/Hermes.app/Contents/Info.plist; grep -rn \"version\" electron-builder.yml 2>/dev/null | head; grep -m2 -n '\"version\"' package.json"
}
```

### 🤖 Assistant — 2026-12-14T17:04:34Z

**Tool call: terminal**

```json
{
  "command": "hermes --version 2>&1 | head -3; echo ---; curl -s --max-time 3 http://127.0.0.1:8080/api/health 2>/dev/null | head -c 400; echo; echo ---; cat ~/.hermes/hermes-agent/version.json 2>/dev/null | head; python3 -c \"import importlib.metadata as m;print(m.version('hermes-agent'))\" 2>/dev/null"
}
```

### 🤖 Assistant — 2026-12-14T17:04:42Z

You're right, and the reason is that two different lineages are on this machine.

**What's running:** the app from `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app` (`/Applications/Hermes.app` is a symlink to it), built Dec 13 21:54 from your working tree.

**The tree's version:** HEAD is `97b7187a78` (2026-11-15), `git describe` = `v0.22.5+canary.20261030T064851Z-98-g97b7187a78`; `hermes --version` says `v0.22.5+3100.g97b7187.dirty (2026.9.24)`.

**Where v1.0.3 lives:** it's a tag `be3ead9c1f` (2026-12-12) on the upstream lineage. Your HEAD has **27,197 commits missing** from it and shares only 15 commits ahead of the merge point. So v1.x is a newer upstream line, not something your branch contains: you're on the older personal-patch stack on `main`, which is why the desktop
