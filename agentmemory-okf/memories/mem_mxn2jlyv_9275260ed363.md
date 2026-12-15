---
type: Fact
title: # Find Hermes WAN access password

source: hermes
session_id: 133109b7eccf
resou
description: # Find Hermes WAN access password

source: hermes
session_id: 133109b7eccf
resource: hermes://session/133109b7eccf

# Conversation

- **Session ID:** `133109b7eccf`
- **Source:** webui
- **Model:** ki
resource: agentmemory://memory/mem_mxn2jlyv_9275260ed363
tags: ["okf", "okf-hermes", "hermes", "hermes://session/133109b7eccf"]
timestamp: 2026-12-14T09:27:02.283Z
source: agentmemory
strength: 7
---
# Content

# Find Hermes WAN access password

source: hermes
session_id: 133109b7eccf
resource: hermes://session/133109b7eccf

# Conversation

- **Session ID:** `133109b7eccf`
- **Source:** webui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-03T08:10:37Z
- **Messages:** 24
- **Tokens:** 53491 in / 2207 out
- **Est. cost:** $0.0448

---

### 👤 User — 2026-07-03T08:10:37Z

what is the hermes password for access from WAN

### 🤖 Assistant — 2026-07-03T08:10:48Z

<details><summary>Reasoning</summary>

The user is asking about the Hermes password for WAN access. Let me check my memory and the hermes-agent skill for this information.

From my memory, I can see:
- "Proxmox (10.1.2.1) + Debian VM at 192.168.88.2 for Apache vhosts + Let's Encrypt. Mac Mini at 10.1.2.7 runs Hermes WebUI."

The user is asking about WAN access password. Let me load the hermes-agent skill to find information about authentication/password configuration.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-07-03T08:10:52Z

<details><summary>Reasoning</summary>


The user is asking about a "hermes password for access from WAN". Let me search for any WAN access or password-related configuration in the Hermes setup. I should check the config files and any documentation about remote access.


</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/config.yaml"
}
```

### 🤖 Assistant — 2026-07-03T08:10:57Z

<details><summary>Reasoning</summary>


I can see the config file. Let me look for the web password. I see on line 151 there's a `web:` section with `password: pmn2213`. Let me also check if there's more relevant information about gateway access and see the rest of the config file for any basic_auth settings.


</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/.env"
}
```

### 🤖 Assistant — 2026-07-03T08:11:02Z

<details><summary>Reasoning</summary>


The .env file contains credentials and is protected. I can see in the config.yaml that there's a `web.password: pmn2213` on line 151, and also a `basic_auth` section under `dashboard` (lines 374-379) which has empty password/password_hash fields.

Let me also check the `hermes-agent` skill's references for remote access setup since that might have the info about WAN access:


</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent",
  "file_path": "references/remote-access-setup.md"
}
```

### 🤖 Assistant — 2026-07-03T08:11:07Z

<details><summary>Reasoning</summary>


The remote access setup document talks about `HERMES_WEBUI_PASSWORD` environment variable for the WebUI. But I see in the config.yaml that there's a `web.password: pmn2213` setting. Let me check if there's separate gateway/auth configuration that might be for WAN access.

Looking at the config again, I see:
- Line 151: `web.password: pmn2213` - this appears to be the web tool password
- Lines 374-378: gateway basic_auth section with `username: ''`, `password: ''`, `password_hash: ''` - these are empty

The user asked about "hermes password for access from WAN" - this could mean either:
1. The WebUI access password (for browser access)
2. The gateway/basic_auth password

Based on the remote-access-setup.md, the WebUI password is `HERMES_WEBUI_PASSWORD` environment variable. But in the config.yaml, it shows `web.password: pmn2213`.

Let me check the gateway configuration more thoroughly to see if there's a separate auth setup.


</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/config.yaml",
  "offset": 501
}
```

### 🤖 Assistant — 2026-07-03T08:11:12Z

<details><summary>Reasoning</summary>


I see the web section has `password: pmn2213` on line 151. Let me also check if there's a dashboard_auth plugin that might be configured differently. Looking at the config, I see:
- Line 151: `web.password: pmn2213` - This is the web toolset password for web tools (search/extract)
- Lines 368-381: dashboard section with empty `basic_auth` fields (username, password_hash, password, secret are all empty)
- Lines 606-613: plugins h
