---
tags: [moc, area/ai, karpathy, neural-nets, bpc]
---

# Neural Networks — Karpathy BPC Map of Content

> BPC: **Build** it from scratch. **Practice** until it's reflex. **Compute** your way to understanding.
> — Karpathy's operating philosophy

---

## What Is BPC?

Karpathy's learning doctrine, distilled:

| Letter | Meaning | In Practice |
|--------|---------|-------------|
| **B** | **Build** | Never use a black box you don't understand. Implement micrograd before PyTorch. |
| **P** | **Practice** | Implement. Fail. Debug. Implement again. The code is the understanding. |
| **C** | **Compute** | Think numerically. Run the numbers. Check your gradients. Read the CUDA kernel. |

> *"I think the best way to understand something is to implement it. Not use it — implement it."*
> — Karpathy

---

## The Zero to Hero Curriculum

```
Stage 1: Foundations
  → [[Micrograd — Autograd From Scratch]]          Build autodiff engine in ~150 lines
  → [[Backpropagation Deep Dive]]                   Chain rule. Manual backprop. Ninja tricks.
  → [[MLP From Scratch]]                            Bigram → MLP → BatchNorm

Stage 2: Language Models
  → [[Makemore — Statistical to Neural LM]]         n-gram → MLP → WaveNet
  → [[Attention and Transformers]]                  Self-attention built from scratch
  → [[nanoGPT — GPT From Scratch]]                 Full GPT in ~300 lines of PyTorch

Stage 3: Modern LLMs
  → [[Tokenization]]                               BPE, sentencepiece, tiktokenizer
  → [[Training Modern LLMs]]                       Pretraining → SFT → RLHF
  → [[LLM dot C]]                                  C/CUDA implementation from scratch

Stage 4: Philosophy & Mental Models
  → [[Software 2.0]]                               The paradigm shift
  → [[Karpathy's Heuristics]]                      Tricks, rules, intuitions built over years
```

---

## Core Notes

### Foundations
- [[Micrograd — Autograd From Scratch|Micrograd: Autograd From Scratch]]
- [[Backpropagation Deep Dive|Backpropagation Deep Dive]]
- [[MLP From Scratch|MLP From Scratch]]

### Language Models
- [[Makemore — Statistical to Neural LM|Makemore: Statistical → Neural LM]]
- [[Attention and Transformers|Attention & Transformers]]
- [[nanoGPT — GPT From Scratch|nanoGPT: GPT From Scratch]]

### Modern LLMs
- [[Tokenization|Tokenization]]
- [[Training Modern LLMs|Training Modern LLMs]]
- [[LLM dot C|LLM.c: C/CUDA From Scratch]]

### Philosophy
- [[Software 2.0|Software 2.0]]
- [[Karpathy's Heuristics|Karpathy's Heuristics & Mental Models]]

---

## Karpathy's Style Guide for These Notes

These notes are written the way Karpathy teaches:

1. **Start with the simplest possible thing** — a 2-neuron network, a bigram model
2. **Add complexity only when the simpler version breaks** — earn each abstraction
3. **The code is the explanation** — no pseudocode, only runnable Python/PyTorch
4. **Check your gradients** — numerically verify before trusting
5. **Name things what they are** — no clever variable names, clarity over brevity
6. **The big picture first, then the details** — orient before diving
7. **"Let's be very careful here"** — slow down at the hard parts

---

## Prerequisites

Before Stage 1:
- Python fluency
- Linear algebra: vectors, matrices, matrix multiply
- Calculus: derivatives, chain rule (conceptual is fine)
- `numpy` basics

If you're shaky on any of these, fix that first. Karpathy is explicit: *"You can't shortcut the foundations."*

---

## Karpathy's Key Repos (Study These)

| Repo | What to learn |
|------|-------------|
| `karpathy/micrograd` | Autograd from scratch — the ur-example |
| `karpathy/makemore` | Language modeling from bigram to WaveNet |
| `karpathy/nanoGPT` | GPT in PyTorch, production-quality but minimal |
| `karpathy/llm.c` | Full LLM training in pure C/CUDA |
| `karpathy/minbpe` | BPE tokenizer from scratch |

---

## Active Projects Linked

- [[../../../200 - Projects/Active/Agent SDK Mastery|Agent SDK Mastery]] — Build agents on top of LLMs
- [[../AI & Claude Development/MOC - Claude Development|Claude Development]] — Apply BPC understanding to Claude
