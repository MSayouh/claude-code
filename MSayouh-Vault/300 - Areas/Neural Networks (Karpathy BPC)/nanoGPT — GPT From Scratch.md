---
tags: [karpathy, bpc, gpt, language-model, transformers]
---

# nanoGPT — GPT From Scratch

> *"nanoGPT is the simplest, fastest repository for training/finetuning medium-sized GPTs. It's a ~300 line file and yet it trains GPT-2 124M. If you have some dataset you want to try training on, and you want to understand the code completely, nanoGPT might be for you."*
> — Karpathy

---

## The Complete GPT in ~300 Lines

This is the entire model. Study every line.

```python
import torch
import torch.nn as nn
from torch.nn import functional as F

# ── Hyperparameters ──────────────────────────────────────────────────────────
batch_size = 64      # Sequences per batch
block_size = 256     # Maximum context length
max_iters = 5000
eval_interval = 500
learning_rate = 3e-4
device = 'cuda' if torch.cuda.is_available() else 'cpu'
eval_iters = 200
n_embd = 384         # Embedding dimension
n_head = 6           # Attention heads
n_layer = 6          # Transformer blocks
dropout = 0.2
# ─────────────────────────────────────────────────────────────────────────────

torch.manual_seed(1337)

# ── Data ─────────────────────────────────────────────────────────────────────
with open('input.txt', 'r', encoding='utf-8') as f:
    text = f.read()

chars = sorted(set(text))
vocab_size = len(chars)
stoi = {ch:i for i,ch in enumerate(chars)}
itos = {i:ch for i,ch in enumerate(chars)}
encode = lambda s: [stoi[c] for c in s]
decode = lambda l: ''.join([itos[i] for i in l])

data = torch.tensor(encode(text), dtype=torch.long)
n = int(0.9 * len(data))
train_data = data[:n]
val_data = data[n:]

def get_batch(split):
    d = train_data if split == 'train' else val_data
    ix = torch.randint(len(d) - block_size, (batch_size,))
    x = torch.stack([d[i:i+block_size] for i in ix])
    y = torch.stack([d[i+1:i+block_size+1] for i in ix])
    return x.to(device), y.to(device)

@torch.no_grad()
def estimate_loss():
    out = {}
    model.eval()
    for split in ['train', 'val']:
        losses = torch.zeros(eval_iters)
        for k in range(eval_iters):
            X, Y = get_batch(split)
            logits, loss = model(X, Y)
            losses[k] = loss.item()
        out[split] = losses.mean()
    model.train()
    return out

# ── Model ─────────────────────────────────────────────────────────────────────
class Head(nn.Module):
    def __init__(self, head_size):
        super().__init__()
        self.key   = nn.Linear(n_embd, head_size, bias=False)
        self.query = nn.Linear(n_embd, head_size, bias=False)
        self.value = nn.Linear(n_embd, head_size, bias=False)
        self.register_buffer('tril', torch.tril(torch.ones(block_size, block_size)))
        self.dropout = nn.Dropout(dropout)

    def forward(self, x):
        B, T, C = x.shape
        k = self.key(x)
        q = self.query(x)
        wei = q @ k.transpose(-2, -1) * k.shape[-1] ** -0.5
        wei = wei.masked_fill(self.tril[:T,:T] == 0, float('-inf'))
        wei = F.softmax(wei, dim=-1)
        wei = self.dropout(wei)
        return wei @ self.value(x)

class MultiHeadAttention(nn.Module):
    def __init__(self, num_heads, head_size):
        super().__init__()
        self.heads = nn.ModuleList([Head(head_size) for _ in range(num_heads)])
        self.proj = nn.Linear(head_size * num_heads, n_embd)
        self.dropout = nn.Dropout(dropout)

    def forward(self, x):
        out = torch.cat([h(x) for h in self.heads], dim=-1)
        return self.dropout(self.proj(out))

class FeedFoward(nn.Module):
    def __init__(self, n_embd):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(n_embd, 4 * n_embd),
            nn.ReLU(),
            nn.Linear(4 * n_embd, n_embd),
            nn.Dropout(dropout),
        )

    def forward(self, x):
        return self.net(x)

class Block(nn.Module):
    def __init__(self, n_embd, n_head):
        super().__init__()
        head_size = n_embd // n_head
        self.sa = MultiHeadAttention(n_head, head_size)
        self.ffwd = FeedFoward(n_embd)
        self.ln1 = nn.LayerNorm(n_embd)
        self.ln2 = nn.LayerNorm(n_embd)

    def forward(self, x):
        x = x + self.sa(self.ln1(x))
        x = x + self.ffwd(self.ln2(x))
        return x

class GPTLanguageModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.token_embedding_table    = nn.Embedding(vocab_size, n_embd)
        self.position_embedding_table = nn.Embedding(block_size, n_embd)
        self.blocks = nn.Sequential(*[Block(n_embd, n_head=n_head) for _ in range(n_layer)])
        self.ln_f = nn.LayerNorm(n_embd)    # Final layer norm
        self.lm_head = nn.Linear(n_embd, vocab_size)

        # Weight initialization
        self.apply(self._init_weights)

    def _init_weights(self, module):
        if isinstance(module, nn.Linear):
            torch.nn.init.normal_(module.weight, mean=0.0, std=0.02)
            if module.bias is not None:
                torch.nn.init.zeros_(module.bias)
        elif isinstance(module, nn.Embedding):
            torch.nn.init.normal_(module.weight, mean=0.0, std=0.02)

    def forward(self, idx, targets=None):
        B, T = idx.shape
        tok_emb = self.token_embedding_table(idx)        # (B, T, n_embd)
        pos_emb = self.position_embedding_table(
            torch.arange(T, device=device)
        )                                                 # (T, n_embd)
        x = tok_emb + pos_emb                            # (B, T, n_embd)
        x = self.blocks(x)
        x = self.ln_f(x)
        logits = self.lm_head(x)                         # (B, T, vocab_size)

        loss = None
        if targets is not None:
            B, T, C = logits.shape
            logits = logits.view(B*T, C)
            targets = targets.view(B*T)
            loss = F.cross_entropy(logits, targets)

        return logits, loss

    @torch.no_grad()
    def generate(self, idx, max_new_tokens):
        for _ in range(max_new_tokens):
            idx_cond = idx[:, -block_size:]          # Trim to context window
            logits, _ = self(idx_cond)
            logits = logits[:, -1, :]                # Last time step only
            probs = F.softmax(logits, dim=-1)
            idx_next = torch.multinomial(probs, num_samples=1)
            idx = torch.cat((idx, idx_next), dim=1)
        return idx

model = GPTLanguageModel().to(device)
print(f"Parameters: {sum(p.numel() for p in model.parameters())/1e6:.2f}M")

# ── Training ─────────────────────────────────────────────────────────────────
optimizer = torch.optim.AdamW(model.parameters(), lr=learning_rate)

for iter in range(max_iters):
    if iter % eval_interval == 0:
        losses = estimate_loss()
        print(f"step {iter}: train loss {losses['train']:.4f}, val loss {losses['val']:.4f}")

    xb, yb = get_batch('train')
    logits, loss = model(xb, yb)
    optimizer.zero_grad(set_to_none=True)
    loss.backward()
    optimizer.step()

# ── Sampling ──────────────────────────────────────────────────────────────────
context = torch.zeros((1, 1), dtype=torch.long, device=device)
print(decode(model.generate(context, max_new_tokens=500)[0].tolist()))
```

