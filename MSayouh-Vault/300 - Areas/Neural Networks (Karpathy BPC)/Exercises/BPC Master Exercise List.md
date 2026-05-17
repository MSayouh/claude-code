---
tags: [karpathy, bpc, exercises, todo]
---

# BPC Master Exercise List

> *"You should be able to implement it. Not use it — implement it."*

Track your progress through every exercise in the BPC knowledge base.

---

## Level 1 — Micrograd & Backprop

From [[../Micrograd — Autograd From Scratch]] and [[../Backpropagation Deep Dive]]:

```
Micrograd
[ ] Implement __sub__, __pow__, __truediv__, __neg__ for Value
[ ] Implement relu() activation
[ ] Implement exp() and log() with correct backward
[ ] Implement a numerical gradient checker as a utility function
[ ] Train MLP on a 2D classification problem (XOR first, then moons)
[ ] Profile scalar autograd vs PyTorch tensor speed

Backprop
[ ] Implement backprop for sigmoid, exp, log, pow manually
[ ] Derive the gradient of softmax analytically
[ ] Derive the combined gradient of softmax + cross-entropy ("backprop ninja")
[ ] Write backprop for a 2-layer network by hand (no autograd)
[ ] Experiment: vanishing gradients in a 10-layer sigmoid net
[ ] Implement gradient clipping; trigger an explosion, then fix it
```

---

## Level 2 — MLP & Makemore

From [[../MLP From Scratch]] and [[../Makemore — Statistical to Neural LM]]:

```
Statistical Model
[ ] Train bigram model; measure NLL (~2.45)
[ ] Verify bigram NN ≡ counting (same W.exp() as count matrix)

MLP
[ ] Train MLP (block_size=3, n_embd=10, n_hidden=200); beat NLL 2.2
[ ] Implement BatchNorm from scratch; match torch.nn.BatchNorm1d output
[ ] Visualize 2D character embeddings; label every cluster
[ ] Experiment with block_size = 5, 8; measure improvement
[ ] Fix the initialization problem: measure starting loss before/after fix

Diagnostics
[ ] Build activation diagnostic (mean, std, saturation %)
[ ] Plot data:grad ratio for each parameter after training
[ ] Implement WaveNet-style hierarchical architecture; verify FlattenConsecutive
```

---

## Level 3 — Attention & Transformers

From [[../Attention and Transformers]] and [[../nanoGPT — GPT From Scratch]]:

```
Attention
[ ] Implement single-head attention; verify output shapes at each step
[ ] Implement multi-head attention from scratch (no nn.MultiheadAttention)
[ ] Implement causal mask; verify that token t can only attend to t' ≤ t
[ ] Implement a full Transformer block with residual + LayerNorm

nanoGPT
[ ] Train character-level GPT on Shakespeare (or names.txt)
[ ] Sample coherent text from the trained model
[ ] Implement weight tying (embedding ↔ output head)
[ ] Add cosine LR schedule with warmup
[ ] Add gradient clipping
[ ] Visualize attention weights: what does each head attend to?

Scale
[ ] Load GPT-2 weights from HuggingFace; verify loss matches
[ ] Fine-tune GPT-2 on a custom dataset
```

---

## Level 4 — Tokenization

From [[../Tokenization]]:

```
[ ] Implement BPE from scratch; verify encode/decode roundtrip
[ ] Use tiktoken to tokenize 20 varied strings; understand every split
[ ] Implement BasicTokenizer (train, encode, decode)
[ ] Train on a Wikipedia paragraph; measure compression ratio
[ ] Compare tokenization across 3 languages; measure token/word ratio
[ ] Build vocabulary visualizer: display each token as its string
[ ] Implement RegexTokenizer (pre-tokenize on regex before BPE)
```

---

## Level 5 — Modern LLMs

From [[../Training Modern LLMs]]:

```
Pretraining
[ ] Write a data preprocessing pipeline (download → filter → tokenize → shard)
[ ] Implement Chinchilla compute-optimal formula for given FLOP budget
[ ] Train a GPT-2 scale model on WebText (requires GPU)

SFT
[ ] Format a small Q&A dataset in ChatML format
[ ] Fine-tune a small model with masked loss on assistant turns only

RLHF / DPO
[ ] Implement the Bradley-Terry reward model loss
[ ] Implement DPO loss; verify it reduces to 0 for perfectly ranked pairs
[ ] Train a reward model on 100 synthetic preference pairs
```

---

## Level 6 — Systems (LLM.c)

From [[../LLM dot C]]:

```
[ ] Clone karpathy/llm.c; compile; run train_gpt2.c
[ ] Read train_gpt2.c completely; comment every function in your own words
[ ] Write a simple CUDA kernel: vector addition with __global__ function
[ ] Write matmul kernel; compare to cuBLAS (expect 10-100x gap)
[ ] Count FLOPs for attention forward pass manually; verify with profiler
[ ] Profile training: percentage of time in attention vs FFN vs overhead
[ ] Implement attention_forward in C (no CUDA); match nanoGPT output
```

---

## Suggested Schedule

| Week | Focus | Goal |
|------|-------|------|
| 1–2 | Level 1 (Micrograd) | Implement micrograd; pass gradient check |
| 3–4 | Level 2 (MLP) | Train MLP on names; NLL < 2.2 |
| 5–6 | Level 3 (Transformer) | Train nanoGPT on Shakespeare |
| 7 | Level 4 (Tokenization) | Implement BPE; train on real data |
| 8–9 | Level 5 (Modern LLMs) | Fine-tune GPT-2 |
| 10+ | Level 6 (Systems) | Read llm.c; write a CUDA kernel |

**One rule:** Complete each level before moving to the next. The pyramid collapses if you skip the base.

---

## Progress Tracker

| Level | Exercises Total | Completed | % Done |
|-------|----------------|-----------|--------|
| 1 — Micrograd & Backprop | 12 | 0 | 0% |
| 2 — MLP & Makemore | 12 | 0 | 0% |
| 3 — Attention & Transformers | 10 | 0 | 0% |
| 4 — Tokenization | 7 | 0 | 0% |
| 5 — Modern LLMs | 9 | 0 | 0% |
| 6 — Systems (LLM.c) | 7 | 0 | 0% |
| **Total** | **57** | **0** | **0%** |

---

*Update this table as you complete exercises. The number next to each item is the payoff: you will understand something that most "AI engineers" don't.*
