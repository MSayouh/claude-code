---
tags: [karpathy, bpc, makemore, language-model, ngram]
---

# Makemore — Statistical to Neural Language Model

> *"We're going to build a character-level language model. We'll start with the simplest possible model and build up complexity step by step. Each step will improve the loss, and we'll understand exactly why."*
> — Karpathy

---

## The Progression (Zero to Hero Part 2)

```
Step 1: Bigram (count-based)          → NLL ~2.45
Step 2: MLP (Bengio et al. 2003)      → NLL ~2.17
Step 3: Recurrent (WaveNet-style)     → NLL ~2.02
Step 4: Transformer (our goal)        → NLL < 2.0
```

Each step adds one concept. Nothing more.

---

## Step 1: Bigram — The Baseline

See [[MLP From Scratch]] for the bigram implementation.

**Key insight:** The bigram model is a neural network with:
- One embedding layer (the probability table P)
- No hidden layers
- Softmax output

```python
# The bigram model IS a 1-layer neural net:
W = torch.randn((27, 27), requires_grad=True)   # Log-counts

for step in range(200):
    # Forward: embed one-hot → linear → softmax
    xenc = F.one_hot(xs, num_classes=27).float()   # (N, 27)
    logits = xenc @ W                               # (N, 27)
    counts = logits.exp()
    probs = counts / counts.sum(1, keepdim=True)   # Softmax
    loss = -probs[torch.arange(N), ys].log().mean()

    # Backward
    W.grad = None
    loss.backward()
    W.data -= 50 * W.grad

# The optimal W.exp() ≈ the count matrix N!
# Gradient descent discovers the same solution as counting
```

---

## Step 2: MLP with Context

See [[MLP From Scratch]] for the full MLP implementation.

**What changes from bigram:**
- Context: 1 character → 3 characters
- Architecture: no hidden layer → 2 hidden layers
- Embeddings: from raw indices → learned dense vectors

**The embedding intuition:**

```python
# 27 characters → 2D or 10D embedding
C = torch.randn((27, 2))   # Each character is a 2D point

# Characters that appear in similar contexts cluster together
# After training:
# 'a', 'e', 'i', 'o', 'u' → cluster (vowels)
# 'b', 'd', 'g', 'p', 't' → cluster (consonants)

# Visualize (for 2D embeddings):
plt.figure(figsize=(8,8))
plt.scatter(C[:,0].data, C[:,1].data, s=200)
for i in range(C.shape[0]):
    plt.text(C[i,0].item(), C[i,1].item(), itos[i], ha='center', va='center')
plt.grid(True)
```

---

## Step 3: WaveNet-Style Architecture

Instead of concatenating all context embeddings and feeding to one MLP, use a hierarchical architecture:

```
Context: [ch1, ch2, ch3, ch4, ch5, ch6, ch7, ch8]
            ↓    ↓    ↓    ↓    ↓    ↓    ↓    ↓
          emb  emb  emb  emb  emb  emb  emb  emb    (each 10-dim)
            ↓         ↓         ↓         ↓
         [emb1, emb2]  [emb3, emb4]  ...               (concatenate pairs)
              ↓              ↓
           tanh(W·x+b)   tanh(W·x+b)                   (layer 1: 4 blocks)
                ↓              ↓
              [h1, h2]      [h3, h4]
                    ↓              ↓
                 tanh(W·x+b)   tanh(W·x+b)               (layer 2: 2 blocks)
                        ↓
                     [h12, h34]
                           ↓
                        tanh(W·x+b)                        (layer 3: 1 block)
                              ↓
                           logits
```

