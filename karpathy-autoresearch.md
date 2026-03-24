# Karpathy's AutoResearch: Autonomous AI Research on a Single GPU

> **Source:** [karpathy/autoresearch](https://github.com/karpathy/autoresearch)  
> **Complexity:** Intermediate (assumes basic PyTorch/LLM knowledge)  
> **Time to digest:** 30-45 minutes

---

## 1. The Big Picture: What Is This?

**AutoResearch** is Andrej Karpathy's experiment in *fully autonomous AI research*. The idea is mind-bending:

> Give an AI agent a small but real LLM training setup and let it experiment autonomously overnight. You wake up to a log of experiments and (hopefully) a better model.

### The Vision
Karpathy frames this as the beginning of a new era. Where "frontier AI research used to be done by meat computers in between eating, sleeping..." — now it's the domain of "autonomous swarms of AI agents running across compute cluster megastructures."

This repo is intentionally minimal — it's the *seed* of that future.

---

## 2. How It Works (The Core Loop)

```
┌─────────────────────────────────────────────────────────────┐
│  AGENT ──► READS program.md ──► EDITS train.py            │
│                                    │                        │
│                                    ▼                        │
│                             TRAINS for 5 min                │
│                                    │                        │
│                                    ▼                        │
│                          CHECK val_bpb (lower = better)     │
│                                    │                        │
│                         KEEP or DISCARD changes             │
│                                    │                        │
│                                    ▼                        │
│                              REPEAT...                      │
└─────────────────────────────────────────────────────────────┘
```

**Key constraint:** Training always runs for exactly **5 minutes** (wall clock). This makes experiments **directly comparable** regardless of what changes the agent makes to model size, batch size, architecture, etc.

**Metric used:** `val_bpb` (validation bits per byte) — lower is better, and vocab-size-independent.

---

## 3. The Three Files That Matter

| File | Purpose | Who Modifies |
|------|---------|--------------|
| `prepare.py` | Constants, data prep, tokenizer training, dataloader, evaluation | **Human only** — fixed |
| `train.py` | Full GPT model, optimizer (Muon + AdamW), training loop | **AI Agent** — this is the playground |
| `program.md` | Instructions/context for the agent — essentially a "skill" | **Human** — you iterate this |

### File Structure
```
autoresearch/
├── prepare.py      # Don't touch
├── train.py        # Agent edits this
├── program.md      # Your instructions to the agent
└── pyproject.toml  # Dependencies
```

---

## 4. Key Design Principles

### 1. Single File Modification
The agent **only touches `train.py`**. This keeps:
- Scope manageable
- Diffs reviewable
- Context window focused

### 2. Fixed Time Budget
- Always 5 minutes of training
- ~12 experiments/hour
- ~100 experiments while you sleep
- Results **not comparable** across different hardware (by design)

### 3. Self-Contained
- PyTorch + small packages only
- No distributed training
- No complex configs
- **One GPU, one file, one metric**

---

## 5. Quick Start

### Prerequisites
- Single **NVIDIA GPU** (tested on H100)
- Python 3.10+
- [`uv`](https://docs.astral.sh/uv/) (project manager)

### Setup
```bash
# 1. Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. Install dependencies
uv sync

# 3. Download data & train tokenizer (~2 min, one-time)
uv run prepare.py

# 4. Test with manual run (~5 min)
uv run train.py
```

### Going Autonomous
Once setup works:

1. Open the repo in Claude/Codex (your AI coding agent)
2. **Disable all permissions** — the agent should only edit files
3. Prompt: *"Hi have a look at program.md and let's kick off a new experiment! let's do the setup first."*

The agent reads `program.md` and starts experimenting.

---

## 6. What's Inside `train.py`?

This is the *entire* model/training code the agent can modify:

**Current architecture highlights:**
- GPT-style transformer
- **Muon optimizer** + AdamW (interesting choice — Muon is a newer optimizer)
- **Depth** (default: 8) — primary knob for model complexity
- **WINDOW_PATTERN**: `"SSSL"` (alternating banded attention) or `"L"` (full attention)
- Configurable: vocab_size, batch sizes, architecture details

**The agent can change:**
- Model architecture (layers, heads, dims)
- Optimization strategy
- Hyperparameters
- Attention patterns
- Batch sizes
- ...anything in the file

---

## 7. Running on Smaller Hardware

The default assumes an H100. For smaller setups (MacBooks, consumer GPUs):

### Recommended Tweaks

| Parameter | Default | Smaller Compute |
|-----------|---------|-----------------|
| Dataset | FineWeb-edu | [TinyStories](https://huggingface.co/datasets/karpathy/tinystories-gpt4-clean) (lower entropy) |
| `vocab_size` | 8192 | Try 4096, 2048, 1024, or 256 (byte-level) |
| `MAX_SEQ_LEN` | (check prepare.py) | Lower to 256 |
| `DEPTH` | 8 | Lower to 4 |
| `WINDOW_PATTERN` | "SSSL" | Use "L" (banded attention is inefficient on small hardware) |
| `TOTAL_BATCH_SIZE` | (check train.py) | Lower to 2^14 (~16K) or less |

### Community Forks
- [miolini/autoresearch-macos](https://github.com/miolini/autoresearch-macos) — MacOS
- [trevin-creator/autoresearch-mlx](https://github.com/trevin-creator/autoresearch-mlx) — MacOS (MLX)
- [jsegov/autoresearch-win-rtx](https://github.com/jsegov/autoresearch-win-rtx) — Windows
- [andyluo7/autoresearch](https://github.com/andyluo7/autoresearch) — AMD

---

## 8. Key Takeaways

1. **This is a research paradigm**, not just code. The human programs `program.md` (instructions), the AI programs `train.py` (experiments).

2. **Time-bounded experiments** make results comparable regardless of architecture changes.

3. **Minimalism is intentional.** Three files, one metric, no distributed training. The complexity is in the *search space*, not the infrastructure.

4. **"Research org code" is the next frontier.** How do you write `program.md` to get the fastest research progress? How do you add more agents?

---

## 9. Further Context

- **Tweet 1:** [Introduction thread](https://x.com/karpathy/status/2029701092347630069)
- **Tweet 2:** [More details](https://x.com/karpathy/status/2031135152349524125)
- **Dummy's Guide:** [Extra context for beginners](https://x.com/hooeem/status/2030720614752039185)
- **Parent repo:** [nanochat](https://github.com/karpathy/nanochat) — full implementation with Flash Attention, broader platform support

---

## 10. Questions to Ponder

1. What would *you* put in `program.md` to guide the agent effectively?
2. How could multiple agents collaborate on this?
3. What other domains could use this "autonomous experimentation" pattern?
4. How do you prevent the agent from getting stuck in local minima?

---

**Next steps:** Try running it, or read about [Hermes Agent](./nousresearch-hermes-agent.md) next.
