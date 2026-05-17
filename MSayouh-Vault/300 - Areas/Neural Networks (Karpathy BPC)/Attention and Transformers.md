---
tags: [karpathy, bpc, attention, transformers, neural-nets]
---

# Attention & Transformers — Built From Scratch

> *"The self-attention mechanism is the most important and novel part of the Transformer. Everything else is basically existing technology."*
> — Karpathy

---

## The Problem Attention Solves

RNNs process sequences left-to-right. Distant dependencies get "forgotten." The gradient has to flow through every step to reach the start.

**Attention's solution:** Every token talks directly to every other token. Distance doesn't matter. O(n²) computation, but full connectivity.

---

## Self-Attention: The Fundamental Operation

### The intuition

Each token emits three vectors:
- **Query (Q):** "What am I looking for?"
- **Key (K):** "What do I contain?"
- **Value (V):** "What do I communicate if attended to?"

Attention score between tokens i and j: `score(i,j) = Q_i · K_j`

High score = "these tokens are relevant to each other."

### The formula

```
Attention(Q, K, V) = softmax(Q K^T / √d_k) V
```

- `Q K^T` → dot products between all query-key pairs → (T, T) matrix
- `/ √d_k` → scale to prevent softmax saturation in high dimensions
- `softmax(...)` → normalize to get attention weights (each row sums to 1)
- `* V` → weighted sum of values

---

## Building Self-Attention From Scratch

```python
import torch
import torch.nn.functional as F

torch.manual_seed(1337)
B, T, C = 4, 8, 32    # Batch, Time (sequence length), Channels (embed dim)
x = torch.randn(B, T, C)

# Single head self-attention
head_size = 16
key   = torch.nn.Linear(C, head_size, bias=False)
query = torch.nn.Linear(C, head_size, bias=False)
value = torch.nn.Linear(C, head_size, bias=False)

k = key(x)    # (B, T, head_size)
q = query(x)  # (B, T, head_size)
v = value(x)  # (B, T, head_size)

# Compute attention scores
wei = q @ k.transpose(-2, -1)         # (B, T, T)
wei = wei * head_size ** -0.5          # Scale by √d_k

# CAUSAL MASK: tokens can only attend to previous tokens
tril = torch.tril(torch.ones(T, T))
wei = wei.masked_fill(tril == 0, float('-inf'))   # Future = -inf

wei = F.softmax(wei, dim=-1)           # (B, T, T) — rows sum to 1

# Weighted sum of values
out = wei @ v                          # (B, T, head_size)

print(out.shape)  # (4, 8, 16)
```

### Why the Causal Mask?

```python
# Without mask: every token sees every other token (valid for encoder)
# With mask: each token only sees past tokens (required for decoder/LM)

# The mask forces -inf before softmax → exp(-inf) = 0 → zero attention to future
# This makes the model autoregressive: can only use past context to predict next token

tril = torch.tril(torch.ones(T, T))
# [[1, 0, 0, 0, 0, 0, 0, 0],
#  [1, 1, 0, 0, 0, 0, 0, 0],
#  [1, 1, 1, 0, 0, 0, 0, 0],
#  ...
#  [1, 1, 1, 1, 1, 1, 1, 1]]
```

---

## Multi-Head Attention

Run multiple attention heads in parallel, each learning different "what to attend to":

```python
class Head(torch.nn.Module):
    """Single head of self-attention."""
    def __init__(self, head_size, n_embd, block_size, dropout=0.0):
        super().__init__()
        self.key   = torch.nn.Linear(n_embd, head_size, bias=False)
        self.query = torch.nn.Linear(n_embd, head_size, bias=False)
        self.value = torch.nn.Linear(n_embd, head_size, bias=False)
        self.register_buffer('tril', torch.tril(torch.ones(block_size, block_size)))
        self.dropout = torch.nn.Dropout(dropout)

    def forward(self, x):
        B, T, C = x.shape
        k = self.key(x)    # (B, T, hs)
        q = self.query(x)  # (B, T, hs)
        v = self.value(x)  # (B, T, hs)

        # Attention scores
        wei = q @ k.transpose(-2, -1) * k.shape[-1] ** -0.5  # (B, T, T)
        wei = wei.masked_fill(self.tril[:T, :T] == 0, float('-inf'))
        wei = F.softmax(wei, dim=-1)
        wei = self.dropout(wei)

        return wei @ v  # (B, T, hs)

class MultiHeadAttention(torch.nn.Module):
    def __init__(self, num_heads, head_size, n_embd, block_size, dropout=0.0):
        super().__init__()
        self.heads = torch.nn.ModuleList([
            Head(head_size, n_embd, block_size, dropout) for _ in range(num_heads)
        ])
        self.proj = torch.nn.Linear(head_size * num_heads, n_embd)
        self.dropout = torch.nn.Dropout(dropout)

    def forward(self, x):
        out = torch.cat([h(x) for h in self.heads], dim=-1)  # (B, T, hs*num_heads)
        return self.dropout(self.proj(out))                    # (B, T, n_embd)
```

