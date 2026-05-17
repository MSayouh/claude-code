---
tags: [karpathy, bpc, mlp, neural-nets, batchnorm]
---

# MLP From Scratch — Makemore Part 2–3

> *"We are going to start with the simplest possible neural network and build up from there. At each step, we add one concept and nothing more."*
> — Karpathy

---

## The Problem: Name Generation

Karpathy's pedagogical hook: predict the next character in a name. This lets us:
- Start with pure statistics (bigram model)
- Move to a neural MLP
- Introduce embeddings, hidden layers, BatchNorm
- All while keeping the problem concrete and checkable

---

## Stage 1: Bigram (Statistical Baseline)

```python
import torch
words = open('names.txt').read().splitlines()

# Build character vocabulary
chars = sorted(set(''.join(words)))
stoi = {s:i+1 for i,s in enumerate(chars)}   # char → int
stoi['.'] = 0                                   # '.' = start/end token
itos = {i:s for s,i in stoi.items()}

# Count bigrams
N = torch.zeros((27, 27), dtype=torch.int32)
for w in words:
    chs = ['.'] + list(w) + ['.']
    for ch1, ch2 in zip(chs, chs[1:]):
        N[stoi[ch1], stoi[ch2]] += 1

# Normalize to probabilities
P = (N + 1).float()   # +1: Laplace smoothing (avoids log(0))
P /= P.sum(dim=1, keepdim=True)

# Sample from bigram model
g = torch.Generator().manual_seed(2147483647)
for _ in range(5):
    name = []
    ix = 0
    while True:
        p = P[ix]
        ix = torch.multinomial(p, 1, replacement=True, generator=g).item()
        if ix == 0: break
        name.append(itos[ix])
    print(''.join(name))
```

**Loss of bigram model:** Negative log-likelihood (NLL)

```python
# Measure quality: average negative log probability of held-out data
log_likelihood = 0.0
n = 0
for w in words:
    chs = ['.'] + list(w) + ['.']
    for ch1, ch2 in zip(chs, chs[1:]):
        log_likelihood += torch.log(P[stoi[ch1], stoi[ch2]])
        n += 1
nll = -log_likelihood / n
print(f"NLL: {nll:.4f}")   # ~2.45 for bigram — our baseline to beat
```

---

## Stage 2: Neural MLP (Bengio et al. 2003)

**Architecture:**
```
Context of 3 characters → Embedding (each char → 2D vector)
→ Concatenate embeddings (3*2 = 6-dim input)
→ Hidden layer (100 neurons, tanh)
→ Output layer (27 neurons = probabilities over next char)
```

### Building Blocks

```python
g = torch.Generator().manual_seed(2147483647)

# Hyperparameters
block_size = 3   # Context window
vocab_size = 27
n_embd = 10      # Embedding dimension
n_hidden = 200

# Parameters
C = torch.randn((vocab_size, n_embd),          generator=g)   # Embedding table
W1 = torch.randn((n_embd * block_size, n_hidden), generator=g) * 0.1
b1 = torch.randn(n_hidden,                     generator=g) * 0.01
W2 = torch.randn((n_hidden, vocab_size),        generator=g) * 0.01
b2 = torch.randn(vocab_size,                   generator=g) * 0)

parameters = [C, W1, b1, W2, b2]
for p in parameters:
    p.requires_grad = True
print(f"Total parameters: {sum(p.nelement() for p in parameters)}")
```

### Building the Dataset

```python
def build_dataset(words, block_size=3):
    X, Y = [], []
    for w in words:
        context = [0] * block_size   # Start with all '.'
        for ch in w + '.':
            ix = stoi[ch]
            X.append(context)
            Y.append(ix)
            context = context[1:] + [ix]   # Sliding window
    return torch.tensor(X), torch.tensor(Y)

# Split: 80% train, 10% dev, 10% test
import random
random.shuffle(words)
n1, n2 = int(0.8*len(words)), int(0.9*len(words))
Xtr, Ytr = build_dataset(words[:n1])
Xdev, Ydev = build_dataset(words[n1:n2])
Xte, Yte = build_dataset(words[n2:])
```

### Training Loop

```python
for i in range(200000):
    # Minibatch
    ix = torch.randint(0, Xtr.shape[0], (32,), generator=g)

    # Forward pass
    emb = C[Xtr[ix]]                             # (32, 3, 10)
    x = emb.view(-1, n_embd * block_size)        # (32, 30) — flatten
    h = torch.tanh(x @ W1 + b1)                  # (32, 200)
    logits = h @ W2 + b2                          # (32, 27)
    loss = F.cross_entropy(logits, Ytr[ix])       # Scalar

    # Backward pass
    for p in parameters:
        p.grad = None
    loss.backward()

    # Update
    lr = 0.1 if i < 100000 else 0.01   # Learning rate decay
    for p in parameters:
        p.data -= lr * p.grad

    if i % 10000 == 0:
        print(f"step {i}: loss={loss.item():.4f}")
```

