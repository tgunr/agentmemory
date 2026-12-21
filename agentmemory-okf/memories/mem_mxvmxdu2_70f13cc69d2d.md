---
type: Fact
title: # Investigate kanban dispatch stall

source: hermes
session_id: local-e309da6313
description: # Investigate kanban dispatch stall

source: hermes
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
resource: hermes://session/local-e309da6313138da251d3b471a031a88b
resource: agentmemory://memory/mem_mxvmxdu2_70f13cc69d2d
tags: ["okf", "okf-hermes", "hermes", "/home/davec"]
timestamp: 2026-12-20T09:19:46.739Z
source: agentmemory
strength: 7
---
# Content

# Investigate kanban dispatch stall

source: hermes
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
resource: hermes://session/local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755

# Conversation

- **Session ID:** `local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755`
- **Source:** local
- **Model:** subq-savant-latest
- **Started:** 2026-12-19T11:52:43Z
- **Ended:** 2026-12-19T13:37:04Z
- **Messages:** 121
- **CWD:** `/home/davec`
- **Tokens:** 517737 in / 26001 out

---

### 👤 User — 2026-12-19T11:52:57Z

kanban seems to be stalled on dispatching to worker, investigate

### 🤖 Assistant — 2026-12-19T11:53:23Z

<details><summary>Reasoning</summary>

rt1.prd1.QXyA5On074JajrxQmPUnn0L6RWb8yMVHDCDZU2Z0eu0NtvALQQ+s8AcFEfx7roWKo4c3g0KIixKPD2xT7VsYkM5HBwPIt71WMyvaGibZqfOFAQEP8XMWC3MuXAQtq/ovH1nnqGme3YmHGlzbk3IJnXprLYCjT9xkz0d+iSfCVEV1fyIOIKGCB2kBe5xbkc3Co+jczKdMIp2JpvMaBaQoUzNDEJfKwcfWv2G98RLjANKP3/TIjlxGMaqSCTiWlcvgk8VUxFi+TFieYsONVCrSv6g9A8ZLdjMWeluMCuLpR/nVMaks3gq1QmfyJ9eV48cDjJwkk50rmzOcYkLB6+rP9R0yF9c/mKoZf5UJv6Vysrf1hC8+6GmFcaYyyTj/pVHgAV9G1SIfN4anqLkJILR87tjv0qWDwkuuwu2xvBNoPpMtRdPU7EYdUn7e94eamJBR7VGuULoXJWHHCqkhW/8midXzxWsGj8KKUfoI4ku/AvR7NkCEiDp7ocQ/EbR5FYiHaAWi+5xnB2OqZ0umb3ZBueQJBrXvlgMO0irZaQ/ftXtMU0ida6cqIWZkTqQc5USyF9B9D0vPDs42sVZAyVU799dIseHHfYh1fhvKad7gKcOLFT3cHntMXNLwu/Konh5pOXezlq/9nrrYJOcIZdIr1icTITVcGVqPYPwviuNTJRNsHC5dVjCMxzdQDYPQPR/xgM2QEOkvMNrv0l1indluURI/0wO2KhwytLiHJKN9gJqITC5PAUk87pqCaKf0Xk7R69xFKB1CE6NFgS9ymFEQ1UWd50TjIg==

</details>

**Tool call: skill_view**

```json
{
  "name": "kanban-orchestrator"
}
```

**Tool call: kanban_list**

```json
{}
```

### 🤖 Assistant — 2026-12-19T11:53:39Z

<details><summary>Reasoning</summary>