---

## The Full Transformer Block

```python
class FeedForward(torch.nn.Module):
    """Position-wise feed-forward network. Applied to each token independently."""
    def __init__(self, n_embd, dropout=0.0):
        super().__init__()
        self.net = torch.nn.Sequential(
            torch.nn.Linear(n_embd, 4 * n_embd),   # 4x expansion (from paper)
            torch.nn.ReLU(),
            torch.nn.Linear(4 * n_embd, n_embd),
            torch.nn.Dropout(dropout),
        )

    def forward(self, x):
        return self.net(x)

class Block(torch.nn.Module):
    """Transformer block: communication (attention) + computation (FFN)."""
    def __init__(self, n_embd, n_head, block_size, dropout=0.0):
        super().__init__()
        head_size = n_embd // n_head
        self.sa = MultiHeadAttention(n_head, head_size, n_embd, block_size, dropout)
        self.ffn = FeedForward(n_embd, dropout)
        self.ln1 = torch.nn.LayerNorm(n_embd)
        self.ln2 = torch.nn.LayerNorm(n_embd)

    def forward(self, x):
        x = x + self.sa(self.ln1(x))    # Residual connection + attention
        x = x + self.ffn(self.ln2(x))   # Residual connection + FFN
        return x
```

**The two residual connections are critical.** They provide gradient highways through the entire network. Without them, deep transformers are untrainable.

**Pre-LayerNorm vs Post-LayerNorm:** The original "Attention Is All You Need" paper uses post-LN: `LayerNorm(x + SubLayer(x))`. Modern practice (including GPT-2) uses pre-LN: `x + SubLayer(LayerNorm(x))`. Pre-LN trains more stably.

---

## Positional Encoding

Self-attention is **permutation invariant** — it doesn't know token order. We fix this by adding position information to embeddings.

### Learned (GPT-style)
```python
# Just learn position embeddings — simple and works well
position_embedding_table = torch.nn.Embedding(block_size, n_embd)

# In forward:
tok_emb = token_embedding_table(idx)               # (B, T, n_embd)
pos_emb = position_embedding_table(torch.arange(T))  # (T, n_embd)
x = tok_emb + pos_emb                               # Broadcast: (B, T, n_embd)
```

### Sinusoidal (Original paper)
```python
# Fixed, not learned. Pattern: alternating sin/cos at different frequencies
# PE(pos, 2i)   = sin(pos / 10000^(2i/d_model))
# PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))
```

GPT uses learned. It works as well or better and is simpler.

---

## Flash Attention (Modern Efficiency)

Standard attention materializes the full (T, T) attention matrix in GPU memory. For long sequences (T=8192+), this is O(T²) memory.

**Flash Attention** (Dao et al. 2022) computes exact attention without materializing the full matrix, using a tiling strategy:

```python
# PyTorch 2.0+ has Flash Attention built in:
with torch.backends.cuda.sdp_kernel(enable_flash=True):
    out = F.scaled_dot_product_attention(q, k, v, is_causal=True)
    # Faster + uses less memory. Same mathematical result.
```

**Why it matters for BPC:** This is the kind of optimization that goes from "theory" to "production." Understanding Flash Attention means understanding why LLMs can have 100k context windows.

---

## Key Intuitions — Karpathy's Mental Models

### Attention as soft database lookup
```
Query Q: the search query
Keys  K: the database keys
Values V: the database values

Attention = "fuzzy" retrieval: find keys most similar to query,
            return weighted combination of their values
```

### Tokens as communicators
```
Each layer:
1. COMMUNICATION (attention): tokens gather info from each other
2. COMPUTATION (FFN): each token processes its gathered info independently

Attention: tokens talk to each other
FFN: each token thinks for itself
```

### Why n_embd must equal n_head * head_size
```python
n_embd = 64
n_head = 8
head_size = n_embd // n_head   # = 8

# Each head gets 8 dims of the 64. They concatenate back to 64.
# Linear projection then mixes them back: (64 → 64)
```

---

## Exercises (BPC — Do These)

```
[ ] Implement single-head attention and verify shapes at each step
[ ] Implement multi-head attention from scratch (no nn.MultiheadAttention)
[ ] Implement a full Transformer block with residual connections and LayerNorm
[ ] Train a character-level GPT on names.txt or Shakespeare
[ ] Visualize attention weights: what does each head attend to?
[ ] Implement Flash Attention manually (educational — not for production)
[ ] Read: "Attention Is All You Need" (Vaswani et al. 2017) — the original paper
[ ] Read: Karpathy's annotated nanoGPT (every line is commented)
[ ] Experiment: what happens when you remove the causal mask?
```