---

## The Initialization Problem

**Why does initialization matter?**

```python
# BAD init: large weights → large logits → confident wrong predictions
# → large loss → large gradients → chaotic training
W2 = torch.randn((n_hidden, vocab_size)) * 1.0  # Too large

# At step 0:
logits = h @ W2 + b2    # Large, varies wildly
probs = F.softmax(logits, dim=1)
loss = F.cross_entropy(logits, targets)
# loss ≈ -log(1/27) = 3.3 if random (expected baseline)
# With bad init, loss starts at ~15-25 — training wasted fixing init
```

```python
# GOOD init: small output weights → uniform initial predictions
W2 = torch.randn((n_hidden, vocab_size)) * 0.01
b2 = torch.zeros(vocab_size)

# Now at step 0: loss ≈ 3.3 (expected random baseline)
# Training starts from a sensible place
```

**The kaiming/he init for tanh activations:**
```python
W1 = torch.randn((n_embd * block_size, n_hidden)) * (5/3) / (n_embd * block_size) ** 0.5
# (5/3) is the "gain" for tanh
```

---

## Batch Normalization

**The problem:** As networks get deeper, activations grow or shrink in scale, making training unstable.

**The BatchNorm fix:** Force each hidden layer's pre-activations to be roughly Gaussian at every step.

```python
# BatchNorm layer in the forward pass
class BatchNorm1d:
    def __init__(self, dim, eps=1e-5, momentum=0.1):
        self.eps = eps
        self.momentum = momentum
        self.training = True
        # Learnable scale and shift
        self.gamma = torch.ones(dim)
        self.beta = torch.zeros(dim)
        # Running stats for inference
        self.running_mean = torch.zeros(dim)
        self.running_var = torch.ones(dim)

    def __call__(self, x):
        if self.training:
            xmean = x.mean(dim=0, keepdim=True)
            xvar = x.var(dim=0, keepdim=True)
        else:
            xmean = self.running_mean
            xvar = self.running_var

        xhat = (x - xmean) / torch.sqrt(xvar + self.eps)  # Normalize
        self.out = self.gamma * xhat + self.beta           # Scale + shift

        if self.training:
            with torch.no_grad():
                self.running_mean = (1 - self.momentum) * self.running_mean + self.momentum * xmean
                self.running_var  = (1 - self.momentum) * self.running_var  + self.momentum * xvar

        return self.out

    def parameters(self):
        return [self.gamma, self.beta]
```

### Usage in Forward Pass

```python
# OLD: tanh(W1 @ x + b1)
# NEW: tanh(BatchNorm(W1 @ x))  — bias absorbed into BN's beta

hpreact = emb.view(-1, n_embd * block_size) @ W1   # No bias needed
hpreact = batchnorm(hpreact)                         # Normalize
h = torch.tanh(hpreact)                              # Now well-scaled
```

### Critical BatchNorm Insight

```python
# At training: normalize across the BATCH dimension
# At inference: use RUNNING STATS (no batch available)

# Bug: forgetting to set model.eval() at inference
# → uses batch stats instead of running stats
# → results vary with batch size/composition

model.eval()   # Always before evaluation
# model.train() always before training
```

---

## Activation Monitoring (Karpathy's Diagnostic)

```python
# Visualize activation distribution after each layer
import matplotlib.pyplot as plt

with torch.no_grad():
    h = torch.tanh(emb.view(-1, n_embd * block_size) @ W1 + b1)

plt.figure(figsize=(20, 4))
plt.imshow(h.abs() > 0.99, cmap='gray', interpolation='nearest')
plt.colorbar()
plt.title("Saturated tanh units (white = saturated)")
```

**What you want to see:** Few saturated neurons (< 5% in white)
**What's bad:** Large white regions → dead/saturated neurons → vanishing gradients

---

## Summary: What We Learned

| Problem | Solution | Lesson |
|---------|---------|--------|
| Random baseline loss high | Small output weight init | Init matters as much as architecture |
| Training unstable | Good weight init (kaiming) | Scale input variance through layers |
| Deep network degradation | Batch Normalization | Force activations to be Gaussian |
| Hidden layer saturation | Monitor activations | Don't be blind to what your network does |

---

## Exercises (BPC — Do These)

```
[ ] Implement the bigram model and measure its NLL
[ ] Train the MLP; get NLL < 2.2 on dev set
[ ] Experiment with: embedding dim (2 vs 10 vs 50)
[ ] Experiment with: hidden size (100 vs 200 vs 500)
[ ] Implement BatchNorm from scratch (match torch.nn.BatchNorm1d)
[ ] Visualize embedding space (2D embeddings → scatter plot)
[ ] Try block_size = 5 or 8; does it help?
[ ] Read: Bengio et al. 2003 "A Neural Probabilistic Language Model"
```
