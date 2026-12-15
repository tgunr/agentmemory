---
type: Fact
title: # Fix Time Machine backup disk full error

source: hermes
session_id: local-f178
description: # Fix Time Machine backup disk full error

source: hermes
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
resource: hermes://session/local-f1787e2956b3bbe3efe7ed0e39
resource: agentmemory://memory/mem_mxln836h_fde3b024a1cd
tags: ["okf", "okf-hermes", "hermes", "/Volumes/www"]
timestamp: 2026-12-14T09:47:10.734Z
source: agentmemory
strength: 7
---
# Content

# Fix Time Machine backup disk full error

source: hermes
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
resource: hermes://session/local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5

# Conversation

- **Session ID:** `local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-09T10:39:09Z
- **Messages:** 220
- **CWD:** `/Volumes/www`
- **Tokens:** 3045955 in / 72371 out

---

### 👤 User — 2026-12-09T10:39:10Z

I keep getting “backup not completed” because the backup disk is full in my Time Machine. I thought the older snapshots would be rotated out. Why am I getting this and how do I stop it?

### 🤖 Assistant — 2026-12-09T10:39:19Z

**Tool call: terminal**

```json
{
  "command": "tmutil destinationinfo; echo ---STATUS---; tmutil status; echo ---DF---; df -h; echo ---LOCALSNAPS---; tmutil listlocalsnapshots /",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-09T10:39:27Z

**Tool call: terminal**

```json
{
  "command": "echo ---PLIST---; sudo defaults read /Library/Preferences/com.apple.TimeMachine.plist 2>/dev/null | head -80; echo ---BACKUPS---; tmutil listbackups 2>&1 | tail -15; echo ---SNAPS-ONDEST---; tmutil listlocalsnapshots \"/Volumes/Time Machine\" 2>&1; echo ---DESTINFO-X---; tmutil destinationinfo -X 2>&1 | head -60",
  "timeout": 180
}
```

**Tool call: terminal**

```json
{
  "command": "log show --predicate 'process == \"backupd\"' --last 5d --style compact 2>/dev/null | grep -Ei 'not completed|error|fail|space|full|quota|purge|thin|delete' | tail -60",
  "timeout": 300
}
```

### 🤖 Assistant — 2026-12-09T10:40:02Z

**Tool call: terminal**

```json
{
  "command": "echo ---MOUNTS---; mount | grep -i time; ls -la /Volumes; echo ---LATEST---; tmutil latestbackup; echo ---SIZE---; sudo tmutil destinationinfo 2>/dev/null; echo ---SPARSEBUNDLE---; ls -la \"/Volumes/TimeMachine\" 2>/dev/null | head",
  "timeout": 120
}
```

**Tool call: terminal**

```json
{
  "command": "log show --predicate 'subsystem == \"com.apple.TimeMachine\"' --last 2d --style compact 2>/dev/null | grep -viE 'launchservices|registration' | tail -120",
  "timeout": 300
}
```

### 🤖 Assistant — 2026-12-09T10:41:31Z

**Tool call: terminal**

```json
{
  "command": "sudo defaults read /Library/Preferences/com.apple.TimeMachine.plist 2>/dev/null | sed -n '80,260p'",
  "timeout": 60
}
```

**Tool call: terminal**

```json
{
  "command": "log show --predicate 'process == \"backupd\"' --last 3d --style compact 2>/dev/null | grep -viE 'launchservices|registration' | grep -iE 'space|full|quota|purge|thin|delete|snapshot|not completed|error|fail|Result|SMB|sparse' | tail -80",
  "timeout": 300
}
```

### 🤖 Assistant — 2026-12-09T10:42:50Z

**Tool call: terminal**

```json
{
  "command": "log show --predicate 'process == \"backupd\"' --last 2d --style compact 2>/dev/null | grep -viE 'launchservices|registration|directorycompletiondate' | grep -iE 'thin|free space|minimum|Backup failed|completed|cancel|Result|error [0-9]{2,}|quota|band|resize|size limit|grow|disk image|sparse' | tail -60",
  "timeout": 300
}
```

**Tool call: web_search**

```json
{
  "query": "Time Machine \"Insufficient free space after thinning all available backups\" \"minimum free space\" 100 GB sparsebundle"
}
```

### 🤖 Assistant — 2026-12-09T10:43:59Z

**Tool call: terminal**

```json
{
  "command": "echo ---SSH-PVE---; ssh -o BatchMode=yes -o ConnectTimeout=8 root@10.1.2.1 'hostname; zfs list -o name,used,avail,refer 2>/dev/null | head -30' 2>&1 | head -40; echo ---SMBVIEW---; smbutil view -N //davec@10.1.2.1 2>&1 | head -30",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-09T10:44:47Z

**Tool call: terminal**

```json
{
  "command": "ssh -o BatchMode=yes -o ConnectTimeout=8 root@10.1.2.1 'zfs list -o name,used,avail,refer,quota,usedbysnapshots,usedbydataset -d 2 timemachine 2>/dev/null; echo ---ROOT---; zfs list -d 0 -o name,used,avail,quota; echo ---SNAPS---; zfs list -t snapshot -o name,used,creation -s creation -d 1 timemachine 2>/dev/null | tail -40; echo ---SNAPSCOUNT---; zfs list -t snapshot -H -o name timemachine 2>/dev/null | wc -l' 2>&1 | head -120",