---

## Scaling: nanoGPT → GPT-2

The above trains a character-level model. To train GPT-2 (token-level):

```python
# 1. Use BPE tokenizer (tiktoken)
import tiktoken
enc = tiktoken.get_encoding("gpt2")   # 50257 token vocab
vocab_size = enc.n_vocab

# 2. Scale up hyperparameters (GPT-2 124M)
n_embd   = 768
n_head   = 12
n_layer  = 12
block_size = 1024

# 3. Use GELU instead of ReLU (GPT-2 uses this)
class FeedFoward(nn.Module):
    def __init__(self, n_embd):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(n_embd, 4 * n_embd),
            nn.GELU(),                     # GPT-2 style
            nn.Linear(4 * n_embd, n_embd),
        )

# 4. Use AdamW with cosine LR schedule, gradient clipping
optimizer = torch.optim.AdamW(
    model.parameters(),
    lr=6e-4,
    betas=(0.9, 0.95),
    weight_decay=0.1
)

# Gradient clipping (prevents explosion in large models)
torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
```

---

## Key Design Decisions (Why These Choices)

### AdamW vs SGD
```python
# AdamW is Adam with decoupled weight decay
# Adam: adapts learning rate per parameter (handles sparse gradients well)
# Weight decay: L2 regularization (prevents overfitting)
# Together: fast convergence + regularization

# Key hyperparams for GPT-scale training:
lr = 6e-4          # Peak learning rate
betas = (0.9, 0.95)   # (β1, β2) — GPT-3 style
weight_decay = 0.1    # Apply to weights, not biases/layernorms
```

### Weight Tying (GPT-2)
```python
# GPT-2 ties token embedding weights to the output projection
# input_embedding.weight == output_lm_head.weight
# Rationale: the embedding that maps token→vector should be related
# to the matrix that maps vector→token probability
# Also: reduces parameters by ~vocab_size * n_embd

model.lm_head.weight = model.token_embedding_table.weight  # Weight tying
```

### set_to_none=True in optimizer.zero_grad
```python
# Faster than zeroing: sets grad to None instead of zeros
# Avoids memory allocation; None grad skips the add operation entirely
optimizer.zero_grad(set_to_none=True)
```

---

## Training Diagnostics

```python
# Things to monitor during training:
# 1. Train loss and val loss (gap = overfitting)
# 2. Gradient norm (spikes = instability)
# 3. Loss should be ≈ -log(1/vocab_size) at initialization
#    For char-level (vocab~65):   -log(1/65) ≈ 4.17
#    For GPT-2 (vocab=50257): -log(1/50257) ≈ 10.82

# Log gradient norm:
total_norm = 0
for p in model.parameters():
    if p.grad is not None:
        total_norm += p.grad.data.norm(2).item() ** 2
total_norm = total_norm ** 0.5
print(f"grad norm: {total_norm:.4f}")
```

---

## Exercises (BPC — Do These)

```
[ ] Train the character-level GPT on Shakespeare; sample from it
[ ] Scale to GPT-2 124M (requires A100 or Cloud GPU)
[ ] Implement and verify weight tying
[ ] Add gradient clipping and cosine LR schedule
[ ] Profile: what % of time is in attention vs FFN?
[ ] Load GPT-2 weights from HuggingFace and fine-tune on custom data
[ ] Read karpathy/nanoGPT — every line, every comment
[ ] Implement speculative decoding (advanced)
```
