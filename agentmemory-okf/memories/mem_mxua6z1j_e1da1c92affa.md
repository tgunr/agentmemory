---
type: Fact
title: # The gateway in the status bar is reporting…

source: hermes
session_id: local-
description: # The gateway in the status bar is reporting…

source: hermes
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
resource: hermes://session/local-0c628ac5f26080359a45c7
resource: agentmemory://memory/mem_mxua6z1j_e1da1c92affa
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-19T10:35:32.292Z
source: agentmemory
strength: 7
---
# Content

# The gateway in the status bar is reporting…

source: hermes
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
resource: hermes://session/local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d

# Conversation

- **Session ID:** `local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d`
- **Source:** local
- **Model:** ~deepseek/deepseek-pro-latest
- **Started:** 2026-12-04T12:37:56Z
- **Ended:** 2026-12-04T19:02:17Z
- **Messages:** 95
- **CWD:** `/Users/davec`
- **Tokens:** 136966 in / 46484 out
- **Est. cost:** $1.1715

---

### 👤 User — 2026-12-04T12:38:52Z

The gateway in the status bar is reporting telegram is down, investigate and correct

### 🤖 Assistant — 2026-12-04T12:38:59Z

<details><summary>Reasoning</summary>

Let me investigate the gateway status. First I need to find the gateway and check telegram status. Let me look at what tools are available for gateway control.

There's a skill `hermes-gateway-control` and `hermes-cron-troubleshooting`. Let me load the gateway control skill.

Also there's a skill `telegram-bots` under integrations. Let me check the relevant skills.

Let me first check the status. The gateway is on mini.local (per memory). Let me load the gateway control skill and telegram-bots skill.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-gateway-control"
}
```

**Tool call: skill_view**

```json
{
  "name": "telegram-bots"
}
```

### 🤖 Assistant — 2026-12-04T12:39:06Z

<details><summary>Reasoning</summary>

The gateway-control skill gives me the playbook. The symptom is "Desktop badge says Backend <platform> down (adapter stuck fatal, gateway healthy)". Let me check gateway_state.json and logs. The gateway is on mini.local per memory. But wait — the current environment says host macOS, user home /Users/davec, cwd /Users/davec. This is the viewer on pro.local? Actually memory says viewer=pro.local (GUI), agent runtime on mini.local. But the runtime environment says cwd /Users/davec. Hmm, actually the skill references /Users/davec paths heavily. Let me just check.

Let me read the gateway state and logs. First check gateway_state.json platforms.telegram state, and logs.

</details>

**Tool call: terminal**

```json
{
  "command": "cat ~/.hermes/gateway_state.json 2>/dev/null | python3 -c \"import json,sys; d=json.load(sys.stdin); print('writer_pid:', d.get('writer_pid')); [print(k, json.dumps(v)) for k,v in (d.get('platforms') or {}).items()]\""
}
```

**Tool call: terminal**

```json
{
  "command": "echo \"=== gateway pid ===\"; pgrep -af \"ai.hermes.gateway|tui_gateway.entry|hermes_cli.main\" | grep -v grep; echo \"=== telegram log lines ===\"; grep -iE \"telegram\" ~/.hermes/logs/gateway.log 2>/dev/null | tail -30"
}
```

### 🤖 Assistant — 2026-12-04T12:39:16Z

<details><summary>Reasoning</summary>

Now I understand. The `gateway_state.json` shows:

- `telegram` (default profile): state `connected`, needs_attention false, updated_at 2026-12-03T18:41:25 — but that's stale (yesterday). Wait, current time is Dec 4. Actually the telegram "connected" updated_at is 2026-12-03T18:41:25, which is old.
- `worker:telegram`: state `fatal`, error `duplicate_credential`: Profile 'default' and 'worker' both configure telegram with the same credential.

So the badge "telegram down" is because the `worker` profile's telegram adapter is FATAL with `duplicate_credential`. The `default` profile telegram is `connected`.

The error: both profiles (default and worker) configure telegram with the same credential. One credential cannot be consumed twice (polling mode). So `worker:telegram` is fatal, and this shows in the status bar/badge as "telegram down".

Let me look at the configs. The gateway serves profiles. Let me find where telegram credentials are configured for both `default` and `worker` profiles.

Profiles live under ~/.hermes/profiles/<name>/. Let me check config.yaml for both.

Actually, let me look more carefully. The message is a duplicate credential error. The fix: give each profile its own telegram credential, OR disable telegram on one profile.

Let me check the profiles' config.

</details>

**Tool call: terminal**

```json
{
  "command": "ls ~/.hermes/profil
