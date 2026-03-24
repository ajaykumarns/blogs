# Hermes Agent by Nous Research: The Self-Improving AI Agent

> **Source:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)  
> **Complexity:** Beginner to Intermediate (easy to start, deep to master)  
> **Time to digest:** 40-60 minutes  
> **Relationship to OpenClaw:** Successor/Evolution — can migrate from OpenClaw

---

## 1. What Is Hermes Agent?

**Hermes Agent** is Nous Research's self-improving AI agent platform. Unlike static assistants, Hermes has a **built-in learning loop**:

- ✅ Creates **skills from experience**
- ✅ **Improves skills during use**
- ✅ **Nudges itself** to persist knowledge
- ✅ **Searches its own past conversations**
- ✅ Builds a **user model** across sessions

Think of it as an agent that *grows with you* — it doesn't just execute commands, it learns how you work.

---

## 2. Core Philosophy: "The Agent That Grows With You"

### Key Differentiators

| Feature | Typical AI Agent | Hermes Agent |
|---------|-----------------|--------------|
| Memory | Session-only or manual | Persistent, self-curated, with periodic nudges |
| Skills | Pre-built or human-coded | **Auto-created** from complex tasks |
| User Model | None | **Dialectic modeling** via Honcho |
| Learning | Static | **Self-improving** during use |
| Cross-session | Isolated | **FTS5 search** with LLM summarization |

---

## 3. Deployment Options: Runs Anywhere

```
┌─────────────────────────────────────────────────────────────┐
│  $5 VPS ──────┐                                             │
│  GPU Cluster ─┼──► Hermes Agent ◄─── Telegram/Discord/etc   │
│  Modal ───────┤            (always-on or serverless)       │
│  Daytona ─────┘                                             │
│                                                             │
│  localhost ───► Docker ────► SSH ────► Cloud                │
└─────────────────────────────────────────────────────────────┘
```

**Six terminal backends:**
1. **Local** — your laptop
2. **Docker** — containerized
3. **SSH** — remote machine
4. **Daytona** — serverless (hibernates when idle)
5. **Singularity** — HPC environments
6. **Modal** — serverless (pay nearly nothing when idle)

**Key insight:** The agent lives in the cloud. You talk to it from Telegram on your phone while it works on a VM.

---

## 4. Model Flexibility: Use Anything

No lock-in. Switch models with one command:

```bash
hermes model  # Interactive model picker
```

