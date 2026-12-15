---
type: Fact
title: # I'm getting a message that Time Machine backups…

source: hermes
session_id: l
description: # I'm getting a message that Time Machine backups…

source: hermes
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
resource: hermes://session/local-df981c3c02e225379
resource: agentmemory://memory/mem_mx1mmpjx_7b65bbb44617
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-11-29T09:18:24.011Z
source: agentmemory
strength: 7
---
# Content

# I'm getting a message that Time Machine backups…

source: hermes
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
resource: hermes://session/local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c

# Conversation

- **Session ID:** `local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c`
- **Source:** local
- **Model:** anthropic/claude-opus-4.6
- **Started:** 2026-11-27T16:49:29Z
- **Ended:** 2026-11-27T23:56:11Z
- **Messages:** 54
- **CWD:** `/Users/davec`
- **Tokens:** 30 in / 5337 out
- **Est. cost:** $1.1422

---

### 👤 User — 2026-11-27T16:49:30Z

I'm getting a message that Time Machine backups are not completed because the backup disk is full. I thought the Time Machine pruned old backups.

### 🤖 Assistant — 2026-11-27T16:49:46Z

<details><summary>Reasoning</summary>

The user is asking about Time Machine backup disk full issues. This is a macOS question. Let me provide technical guidance.

</details>

You're right — Time Machine *is* supposed to automatically prune old backups ("thin" them) when the disk fills up. When it fails to do so, there are a few common causes:

## Why Pruning Can Fail

1. **Local snapshots consuming space** — APFS local snapshots on the *backup disk* can prevent thinning. These are separate from the Time Machine backups themselves.

2. **Disk actually has non-TM data** — Other files on the backup volume leave less room for TM to manage.

3. **Corrupt backup state** — The TM metadata gets confused and won't delete old backups.

4. **Volume nearly identical in size to source** — If your backup disk is barely larger than the data being backed up, there's no room for even one old snapshot to coexist with the new one during the backup process.

## Diagnosis Steps

Want me to check a few things on your Mac?

- **How full is the backup disk** — `tmutil destinationinfo` and `diskutil info` on the backup volume
- **Local snapshots** — `tmutil listlocalsnapshots /` and check the backup volume
- **Backup sizes** — `tmutil listbackups` to see what's there

## Quick Fixes (from least to most aggressive)

| Fix | Command |
|-----|---------|
| Delete local snapshots | `tmutil deletelocalsnapshots <date>` |
| Manually thin oldest backups | `tmutil delete -d <backup_disk> -t <oldest_timestamp>` |
| Trigger a manual thin | Sometimes just running `tmutil startbackup --auto` lets it retry the prune logic |
| Nuclear: erase & start fresh | Last resort — re-initialize the TM disk |

Want me to run the diagnostic commands and see what's going on with your backup disk?

### 👤 User — 2026-11-27T16:50:10Z

Yes run diagnostics and let's get this fixed

### 🤖 Assistant — 2026-11-27T16:50:16Z

**Tool call: terminal**

```json
{
  "command": "tmutil destinationinfo 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "tmutil listbackups 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "tmutil listlocalsnapshots / 2>&1"
}
```

### 🤖 Assistant — 2026-11-27T16:50:25Z

<details><summary>Reasoning</summary>

Let me check the disk space on both destinations and see which one is full.

</details>

**Tool call: terminal**

```json
{
  "command": "diskutil info \"/Volumes/Time Machine\" 2>&1 | grep -E 'Size|Free|Available|Total|Name|Type|File System'"
}
```

**Tool call: terminal**

```json
{
  "command": "df -h \"/Volumes/Time Machine\" 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "tmutil status 2>&1"
}
```

**Tool call: terminal**

```json
{
  "command": "# Check the SMB destination too\ndf -h /Volumes/TimeMachine 2>&1"
}
```

### 🤖 Assistant — 2026-11-27T16:50:37Z

<details><summary>Reasoning</summary>

The local Time Machine disk is 4TB, with 531GB free (86% used, 3.1TB used). That's not critically full. But the SMB "TimeMachine" destination isn't mounted. That's likely the one that's full. Let me check if the error is about the network destination.

Actually, 531GB free on a 4TB drive doesn't seem "full." The issue might be the network SMB destination. Let me check that, or check what the actual error message says.

Wait - the user said they're getting the message. Let me check the system log for the actual TM error.

</details>

**Tool call: terminal**

```json
{
  "com
