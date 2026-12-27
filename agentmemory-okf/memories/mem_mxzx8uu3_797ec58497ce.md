---
type: Fact
title: # Debug download_playlist.sh with YouTube URL

source: hermes
session_id: local-
description: # Debug download_playlist.sh with YouTube URL

source: hermes
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
resource: hermes://session/local-4a358a17cb00c7a5735fe6
resource: agentmemory://memory/mem_mxzx8uu3_797ec58497ce
tags: ["okf", "okf-hermes", "hermes", "/home/davec"]
timestamp: 2026-12-25T09:18:52.210Z
source: agentmemory
strength: 7
---
# Content

# Debug download_playlist.sh with YouTube URL

source: hermes
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
resource: hermes://session/local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5

# Conversation

- **Session ID:** `local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.5
- **Started:** 2026-12-22T18:05:36Z
- **Messages:** 228
- **CWD:** `/home/davec`
- **Tokens:** 138422 in / 65598 out
- **Est. cost:** $0.0572

---

### 👤 User — 2026-12-22T18:06:22Z

why is this failing, it is a playlist with 48 tracks
$ download_playlist.sh @url:`https://music.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD`

--- Context Warnings ---
- @url:`https://music.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD`: Brave Search (Free) is a search-only backend and cannot extract URL content. Set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.

### 👤 User — 2026-12-22T18:06:22Z

why is this failing, it is a playlist with 48 tracks
$ download_playlist.sh @url:`https://music.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD`

--- Context Warnings ---
- @url:`https://music.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD`: Brave Search (Free) is a search-only backend and cannot extract URL content. Set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.

### 🤖 Assistant — 2026-12-22T18:06:52Z

**Tool call: search_files**

```json
{
  "pattern": "download_playlist.sh",
  "target": "files",
  "path": "/home/davec"
}
```

**Tool call: search_files**

```json
{
  "pattern": "download_playlist",
  "target": "files",
  "path": "/home/davec",
  "limit": 30
}
```

### 🤖 Assistant — 2026-12-22T18:06:52Z

**Tool call: search_files**

```json
{
  "pattern": "download_playlist.sh",
  "target": "files",
  "path": "/home/davec"
}
```

**Tool call: search_files**

```json
{
  "pattern": "download_playlist",
  "target": "files",
  "path": "/home/davec",
  "limit": 30
}
```

### 🤖 Assistant — 2026-12-22T18:08:05Z

**Tool call: search_files**

```json
{
  "pattern": "download_playlist.sh",
  "target": "files",
  "path": "/Users/davec",
  "limit": 20,
  "device": "user"
}
```

### 🤖 Assistant — 2026-12-22T18:09:10Z

**Tool call: terminal**

```json
{
  "command": "for d in ~/bin ~/scripts ~/tools ~/projects ~/Desktop ~/Documents ~/Downloads; do find \"$d\" -maxdepth 4 -name 'download_playlist*' 2>/dev/null; done; ls -la ~/bin 2>/dev/null | head -50",
  "device": "user"
}
```

### 🤖 Assistant — 2026-12-22T18:09:18Z

**Tool call: terminal**

```json
{
  "command": "find / -name 'download_playlist*' -not -path '*/proc/*' 2>/dev/null | head -20",
  "timeout": 120
}
```

**Tool call: terminal**

```json
{
  "command": "find /Users/davec -maxdepth 5 -name '*playlist*' -not -path '*/Library/*' 2>/dev/null | head -40",
  "device": "user"
}
```

### 🤖 Assistant — 2026-12-22T18:11:37Z

**Tool call: terminal**

```json
{
  "command": "ls -la ~/ 2>/dev/null; find ~ -maxdepth 4 -name '*playlist*' 2>/dev/null | head -40"
}
```

**Tool call: terminal**

```json
{
  "command": "mdfind -name download_playlist.sh 2>/dev/null | head -20; echo ---; find /Volumes /tmp /private/tmp /Users/davec/Desktop /Users/davec/Downloads /Users/davec/Documents /Users/davec/Movies /Users/davec/Music -maxdepth 6 -name '*playlist*' 2>/dev/null | head -40",
  "device": "user"
}
```

### 🤖 Assistant — 2026-12-22T18:14:44Z

**Tool call: read_file**

```json
{
  "path": "/home/davec/.local/bin/download_playlist.sh"
}
```

**Tool call: read_file**

```json
{
  "path": "/home/davec/.hermes/cache/scratch/ytdlp_playlist.SW6Xwo.log"
}
```

**Tool call: read_file**

```json
{
  "path": "/home/davec/.hermes/cache/scratch/ytdlp_playlist.MnLQjX.log"
}
```

**Tool call: read_file**

```json
{
  "path": "/home/davec/.hermes/cache/scratch/ytdlp_playlist.USq0ol.log"
}
```

### 🤖 Assistant — 2026-12-22T18:14:50Z

**Tool call: terminal**

```json
{
  "command": "ls -la ~/.local/bin/download_playlist.sh ~/.local/bin/yt-dlp 2>&1; command -v yt-dlp ffmpeg; yt-dlp --version 2>&1; ls -ld /Volumes/alpha/media/newmusic 2>&1; ls -la /Volumes/alpha/media/
