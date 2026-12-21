---
type: Fact
title: # Secure WAN access to Hermes with password

source: hermes
session_id: 607d5983
description: # Secure WAN access to Hermes with password

source: hermes
session_id: 607d5983a258
resource: hermes://session/607d5983a258

# Conversation

- **Session ID:** `607d5983a258`
- **Source:** webui
- **M
resource: agentmemory://memory/mem_mxu92uaq_0cf7ca9c5ac6
tags: ["okf", "okf-hermes", "hermes", "hermes://session/607d5983a258"]
timestamp: 2026-12-19T10:04:19.960Z
source: agentmemory
strength: 7
---
# Content

# Secure WAN access to Hermes with password

source: hermes
session_id: 607d5983a258
resource: hermes://session/607d5983a258

# Conversation

- **Session ID:** `607d5983a258`
- **Source:** webui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-03T08:15:02Z
- **Messages:** 52
- **Tokens:** 160954 in / 7657 out
- **Est. cost:** $0.0939

---

### 👤 User — 2026-07-03T08:15:02Z

ensure that access from WAN to this hermes is secure. hermes.polymicro.net  is cloudflare cname to pve.polymicro.net (AKA pve.root) which proxys over to this mac via 10.1.2.7:8787. Make any access has to have the password.

### 🤖 Assistant — 2026-07-03T08:15:14Z

<details><summary>Reasoning</summary>

The user wants to ensure that their Hermes WebUI instance is secure when accessed from the WAN. Let me understand the setup:

1. `hermes.polymicro.net` - Cloudflare CNAME pointing to `pve.polymicro.net` (Proxmox server at 192.168.88.2)
2. Proxmox proxies traffic to the Mac Mini at 10.1.2.7:8787 (where Hermes WebUI runs)
3. They want to ensure password authentication is required for WAN access

Let me check the current Hermes configuration and the proxy setup to make sure everything is properly secured.

</details>

**Tool call: terminal**

```json
{
  "command": "hermes config get web_server 2>/dev/null || echo \"---fallback---\" && cat ~/.hermes/config.yaml 2>/dev/null | grep -A 30 \"web_server\\|auth\\|password\\|token\" || true"
}
```

**Tool call: terminal**

```json
{
  "command": "cat ~/.hermes/config.yaml"
}
```

**Tool call: web_extract**

```json
{
  "urls": [
    "https://hermes.polymicro.net"
  ],
  "char_limit": 3000
}
```

### 🤖 Assistant — 2026-07-03T08:15:31Z

<details><summary>Reasoning</summary>

Let me analyze the security situation:

1. **Config findings:**
   - `web.password: pmn2213` - This is set at the top level under `web:` section, not under `dashboard.basic_auth`. This is the WebUI password.
   - `dashboard.basic_auth:` has `username: ''`, `password_hash: ''`, `password: ''`, `secret: ''`, `session_ttl_seconds: 0` - all empty! This means dashboard auth is NOT configured.
   - `dashboard.oauth:` also empty.
   - The `web.password` seems to be the general web password for the Hermes WebUI.

2. The web_extract failed because the extract backend is Brave Search (free) which can't do extracts. But the key question is whether Hermes is accessible from WAN.

Let me check:
- Is the Hermes web server running and listening on which port?
- Is the `dashboard_auth/nous` plugin enabled? Yes, it's in the enabled plugins list.
- What does `web.password` actually do? Let me check the Hermes documentation.

Let me also check if the web server is actually running and what port it's on, and verify the proxy setup.

The config shows `web.password: pmn2213` but `dashboard.basic_auth.password` is empty. The `dashboard_auth/nous` plugin is enabled which might be the Nous OAuth-based auth. But the password is in the `web` section, which might be a different thing.

Let me check the Hermes docs for how web auth works and also check the actual running state.

</details>

**Tool call: terminal**

```json
{
  "command": "hermes status 2>&1 | head -50"
}
```

**Tool call: terminal**

```json
{
  "command": "curl -s -o /dev/null -w \"%{http_code}\" http://127.0.0.1:8787 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "curl -s -o /dev/null -w \"%{http_code}\" -L https://hermes.polymicro.net 2>&1"
}
```

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-07-03T08:15:53Z

<details><summary>Reasoning</summary>

Let me analyze the current state:

1. The config has `dashboard.basic_auth.password: ''` (empty) - no password is set for the dashboard
2. The config has `dashboard.basic_auth.username: ''` (empty) - no username is set
3. The web server is running on port 8787
4. The WAN URL `https://hermes.polymicro.net` returns 200 (accessible without auth)
5. There's a `web.password` set to `pmn2213` but that's for web search tools, not dashboard auth

The issue is clear: the dashboard has no basic auth configured, so anyone hitting herme