rt1.prd1.EiwQdnUO74YuEeN/ElscLLq3mUW2mnYEMAmSN4Dc+L1W5RbLIdyhfbUujPMLZ3NUbHt+zJlFc8SAChuzsUbNrxv9Ka4YV14Qv/iO67dMpe1JJ2/tnj87bPCfmmS8ll0uj3JLmPYsB+neh/KDdspGW277X8Zf25V6WC+ByxF9+XvQ7PjiBnip8By+u4wKsBcy5EEnQcSB756AD6nXniUBbWYnHigZPk+i6nplcbHAQCxfpJrUXIaA67PpyKEWy4TG5n5osdstvb9WIpJGys3k3sjNwJDp9M/AcPVzKFwxOZR5Tjek8E012DukNViA6IVXS6yq8Jv1HJLt3SyJDvxhJTc/cDpLdjZLJ8LP84LzqabTcYJb7dRWuoCfAaGQlyfW0wbI+SMghfH1cRJFjUlQpS2DieSuxGKy51H0ufArAPPLIvwh/SBmDmfTYVek/8G8gDfCrbEAKAe6OudiMfi+w7HtzH9hZIH68e0OdYV6FOR3c1aNKGNzYSAcZxO+fGqf4/vQl8f3iBYaLyPz/xBUO7Pw/NJGG4SivPHwhh/nDAolIlSA/3r373LDL3rTq2zZIgjet2IBWDb1mjrcLU4xAHYUevQakDMMJ+BCFByP3lu6sbEmZYydQgwNXKZMGc0cCuWjzzddjRoMKsfe6amVTsFfdIHGJSAjGZjfwvjI8E0UBiXJhHvUjmM8cyl9fJ4C17ggCHAwYpH6iuGo4Vp6rJke9YLoCWNvVppfjWJYFvIMzJtxYDEvmDNx3v9T1gUo0veCx05e6JEsA80NHZspmiw=

</details>

**Tool call: kanban_list**

```json
{
  "status": "ready"
}
```

**Tool call: kanban_list**

```json
{
  "status": "running"
}
```

**Tool call: kanban_list**

```json
{
  "status": "todo"
}
```

**Tool call: kanban_list**

```json
{
  "status": "blocked"
}
```

**Tool call: kanban_list**

```json
{
  "status": "triage"
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la ~/.hermes/kanban/ 2>&1; echo ---; ps aux | grep -i -E 'kanban|dispatch' | grep -v grep; echo ---; ls -lat ~/.hermes/kanban/*.log ~/.hermes/logs/*kanban* 2>/dev/null | head -20"
}
```

### 🤖 Assistant — 2026-12-19T11:54:02Z

<details><summary>Reasoning</summary>

rt1.prd1.BbdMtRQU7qbOua6Evekisj9jJNGIZ+n45KYAWLt2Px8sKeXEbIfwxEMCVjxgb0zovpZ2Nq6Ih2rXBJcVQJd656WZ1ja5zmdsU4y5BN/2d+vp8CCQk8ovl79/dfKwWgkQrX38C9lR4G05zOIEkNPF15iT4PvqRFJvzISncqg1j2vggrPQE3qXh1yXeT/uKlhKDMsBSpb4lnS9pXWrqc5iNAPHt3lzNV4apUkL5tfReln7C64prRwJwLwg5JFQdVKw5UEO5+diY9jBA/5gFByBAL/IPoklwj3f+3BYsYES4l+3vThpKZRwIwDfP8zPfJiymmexq/9yjtfAoyPCksmKlRvE9XrEJ08WN6KsLh5RqU09cWOjYvgSQsujyOJ2CLPLva8gQh/Ji5aXOISTar65zZpFCvdZ2mRzw12FC1ydQ8dO1/1SW8ENLPrHTv79jhSKFYnQH1bwFlKhMqKTtMUK8FpWgn0eF46Lk8lflB7KWItyQZscBNFDycnFmiM/HRptKp3MJcGTEeZhkRtmlKKco73cQCURyfuE

</details>

**Tool call: terminal**

```json
{
  "command": "date +%s; date; echo ---; ls -lat ~/.hermes/kanban/logs | head -20; echo ---; ls -laR ~/.hermes/kanban/boards | head -40; echo ---; cat ~/.hermes/kanban/boards/current 2>/dev/null; readlink -f ~/.hermes/kanban/boards/current 2>/dev/null; echo ---; ps aux | grep -i hermes | grep -v grep | head -20"
}
```

### 🤖 Assistant — 2026-12-19T11:54:14Z

<details><summary>Reasoning</summary>

rt1.prd1.dTwWIFs4k