**Supported providers:**
- [Nous Portal](https://portal.nousresearch.com) — Nous's own models
- [OpenRouter](https://openrouter.ai) — 200+ models
- [z.ai/GLM](https://z.ai) — GLM models
- [Kimi/Moonshot](https://platform.moonshot.ai)
- [MiniMax](https://www.minimax.io)
- OpenAI, Anthropic, and custom endpoints

---

## 5. Installation

```bash
# One-liner install (Linux, macOS, WSL2)
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash

# Reload shell
source ~/.bashrc  # or: source ~/.zshrc

# Start
hermes
```

**No prerequisites except git.** The installer handles Python, Node.js, dependencies, and the `hermes` command.

---

## 6. Essential Commands

| Command | Purpose |
|---------|---------|
| `hermes` | Start interactive CLI |
| `hermes model` | Choose LLM provider/model |
| `hermes tools` | Configure enabled tools |
| `hermes config set` | Set individual values |
| `hermes gateway` | Start messaging gateway |
| `hermes setup` | Full setup wizard |
| `hermes claw migrate` | Migrate from OpenClaw |
| `hermes update` | Update to latest |
| `hermes doctor` | Diagnose issues |

---

## 7. Interface Options

### Option A: CLI (Terminal UI)
```bash
hermes
```

Full TUI with:
- Multiline editing
- Slash-command autocomplete
- Conversation history
- Interrupt-and-redirect
- Streaming tool output

### Option B: Messaging Platforms
```bash
hermes gateway setup    # Configure Telegram, Discord, etc.
hermes gateway start    # Run the gateway
```

Then talk from: **Telegram, Discord, Slack, WhatsApp, Signal, Email**

Features:
- **Voice memo transcription**
- **Cross-platform conversation continuity**
- Single gateway process handles all platforms

---

## 8. Shared Commands (CLI + Messaging)

| Action | Command |
|--------|---------|
| Start fresh | `/new` or `/reset` |
| Change model | `/model provider:model` |
| Set personality | `/personality name` |
| Retry/undo | `/retry`, `/undo` |
| Context management | `/compress`, `/usage`, `/insights` |
| Browse skills | `/skills` or `/<skill-name>` |

---

## 9. Key Features Deep-Dive

### 9.1 Skills System (procedural memory)
- **Autonomous creation** — After complex tasks, Hermes creates skills
- **Self-improvement** — Skills get better as you use them
- **Skills Hub** — Share and download skills
- **agentskills.io standard** — Compatible with open skill standards

### 9.2 Memory System
```
┌──────────────────────────────────────────────────────────┐
│  Session Memory ──► FTS5 Search ──► LLM Summarization   │
│        │                                                  │
│        ▼                                                  │
│  Persistent Store ◄── Self-nudges ◄── Skill triggers     │
│        │                                                  │
│        ▼                                                  │
│  Honcho Dialectic ──► User Modeling ──► Personalized      │
└──────────────────────────────────────────────────────────┘
```

- **Agent-curated** — Hermes decides what's worth keeping
- **Periodic nudges** — Reminds itself to save important things
- **Cross-session search** — Find things from weeks ago
- **User modeling** — Understands your preferences over time

### 9.3 Scheduled Automations (Cron)
```bash
# Daily reports, nightly backups, weekly audits
# All in natural language, running unattended
```

- Built-in cron scheduler
- Delivers to any platform
- Human-readable scheduling

### 9.4 Subagents & Parallelization
- Spawn **isolated subagents** for parallel workstreams
- Write Python scripts that call tools via RPC
- Collapse multi-step pipelines into zero-context-cost turns

### 9.5 MCP Integration
- Connect any **MCP (Model Context Protocol) server**
- Extend capabilities without code changes

---

## 10. OpenClaw Migration

Coming from OpenClaw? Hermes can import everything:

```bash
# During setup (auto-detects ~/.openclaw)
hermes setup

# Or manually anytime
hermes claw migrate              # Full migration
hermes claw migrate --dry-run    # Preview only
hermes claw migrate --preset user-data  # Skip secrets
```

### What Gets Imported:
- ✅ `SOUL.md` — persona file
- ✅ Memories — `MEMORY.md` and `USER.md`
- ✅ Skills — user-created skills
- ✅ Command allowlist — approval patterns
- ✅ Messaging settings — platform configs
- ✅ API keys — allowlisted secrets
- ✅ TTS assets — workspace audio files

---

## 11. Documentation Map

| Section | URL | Purpose |
|---------|-----|---------|
| Quickstart | `/docs/getting-started/quickstart` | 2-minute start |
| CLI Guide | `/docs/user-guide/cli` | Terminal usage |
| Configuration | `/docs/user-guide/configuration` | All config options |
| Messaging | `/docs/user-guide/messaging` | Platform setup |
| Security | `/docs/user-guide/security` | Command approval, isolation |
| Tools | `/docs/user-guide/features/tools` | 40+ built-in tools |
| Skills | `/docs/user-guide/features/skills` | Skill system |
| Memory | `/docs/user-guide/features/memory` | Memory best practices |
| MCP | `/docs/user-guide/features/mcp` | MCP integration |
| Cron | `/docs/user-guide/features/cron` | Scheduling |
| Architecture | `/docs/developer-guide/architecture` | Code structure |

Full docs: [hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs/)

---

## 12. Architecture Highlights (for Developers)

```
hermes-agent/
├── Agent Loop          # Core conversation + tool execution
├── Terminal Backends   # Local, Docker, SSH, Daytona, Modal
├── Gateway Layer       # Telegram, Discord, Slack, etc.
├── Skills Engine       # Auto-creation, improvement, storage
├── Memory System       # FTS5, LLM compression, Honcho
├── MCP Client          # External capability extension
└── Cron Scheduler      # Time-based task execution
```

**Research features:**
- Batch trajectory generation
- Atropos RL environments
- Trajectory compression for training tool-calling models

---

## 13. Key Takeaways

1. **Self-improving** — Not just an assistant, a learning system
2. **Platform-agnostic** — Talk from anywhere, runs anywhere
3. **Model-flexible** — No vendor lock-in
4. **OpenClaw successor** — Evolution of the same ideas
5. **Research-grade** — Built by Nous Research for serious work

---

## 14. Questions to Explore

1. What skills would auto-create from *your* typical workflows?
2. How does "dialectic user modeling" change an agent's behavior?
3. Would you run this on a $5 VPS, Modal, or locally?
4. How does the learning loop compare to Karpathy's autoresearch approach?
5. What's the migration path if you're currently using OpenClaw?

---

## 15. Next Steps

- **Try it:** `curl -fsSL ... | bash` and `hermes`
- **Configure:** `hermes setup` or `hermes gateway setup`
- **Read:** [Architecture guide](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture)
- **Join:** [Discord](https://discord.gg/NousResearch)

---

**Next reading:** [COBOL → Java Agentic Migration](./openhands-cobol-java.md)