```python
class WaveNet(nn.Module):
    def __init__(self, vocab_size, block_size, n_embd, n_hidden):
        super().__init__()
        self.C = nn.Embedding(vocab_size, n_embd)

        # Hierarchical layers (each halves the sequence length)
        self.layers = nn.Sequential(
            FlattenConsecutive(2),  nn.Linear(n_embd*2, n_hidden, bias=False),   nn.BatchNorm1d(n_hidden), nn.Tanh(),
            FlattenConsecutive(2),  nn.Linear(n_hidden*2, n_hidden, bias=False),  nn.BatchNorm1d(n_hidden), nn.Tanh(),
            FlattenConsecutive(2),  nn.Linear(n_hidden*2, n_hidden, bias=False),  nn.BatchNorm1d(n_hidden), nn.Tanh(),
            nn.Linear(n_hidden, vocab_size)
        )

    def forward(self, x):
        emb = self.C(x)   # (B, block_size, n_embd)
        return self.layers(emb)

class FlattenConsecutive(nn.Module):
    def __init__(self, n):
        super().__init__()
        self.n = n
    def forward(self, x):
        B, T, C = x.shape
        return x.view(B, T//self.n, C*self.n)
```

**Insight:** The WaveNet architecture is a hierarchical context processor. Each layer doubles the effective context receptive field.

---

## Building a Training Diagnostics Suite

```python
def model_diagnostics(model, X, Y):
    """Karpathy's full diagnostic — run after each training phase."""
    model.eval()
    with torch.no_grad():
        # 1. Loss
        logits = model(X)
        loss = F.cross_entropy(logits, Y)
        print(f"Loss: {loss.item():.4f}")

        # 2. Activation statistics
        for name, layer in model.named_modules():
            if hasattr(layer, 'out'):
                h = layer.out
                print(f"Layer '{name}': mean={h.mean():.4f}, std={h.std():.4f}, "
                      f"saturated={((h.abs() > 0.97).float().mean() * 100):.1f}%")

        # 3. Gradient statistics
        for name, param in model.named_parameters():
            if param.grad is not None:
                print(f"Param '{name}': "
                      f"data:grad ratio = {param.data.std() / param.grad.std():.4f}")
    model.train()
```

**What to look for:**
- Activation mean near 0, std near 1 (pre-activation, before tanh)
- Low saturation (< 5%)
- Gradient-to-data ratio: should be around 1e-3 to 1e-2

---

## The PyTorch Module Pattern (Learned from Makemore)

Karpathy's style: implement each component as a module, even for "educational" code:

```python
class Linear(nn.Module):
    def __init__(self, fan_in, fan_out, bias=True):
        super().__init__()
        self.weight = nn.Parameter(torch.randn((fan_in, fan_out)) / fan_in**0.5)
        self.bias = nn.Parameter(torch.zeros(fan_out)) if bias else None

    def forward(self, x):
        self.out = x @ self.weight
        if self.bias is not None:
            self.out += self.bias
        return self.out

class Tanh(nn.Module):
    def forward(self, x):
        self.out = torch.tanh(x)
        return self.out

class Embedding(nn.Module):
    def __init__(self, num_embeddings, embedding_dim):
        super().__init__()
        self.weight = nn.Parameter(torch.randn((num_embeddings, embedding_dim)))

    def forward(self, IX):
        self.out = self.weight[IX]
        return self.out
```

Storing `self.out` on each layer enables the diagnostic above (activation statistics without hooks).

---

## Key Insights from the Makemore Series

| Insight | Where it appears | Takeaway |
|---------|-----------------|---------|
| Bigram = 1-layer NN | Step 1 | Counting is gradient descent with optimal LR |
| Embeddings cluster semantics | Step 2 | Geometry of embedding space = semantic space |
| Init matters | Step 2 | Bad init → high initial loss → wasted training |
| BatchNorm makes training robust | Step 3 | Forces activations to be Gaussian |
| Hierarchical context > flat | WaveNet | Each layer processes at different granularity |
| Diagnostic = essential | Throughout | Blind training is not training, it's gambling |

---

## Exercises (BPC — Do These)

```
[ ] Train bigram model; compute NLL
[ ] Train MLP (block_size=3, n_embd=10, n_hidden=200); beat NLL 2.2
[ ] Visualize 2D character embeddings; interpret the clusters
[ ] Implement WaveNet-style architecture; verify shapes at each layer
[ ] Build the activation diagnostic; run it after each training epoch
[ ] Plot data:grad ratio for each parameter; flag outliers
[ ] Watch: Karpathy "makemore" playlist on YouTube (Parts 1-5)
[ ] Read: Bengio et al. 2003 — this whole series implements it
```
