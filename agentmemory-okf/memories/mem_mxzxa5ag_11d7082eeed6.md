---
type: Fact
title: # Fix Plex metadata for Rockin Jukebox

source: hermes
session_id: local-a9cfa6b
description: # Fix Plex metadata for Rockin Jukebox

source: hermes
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
resource: hermes://session/local-a9cfa6b6385ba2fd20839ae957608
resource: agentmemory://memory/mem_mxzxa5ag_11d7082eeed6
tags: ["okf", "okf-hermes", "hermes", "/home/davec"]
timestamp: 2026-12-24T08:44:36.116Z
source: agentmemory
strength: 7
---
# Content

# Fix Plex metadata for Rockin Jukebox

source: hermes
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
resource: hermes://session/local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7

# Conversation

- **Session ID:** `local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.5
- **Started:** 2026-12-22T14:22:42Z
- **Messages:** 1171
- **CWD:** `/home/davec`
- **Tokens:** 706824 in / 417703 out
- **Est. cost:** $0.4423

---

### 👤 User — 2026-12-22T14:22:51Z

Plex is not showing the correct artist and cover art for a new folder I just transferred over, I need all the songs in "Rockin Jukebox" to corrected.

### 👤 User — 2026-12-22T14:22:51Z

Plex is not showing the correct artist and cover art for a new folder I just transferred over, I need all the songs in "Rockin Jukebox" to corrected.

### 🤖 Assistant — 2026-12-22T14:23:12Z

**Tool call: terminal**

```json
{
  "command": "mdfind -name \"Rockin Jukebox\" 2>/dev/null | head -50; echo \"---\"; find /Volumes /Users/davec -maxdepth 6 -iname \"*Rockin*Jukebox*\" -not -path \"*/Library/*\" 2>/dev/null | head -50",
  "device": "user",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-22T14:23:12Z

**Tool call: terminal**

```json
{
  "command": "mdfind -name \"Rockin Jukebox\" 2>/dev/null | head -50; echo \"---\"; find /Volumes /Users/davec -maxdepth 6 -iname \"*Rockin*Jukebox*\" -not -path \"*/Library/*\" 2>/dev/null | head -50",
  "device": "user",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-22T14:25:17Z

**Tool call: terminal**

```json
{
  "command": "ls -la \"/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox\"; echo \"---\"; find \"/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox\" -type f | head -100",
  "device": "user",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-22T14:25:24Z

**Tool call: terminal**

```json
{
  "command": "F=\"/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/Maria - Single/01 Maria.m4p\"; mdls \"$F\"; echo \"=== ffprobe ===\"; which ffprobe && ffprobe -hide_banner -show_format \"$F\" 2>&1 | head -60",
  "device": "user",
  "timeout": 120
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la \"/Users/davec/Library/Application Support/Plex Media Server\" 2>/dev/null; echo \"---Preferences---\"; defaults read com.plexapp.plexmediaserver 2>/dev/null | head -40; echo \"---find plex dbs---\"; find /Users/davec/Library/Application\\ Support -maxdepth 4 -iname \"*.db\" -path \"*Plex*\" 2>/dev/null; find /Volumes -maxdepth 5 -iname \"*Plex*\" 2>/dev/null | head",
  "device": "user",
  "timeout": 120
}
```

### 🤖 Assistant — 2026-12-22T14:27:32Z

**Tool call: terminal**

```json
{
  "command": "ls -d \"/Users/davec/Library/Application Support/Plex Media Server\" 2>&1; ls \"/Users/davec/Library/Application Support/\" 2>/dev/null | grep -i plex; echo \"---apps---\"; ls /Applications | grep -i plex; echo \"---procs---\"; pgrep -lf -i plex | head -20; echo \"---ports---\"; lsof -nP -iTCP -sTCP:LISTEN 2>/dev/null | grep -i 32400",
  "device": "user",
  "timeout": 90
}
```

### 🤖 Assistant — 2026-12-22T14:27:38Z

**Tool call: terminal**

```json
{
  "command": "curl -s -m 15 -H \"X-Plex-Token: none\" \"http://127.0.0.1:32400/identity\" | head -c 2000; echo; echo \"---prefs---\"; ls ~/Library/Preferences | grep -i plex; for f in ~/Library/Preferences/com.plexapp.*.plist; do echo \"== $f\"; defaults read \"$f\" 2>/dev/null | head -40; done",
  "device": "user",
  "timeout": 90
}
```

### 🤖 Assistant — 2026-12-22T14:27:46Z

**Tool call: terminal**

```json
{
  "command": "docker ps -a 2>/dev/null | head; echo \"---podman---\"; podman ps -a 2>/dev/null | head; echo \"---find plex dirs---\"; ls -d /var/lib/*plex* /opt/*plex* /srv/*plex* /mnt/*plex* 2>/dev/null; echo \"---procs---\"; pgrep -af -i plex | head; echo \"---home---\"; ls -d ~/plex* ~/*/Plex* 2>/dev/null; echo \"---mounts---\"; ls /mnt /srv 2>/dev/null"
}
```

**Tool call: terminal**

```json
{
  "command": "F=\"/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/Maria - Single/01 Maria.m4p\"; ffprobe -hide_banner -show_format
