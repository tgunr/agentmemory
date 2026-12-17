---
type: Fact
title: # Remediate Hugging Face token leak in tgunr/agentmemory

source: hermes
session
description: # Remediate Hugging Face token leak in tgunr/agentmemory

source: hermes
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
resource: hermes://session/local-b5638df83c7
resource: agentmemory://memory/mem_mxq0p6oj_8253a0df06fc
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-16T10:58:39.531Z
source: agentmemory
strength: 7
---
# Content

# Remediate Hugging Face token leak in tgunr/agentmemory

source: hermes
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
resource: hermes://session/local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e

# Conversation

- **Session ID:** `local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T12:53:59Z
- **Messages:** 213
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 187365 in / 26136 out

---

### 👤 User — 2026-12-15T12:54:01Z

Hugging Face user access token detected in tgunr/agentmemory at commit 90ffdf6. File: agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md. Secret was publicly visible on GitHub. Lets fix this.

### 🤖 Assistant — 2026-12-15T12:54:08Z

**Tool call: skill_view**

```json
{
  "name": "secret-hygiene"
}
```

### 🤖 Assistant — 2026-12-15T12:54:12Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import search_files\nr = search_files(\"agentmemory\", target=\"files\", path=\"/Users/davec\", limit=50)\nprint(r)\n"
}
```

### 🤖 Assistant — 2026-12-15T12:54:30Z

**Tool call: terminal**

```json
{
  "command": "for d in ~/sources ~/projects ~/Documents ~/Desktop ~/dev ~/code ~/repos ~/.hermes; do [ -e \"$d\" ] && echo \"== $d\" && find -L \"$d\" -maxdepth 4 -name 'agentmemory*' -not -path '*/node_modules/*' 2>/dev/null | head -20; done"
}
```

### 🤖 Assistant — 2026-12-15T12:57:05Z

**Tool call: terminal**

```json
{
  "command": "ls /Volumes; echo ---; for v in /Volumes/*; do find -L \"$v\" -maxdepth 4 -type d -name 'agentmemory*' 2>/dev/null | head -10; done"
}
```

### 🤖 Assistant — 2026-12-15T13:00:10Z

**Tool call: terminal**

```json
{
  "command": "cd /Volumes/ai/agentmemory && git remote -v && git log -1 --format='%H %an %ad %s' 90ffdf6 2>&1 | head -3; echo ---; git merge-base --is-ancestor 90ffdf6 HEAD && echo \"IS ancestor of HEAD\" || echo \"NOT ancestor\"; echo ---; git show --stat 90ffdf6 2>&1 | head -20",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-15T13:00:35Z

**Tool call: terminal**

```json
{
  "command": "cd /Volumes/ai/agentmemory && git show 90ffdf6 -- agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md | sed -E 's/(hf_)[A-Za-z0-9]+/\\1<REDACTED>/g' | head -60",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-15T13:00:52Z

**Tool call: execute_code**

```json
{
  "code": "import subprocess, re, os, json\nrepo=\"/Volumes/ai/agentmemory\"\nf=\"agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md\"\ndef run(cmd):\n    return subprocess.run(cmd, cwd=repo, capture_output=True, text=True, timeout=300).stdout\nhead = run([\"git\",\"show\",f\"HEAD:{f}\"])\nprint(\"file at HEAD, len\", len(head))\ntoks = sorted(set(re.findall(r\"hf_[A-Za-z0-9]{20,}\", head)))\nprint(\"tokens at HEAD:\", len(toks), [t[:6]+\"…\"+t[-4:] for t in toks])\n# all history occurrences\nalltoks=set()\nlog = run([\"git\",\"log\",\"--all\",\"--format=%H\",\"--\",f])\ncommits=[c for c in log.split() if c]\nprint(\"commits touching file:\", len(commits))\nfor c in commits:\n    txt = run([\"git\",\"show\",f\"{c}:{f}\"]) if True else \"\"\n    alltoks |= set(re.findall(r\"hf_[A-Za-z0-9]{20,}\", txt))\nprint(\"tokens ever in file:\", len(alltoks))\n# save tokens to a private temp file for later use without printing\np=\"/tmp/hf-leaked.tokens\"\nopen(p,\"w\").write(\"\\n\".join(sorted(alltoks))+\"\\n\")\nos.chmod(p,0o600)\nprint(\"saved\", p)\n"
}
```

### 🤖 Assistant — 2026-12-15T13:01:06Z

**Tool call: execute_code**

```json
{
  "code": "import subprocess, re\nrepo=\"/Volumes/ai/agentmemory\"\ntoks=[t.strip() for t in open(\"/tmp/hf-leaked.tokens\") if t.strip()]\npat=\"|\".join(re.escape(t) for t in toks)\ndef run(cmd, cwd=repo):\n    r=subprocess.run(cmd, cwd=cwd, capture_output=True, text=True, timeout=600)\n    return r.stdout, r.stderr\nout,err = run([\"git\",\"grep\",\"-l\",\"-E\",pat,\"$(git rev-list --all)\",\"--\"])  # not valid; do per-commit below\nrevs = run([\"git\",\"rev-list\",\"--all\"])[0].split()\nprint(\"total commits in repo:\", len(revs))\nhits={}\nfor c in revs:\n    o,e = run([\"git\
