---
type: Fact
title: # Automate gpu_price_monitor.sh routine

source: hermes
session_id: 20261213_064
description: # Automate gpu_price_monitor.sh routine

source: hermes
session_id: 20261213_064417_3aaf79
resource: hermes://session/20261213_064417_3aaf79

# Conversation

- **Session ID:** `20261213_064417_3aaf79`
resource: agentmemory://memory/mem_mxn2hy0x_fb563b702871
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Desktop"]
timestamp: 2026-12-14T09:39:39.377Z
source: agentmemory
strength: 7
---
# Content

# Automate gpu_price_monitor.sh routine

source: hermes
session_id: 20261213_064417_3aaf79
resource: hermes://session/20261213_064417_3aaf79

# Conversation

- **Session ID:** `20261213_064417_3aaf79`
- **Source:** desktop
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-13T12:44:17Z
- **Ended:** 2026-12-13T20:44:18Z
- **Messages:** 25
- **CWD:** `/Users/davec/Desktop`
- **Tokens:** 41708 in / 2751 out
- **Est. cost:** $-26625.0000

---

### 👤 User — 2026-12-13T12:44:17Z

create a routine to run the GPU price monitor script at ~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh (curl + python3, no API keys). It outputs markdown with today's prices for AI GPU candidates for pve.root (RTX 3090, RTX 4090, RTX 4080 Super, Tesla P40, RTX A4000) from GPUDojo, SecondHandSilicon, TheComparator, plus Craigslist (chicago) and eBay search links.

### 🤖 Assistant — 2026-12-13T12:45:25Z

<details><summary>Reasoning</summary>

Let me look at the script and cron skills.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-cron"
}
```

**Tool call: terminal**

```json
{
  "command": "cat ~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh; ls -la ~/.hermes/profiles/ollama/scripts/ 2>&1 | head"
}
```

### 🤖 Assistant — 2026-12-13T12:45:27Z

<details><summary>Reasoning</summary>

There's a run_gpu_monitor.py already. Let me look at it.

</details>

**Tool call: terminal**

```json
{
  "command": "cat ~/.hermes/profiles/ollama/scripts/run_gpu_monitor.py"
}
```

### 🤖 Assistant — 2026-12-13T12:45:28Z

<details><summary>Reasoning</summary>

The script is in ~/.hermes/profiles/ollama/scripts/ — note the ollama profile, not default. The user asked to "create a routine to run the GPU price monitor script". Routines = cron? Check cronjob_manage tool. The skill says scripts must live under ~/.hermes/scripts/ for --no-agent jobs. The script lives in profiles/ollama/scripts. Hmm — "routine" in Hermes desktop might mean a scheduled task. Let me check cronjob_manage tool schema.

</details>

**Tool call: tool_search**

```json
{
  "limit": 3,
  "queries": [
    "cronjob manage schedule list create"
  ]
}
```

### 🤖 Assistant — 2026-12-13T12:45:30Z

**Tool call: tool_describe**

```json
{
  "names": [
    "cronjob_manage"
  ]
}
```

### 🤖 Assistant — 2026-12-13T12:45:34Z

<details><summary>Reasoning</summary>

Script lives in profiles/ollama/scripts/, but cron script path resolves under ~/.hermes/scripts/. The skill says with --no-agent + --script, script must live under ~/.hermes/scripts/. The script is at ~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh. Hmm — but this is the default profile? We're on default profile. Scripts resolve relative to ~/.hermes/scripts/ for default profile. Simplest: copy or symlink? Don't overwrite user's files; copying duplicates. Could reference absolute path? "Relative paths resolve under ~/.hermes/scripts/" — absolute path may work? Safer: symlink into ~/.hermes/scripts/gpu_price_monitor.sh → the profile script. But dependencies: script uses gpu_cl_parse.py via dirname "$0" — symlink would resolve dirname as ~/.hermes/scripts, breaking gpu_cl_parse.py lookup. Actually $(dirname "$0") with $0 = ~/.hermes/scripts/gpu_price_monitor.sh → dirname ~/.hermes/scripts, and gpu_cl_parse.py wouldn't be there. Could symlink both, or copy both. Or pass script as the .py runner? Simpler: symlink both files, or copy. Better: create symlinks for both files in ~/.hermes/scripts/.

Also note the script prints a full markdown report every run — with no_agent=True, stdout is delivered verbatim every run. User wants "routine to run the GPU price monitor script" — presumably deliver the report. Frequency unspecified. Ask? Low-stakes; pick sensible default: daily morning? Ask one question about schedule and delivery? Asking is reasonable but I can decide: daily at 8am, deliver to this chat (default origin). Maybe ask quickly — the user gave no schedule. I'll ask one question.

</details>

**Tool call: clarify**

```json
{
  "questions": [
    {
      "question": "How often should the GPU price monitor run, and where should the report go?",
      "choi
