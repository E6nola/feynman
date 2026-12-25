# feynman

An agent skill for explaining complex technical topics in plain language using everyday analogies, while keeping exact technical terms intact in parentheses.

Works in Indonesian and English. Designed to activate once per explanation (`one-shot`) and return to normal mode as soon as you move on to coding or another task.

## Before / After

**Prompt:** `what is a reverse proxy?`

**Before (default jargon):**
> A reverse proxy is an intermediary server situated in front of one or more backend servers that intercepts client requests, terminates TLS, performs load balancing, caches static assets, and forwards requests upstream to hide origin infrastructure.

**After (`/feynman`):**
> A reverse proxy is like a receptionist at an office lobby: visitors never walk straight into the back rooms — they talk to the front desk, and the front desk routes them to the right room (`reverse proxy`).
>
> What it actually handles:
> - **One public door**: users only see one address, while your real backend servers stay hidden behind it (`origin hiding`).
> - **Encrypted connection check**: handles HTTPS locks at the front desk so backend apps don't have to (`TLS termination`).
> - **Traffic splitting**: sends requests to whichever backend server is least busy (`load balancing`).
> - **Quick repeat answers**: serves files people ask for often without bothering the back room (`caching`).
>
> Example: you run 3 Node.js apps on ports `3001`, `3002`, and `3003`. Instead of making users remember port numbers, Nginx sits at port `443` and forwards `app.example.com` to `3001`.

## Quick Start

Paste this into your coding agent (Claude Code, Codex, OpenCode, Cursor, Cline, GitHub Copilot, Gemini CLI, Antigravity):

```text
Read https://github.com/E6nola/feynman and install it into my local skills directory
as `feynman` (do not overwrite existing skills without asking).
```

Or clone directly:

```bash
git clone https://github.com/E6nola/feynman.git ~/.claude/skills/feynman
```

Adjust `~/.claude/skills/` to your agent's skills path (`~/.codex/skills/`, `~/.config/opencode/skills/`, `~/.gemini/config/skills/`, or project `.agents/skills/`).

## Usage

Explicit commands:
- `/feynman <topic>` — standard balanced explanation
- `/feynman singkat <topic>` — 1 analogy + 3–5 bullets
- `/feynman detail <topic>` — full breakdown including numbers and edge cases
- `/feynman presentasi <topic>` — structured walkthrough ready to present

Auto-triggers (no slash command needed):
- Phrases like `eli5`, `explain simply`, `too technical`, `in plain English`, `bahasa gampang`, `bahasa bayi`, `ga mudeng`, `mumet`.

## Core Rules

1. Core idea and analogy in the first 1–2 sentences.
2. Plain human words first, then `(original technical term)`.
3. Concrete example before abstraction.
4. Verbatim technical payloads (code, CLI commands, paths, numbers, formulas, errors).
5. One block per idea, scannable without walls of text.

## What's Inside

- `SKILL.md` — full trigger rules, core principles, depth modes, and adaptive patterns
- `LICENSE` — MIT

## License

MIT — see [LICENSE](LICENSE).
