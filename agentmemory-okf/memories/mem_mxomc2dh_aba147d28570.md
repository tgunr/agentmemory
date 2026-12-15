---
type: Fact
title: # Fix morning briefing routine reporting error

source: hermes
session_id: local
description: # Fix morning briefing routine reporting error

source: hermes
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
resource: hermes://session/local-bf17bebd4b4c56c75cd95
resource: agentmemory://memory/mem_mxomc2dh_aba147d28570
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-15T11:28:48.217Z
source: agentmemory
strength: 7
---
# Content

# Fix morning briefing routine reporting error

source: hermes
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
resource: hermes://session/local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27

# Conversation

- **Session ID:** `local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-14T18:25:41Z
- **Ended:** 2026-12-14T20:46:41Z
- **Messages:** 102
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 60639 in / 16258 out
- **Est. cost:** $0.0372

---

### 👤 User — 2026-12-14T18:25:42Z

Fix the problem with morning briefing routine reporting:
[blocked_config] attached skill 'google-workspace' is not ready: missing credential file google_token.json, credential file google_client_secret.json. Provide the missing prerequisites or detach the skill from this job

### 🤖 Assistant — 2026-12-14T18:25:50Z

**Tool call: skill_view**

```json
{
  "name": "google-workspace"
}
```

**Tool call: skill_view**

```json
{
  "name": "hermes-cron"
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la ~/.hermes 2>/dev/null | head -40; echo ---; find ~ -maxdepth 6 \\( -name 'google_token.json' -o -name 'google_client_secret.json' \\) -not -path '*/node_modules/*' 2>/dev/null; echo ---; ls ~/.hermes/cron 2>/dev/null"
}
```

### 🤖 Assistant — 2026-12-14T18:26:32Z

**Tool call: execute_code**

```json
{
  "code": "import json\njobs=json.load(open('/Users/davec/.hermes/cron/jobs.json'))\nitems = jobs['jobs'] if isinstance(jobs,dict) and 'jobs' in jobs else jobs\nprint(type(jobs), len(items))\nfor j in items:\n    t=(j.get('name') or '')+' '+(j.get('prompt') or '')\n    if 'brief' in t.lower() or 'google' in json.dumps(j.get('skills') or []):\n        print('---')\n        for k in ['id','name','schedule','enabled','skills','last_status','last_error','provider_snapshot','model_snapshot','deliver']:\n            v=j.get(k)\n            if k=='prompt': v=(v or '')[:300]\n            print(k,':',str(v)[:400])\n        print('prompt:',(j.get('prompt') or '')[:600])"
}
```

**Tool call: terminal**

```json
{
  "command": "grep -n -i 'google' ~/.hermes/.env | sed 's/=.\\{6\\}.*/=<redacted>/' ; echo ---; ls ~/.hermes/google* 2>/dev/null; echo ---; ls /Volumes/AI 2>/dev/null | head; echo ---; find /Volumes/AI /Volumes/work -maxdepth 4 -name 'google_token.json' -o -maxdepth 4 -name 'google_client_secret.json' 2>/dev/null | head"
}
```

### 🤖 Assistant — 2026-12-14T18:27:22Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent && hermes cron edit --help 2>&1 | head -50; echo ===; hermes cron list 2>&1 | head -30"
}
```

**Tool call: terminal**

```json
{
  "command": "ls ~/.config/himalaya 2>/dev/null; which himalaya; ps aux | grep -i [h]imalaya | head -2"
}
```

### 🤖 Assistant — 2026-12-14T18:27:38Z

**Tool call: terminal**

```json
{
  "command": "grep -n -A6 '^\\[accounts' ~/.config/himalaya/config.toml | head -40; echo ===; himalaya envelope list --account default --page-size 3 2>&1 | head -20; echo ===; curl -s -m 8 'wttr.in/?format=3' "
}
```

### 🤖 Assistant — 2026-12-14T18:27:48Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent && hermes cron edit a9b330e497a5 --clear-skills 2>&1 | tail -25; echo ===; hermes cron run --help 2>&1 | tail -20"
}
```

### 🤖 Assistant — 2026-12-14T18:27:52Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/hermes-agent && hermes cron run a9b330e497a5 2>&1 | tail -20; sleep 45; hermes cron runs a9b330e497a5 2>&1 | tail -15",
  "timeout": 180
}
```

### 🤖 Assistant — 2026-12-14T18:29:20Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes/cron/output/a9b330e497a5 2>/dev/null && ls -t | head -5; echo ===; f=$(ls -t ~/.hermes/cron/output/a9b330e497a5/* | head -1); echo $f; tail -60 \"$f\""
}
```

**Tool call: execute_code**

```json
{
  "code": "import json\njobs=json.load(open('/Users/davec/.hermes/cron/jobs.json'))['jobs']\nj=[x for x in jobs if x['id']=='a9b330e497a5'][0]\nfor k,v in j.items():\n    if k=='prompt': continue\n    print(k,'=',str(v)[:300])"
}
```

### 🤖 Assistant — 2026-12-14T18:29:30Z

Fixed. The 8:00 run was failin
