# Running Local LLM Coding Agents on a 24GB Mac Mini

**Can a Mac Mini with 24GB of unified memory run an AI coding agent locally?** I spent an evening finding out. Here's everything that happened — the configs, the crashes, the infinite loops, and the lessons learned.

## The Setup

- **Machine:** Mac Mini, Apple Silicon, 24GB unified memory
- **LLM Runtime:** [Ollama](https://ollama.com)
- **Coding Agent:** [OpenCode](https://opencode.ai) — an open-source terminal-based AI coding assistant (similar to Claude Code) that supports multiple LLM backends
- **Goal:** Get a local model to read GitHub issues, navigate a Laravel codebase, and create pull requests — fully agentic, multi-step coding workflows

## The Models I Tested

| Model | Type | Model Size | Context Window | Outcome |
|-------|------|-----------|----------------|---------|
| gemma4:26b | Dense | 17 GB | 4k (default) | Tool names wrong (`shell` instead of `bash`) |
| qwen2.5-coder:14b | Dense | 9 GB | 4k (default) | Raw JSON output, no tool execution |
| gemma4:26b | Dense | 17 GB | 16k | **Working** — completed multi-step agentic tasks |
| gemma4:26b | Dense | 17 GB | 24k | Working but under memory pressure |
| qwen3-coder:30b | MoE (3.3B active) | 18 GB | 64k | Unusably slow — too much swap |
| qwen3-coder:30b | MoE (3.3B active) | 18 GB | 32k | Still too slow |
| devstral-small-2:24b | Dense | 15 GB | 32k | 21 GB loaded, tight on memory |
| gemma4:26b | Dense | 17 GB | 16k | Crashed after 45 min — infinite repetition loop |

## Problem 1: Models Can't Find the Tools

Out of the box, both gemma4 and qwen2.5-coder failed to call tools correctly.

**gemma4:26b** tried to call a tool named `shell`, but OpenCode exposes the tool as `bash`:

```
invalid [tool=shell, error=Model tried to call unavailable tool 'shell'.
Available tools: invalid, bash, read, glob, grep, edit, write, task, webfetch, todowrite, skill, question.]
```

**qwen2.5-coder:14b** didn't even attempt a tool call — it printed raw JSON as text output:

```json
{
  "name": "ls",
  "arguments": {}
}
```

### Root Cause

Two things were wrong:

1. **Ollama defaults to a 4096 token context window** regardless of what the model supports. OpenCode's system prompt + tool definitions alone consume several thousand tokens. With only 4k total, the model can't even see the full tool schemas, so it guesses.

2. **`tools: true` wasn't set in the OpenCode config.** Without this flag, OpenCode doesn't tell Ollama to use structured tool calling.

### The Fix

Increase the context window by creating a custom Ollama model:

```bash
# Create a Modelfile
cat <<'EOF' > Modelfile
FROM gemma4:26b
PARAMETER num_ctx 16384
EOF

# Create the custom model
ollama create gemma4:26b-16k -f Modelfile
```

And enable tool calling in OpenCode's config (`~/.config/opencode/opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/gemma4:26b-16k",
  "provider": {
    "ollama": {
      "models": {
        "gemma4:26b-16k": {
          "_launch": true,
          "name": "gemma4:26b (16k ctx)",
          "tools": true
        }
      },
      "name": "Ollama",
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      }
    }
  }
}
```

After this, gemma4:26b with 16k context **worked**. It successfully listed GitHub issues, read issue details, created a feature branch, and started reading source files.

## Problem 2: Memory Is the Real Constraint

With 24GB of unified memory, everything is shared between the OS, apps, and the model. Here's what the memory usage looked like across configurations:

| Configuration | Memory Used | GPU Offload | Free Memory | Usable? |
|--------------|-------------|-------------|-------------|---------|
| gemma4:26b @ 16k ctx | 20 GB | 87% GPU | 12% | Yes |
| gemma4:26b @ 24k ctx | 21 GB | 87% GPU | 7% | Barely |
| qwen3-coder:30b @ 64k ctx | 25 GB | 71% GPU | 7% | No — swap thrashing |
| qwen3-coder:30b @ 32k ctx | 22 GB | 83% GPU | 7% | No — too slow |
| devstral-small-2:24b @ 32k ctx | 21 GB | 84% GPU | 7% | Marginal |

The sweet spot on this machine is **20 GB total** — that leaves enough headroom for macOS, a terminal, and the coding agent itself. Anything above that causes swap thrashing, which makes inference painfully slow even if the model technically loads.

### What Eats Your Memory

It's not just Ollama. On a constrained machine, everything counts:

| Process | Memory |
|---------|--------|
| Ollama model runner | 10-20 GB |
| OpenCode | ~500 MB |
| Chrome | 600 MB+ |
| Claude Code | ~360 MB |
| JetBrains Toolbox | ~340 MB |
| Terminal | ~350 MB |
| WindowServer | ~460 MB |

Close your browser and IDE if you want every last megabyte for inference.

## Problem 3: The Spectacular Crash

The most revealing failure happened when gemma4:26b attempted a multi-step task: "read GitHub issue #29 and create a PR to fix it."

It started well — read the issue, created a branch, found the right file. Then it tried to write a file and got the parameter name wrong (`path` instead of `filePath`). When the tool rejected the call twice, the model entered its "thinking" mode to debug the error.

What followed was a **45-minute infinite repetition loop**:

```
Actually, I'll try ls -la /.
Actually, I'll try ls -la /.
Actually, I'll try ls -la /.
Actually, I'll try ls -la /.
Actually, I'll try ls -la /.
[... repeated thousands of times until context exhaustion]
```

The model consumed its entire context window with repetitive text, then crashed. This is a known failure mode of local models — they lack the guardrails and recovery mechanisms that frontier cloud models have.

## The Hardware Question

I looked at dedicated GPU servers to see what it would take to run these models properly:

| Server | GPU VRAM | RAM | Can run 30B+ with large ctx? | Monthly cost |
|--------|----------|-----|------------------------------|-------------|
| **Mac Mini** | 24 GB (unified) | 24 GB | No | One-time purchase |
| **Hetzner GEX44** | 20 GB (RTX 4000) | 64 GB | No — same VRAM bottleneck | ~€ |
| **Hetzner GEX131** | 96 GB (RTX PRO 6000) | 256 GB | Yes — comfortably | €€€ |

The GEX44 would hit the same wall — 20GB VRAM can't fit a 30B model plus a useful context window. You need 48GB+ VRAM to run models that are actually good at agentic coding with enough context.

## What Actually Works on 24GB

**gemma4:26b with 16k context** is the sweet spot for this hardware. It can:

- List and read GitHub issues
- Navigate a codebase (glob, grep, read files)  
- Create branches
- Start implementing changes

It **cannot** reliably:

- Complete multi-step tasks requiring 5+ tool calls
- Recover from tool call errors
- Maintain coherence over long reasoning chains
- Handle tasks that fill the context window

## Verdict

**Local LLM coding agents on consumer hardware are not ready for production agentic workflows.** The models that fit in 24GB of memory are not reliable enough for multi-step tool use, and the models that are reliable enough don't fit.

What works today:
- **Simple, single-turn tasks** — explain code, generate a function, answer questions about a file
- **Short agentic chains** (2-3 tool calls) — list issues, read a file, suggest a fix

What doesn't:
- **Full agentic coding** — read issue, explore codebase, implement fix, run tests, create PR
- **Error recovery** — one wrong tool call can spiral into an infinite loop
- **Long sessions** — context fills up, model loses coherence

For serious agentic coding work, use a cloud API. Keep local models for quick tasks where latency matters more than capability. The gap will close — models are getting more efficient and better at tool use with every release — but as of April 2026, consumer hardware isn't there yet.

## Reproducing This Experiment

All configurations used in this experiment are in the [`configs/`](configs/) directory:

- [`configs/opencode.json`](configs/opencode.json) — Full OpenCode configuration with all tested models
- [`configs/Modelfile.gemma4-16k`](configs/Modelfile.gemma4-16k) — Gemma4 26B with 16k context (recommended)
- [`configs/Modelfile.gemma4-24k`](configs/Modelfile.gemma4-24k) — Gemma4 26B with 24k context
- [`configs/Modelfile.qwen3-coder-32k`](configs/Modelfile.qwen3-coder-32k) — Qwen3-Coder 30B with 32k context
- [`configs/Modelfile.qwen3-coder-64k`](configs/Modelfile.qwen3-coder-64k) — Qwen3-Coder 30B with 64k context
- [`configs/Modelfile.devstral-32k`](configs/Modelfile.devstral-32k) — Devstral Small 2 with 32k context

### Quick Start

```bash
# Install Ollama
brew install ollama

# Pull a model
ollama pull gemma4:26b

# Create the 16k context variant
ollama create gemma4:26b-16k -f configs/Modelfile.gemma4-16k

# Copy the OpenCode config
cp configs/opencode.json ~/.config/opencode/opencode.json

# Run OpenCode
npx opencode@latest
```

## Models Worth Trying Next

- **qwen3-coder-next** (80B MoE, 3B active, 52GB) — purpose-built for coding agents, needs more VRAM
- **devstral-small-2** on a 48GB+ machine — strong SWE-bench scores, needs breathing room
- **qwen3.5:9b** — small enough to leave room for 64k+ context, but may be too weak for agentic work

---

*Tested on April 8, 2026. Models and tooling evolve fast — your mileage may vary with newer releases.*
