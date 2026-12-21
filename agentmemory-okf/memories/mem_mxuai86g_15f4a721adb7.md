---
type: Fact
title: # Explain always allow permission scope

source: hermes
session_id: local-3b96af
description: # Explain always allow permission scope

source: hermes
session_id: local-3b96af2ffc0dcdef39a1420f9d8acebfd1c1d37507b8e88f8032098726ff7ea9
resource: hermes://session/local-3b96af2ffc0dcdef39a1420f9d8a
resource: agentmemory://memory/mem_mxuai86g_15f4a721adb7
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-19T10:44:17.051Z
source: agentmemory
strength: 7
---
# Content

# Explain always allow permission scope

source: hermes
session_id: local-3b96af2ffc0dcdef39a1420f9d8acebfd1c1d37507b8e88f8032098726ff7ea9
resource: hermes://session/local-3b96af2ffc0dcdef39a1420f9d8acebfd1c1d37507b8e88f8032098726ff7ea9

# Conversation

- **Session ID:** `local-3b96af2ffc0dcdef39a1420f9d8acebfd1c1d37507b8e88f8032098726ff7ea9`
- **Source:** local
- **Model:** kilo-auto/efficient
- **Started:** 2026-10-29T15:06:49Z
- **Ended:** 2026-10-30T13:56:00Z
- **Messages:** 104
- **CWD:** `/Volumes/davec`
- **Tokens:** 237685 in / 12597 out
- **Est. cost:** $-129986.0000

---

### 👤 User — 2026-10-29T15:06:50Z

[The user sent an image~ Here's what I can see:
A terminal shows an SSH command to Proxmox host `pve.root` that backs up VM 107’s config and changes its disk reference from `vm-proxmox` to `vm-tank`. It then checks the `macOSUpd10.13.2.iso` file, searches configs 107 and 108 for `ide2` or `vm-proxmox`, and prints truncated `qm showcmd` output for both VMs.]
[If you need a closer look, use vision_analyze with image_url: /Users/davec/.hermes/cache/documents/native-inputs/b56609fc8950a047c8ec8647a16b8d6a308f1e30cd9f1c3d4ff003f3b489ff32/dashboard_20261029_100650_c4f2a9c1_CleanShot_2026-10-29_at_10.02.26_771fe7.png ~]

I see a command like this and I say "always allow." Exactly what am I always allowing?

### 👤 User — 2026-10-29T15:06:50Z

[The user sent an image~ Here's what I can see:
A terminal shows an SSH command to Proxmox host `pve.root` that backs up VM 107’s config and changes its disk reference from `vm-proxmox` to `vm-tank`. It then checks the `macOSUpd10.13.2.iso` file, searches configs 107 and 108 for `ide2` or `vm-proxmox`, and prints truncated `qm showcmd` output for both VMs.]
[If you need a closer look, use vision_analyze with image_url: /Users/davec/.hermes/cache/documents/native-inputs/b56609fc8950a047c8ec8647a16b8d6a308f1e30cd9f1c3d4ff003f3b489ff32/dashboard_20261029_100650_c4f2a9c1_CleanShot_2026-10-29_at_10.02.26_771fe7.png ~]

I see a command like this and I say "always allow." Exactly what am I always allowing?

### 🤖 Assistant — 2026-10-29T15:07:14Z

<details><summary>Reasoning</summary>

The user is asking: they saw a command in a terminal (an SSH command to pve). They said "always allow" — what exactly did they allow? They want to know what the permission/escalation scope is.

Let me look at the image to see the actual command.

This is a Hermes question — "always allow" in Hermes approval prompt. What does it allow? Need to check Hermes docs / config on approval rules. Let's look at the image first, then check the approval mechanism (probably in ~/.hermes/config.yaml or the approval rules stored somewhere).

Let me batch: vision_analyze the image, and grep for approval config.

Actually my model can't view images? The browser_exec note says "Your model cannot view images" — that's about that tool. vision_analyze should work if model is vision-capable. Let me try.

Let's do vision_analyze plus searching Hermes source for "always allow" approval persistence.

</details>

**Tool call: vision_analyze**

```json
{
  "image_url": "/Users/davec/.hermes/cache/documents/native-inputs/b56609fc8950a047c8ec8647a16b8d6a308f1e30cd9f1c3d4ff003f3b489ff32/dashboard_20261029_100650_c4f2a9c1_CleanShot_2026-10-29_at_10.02.26_771fe7.png",
  "question": "Transcribe the full terminal text exactly, especially the approval prompt wording and the command being approved."
}
```

**Tool call: search_files**

```json
{
  "limit": 40,
  "output_mode": "content",
  "path": "/Users/davec/.hermes/hermes-agent",
  "pattern": "always allow|always_allow|Always allow"
}
```

### 🤖 Assistant — 2026-10-29T15:08:40Z

<details><summary>Reasoning</summary>

Now find where the command approval is recorded — what pattern gets persisted. Look at approval.tsx around line 244 and the backend that writes the allow rule.

</details>

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import read_file, search_files, terminal\n\nr = read_file(\"/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/assistant-ui/tool/approval.tsx\", offset=200, limit=120)\nprint(r[\"content\"])\n"
}
```

**Tool call: search_files**

```json
{
  "limit": 40,
  "output_mo
