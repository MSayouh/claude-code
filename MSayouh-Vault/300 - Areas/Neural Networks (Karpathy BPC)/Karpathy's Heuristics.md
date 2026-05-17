---
tags: [karpathy, bpc, heuristics, mental-models, practical]
---

# Karpathy's Heuristics & Mental Models

> *"Neural network training is the most beautiful and terrifying optimization problem humans have ever confronted."*
> — Karpathy

These are Karpathy's distilled rules from years of training neural networks at scale (Stanford, OpenAI, Tesla, xAI). Internalize them.

---

## The "Recipe" for Training Neural Nets

Karpathy's systematic debugging approach:

### Step 0: Become one with the data

```python
# Before writing a single line of model code:
# Spend 1-2 hours just looking at your data

# How many samples? Distribution? Outliers? 
# Can YOU do the task from the input alone?
# What does a correct label look like?
# What's the simplest pattern you'd expect?

for i in range(20):
    print(X[i], Y[i])
    # Just stare at it.
```

> *"I'd be surprised if 50% of people training neural nets actually look at their data."*
> — Karpathy

### Step 1: Get a stupid baseline

```python
# Before training ANYTHING, get a trivial baseline
# e.g., always predict the most frequent class

from collections import Counter
most_common = Counter(Y_train).most_common(1)[0][0]
trivial_acc = (Y_val == most_common).mean()
print(f"Trivial baseline: {trivial_acc:.3f}")

# Your model needs to beat this. Often by a lot.
# If it doesn't, something is fundamentally wrong.
```

### Step 2: Overfit a single batch

```python
# The most important debug step.
# If your model CAN'T overfit a single batch, something is wrong.

X_single = X_train[:32]
Y_single = Y_train[:32]

for i in range(1000):
    loss = model(X_single, Y_single)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    if i % 100 == 0:
        print(f"Step {i}: loss={loss.item():.4f}")

# Expected: loss → 0 (or very close)
# If it doesn't: wrong loss function, wrong shapes, broken forward pass
```

### Step 3: Find the expected initial loss

```python
# Before training, compute what loss SHOULD be at initialization
# (assuming your init is correct)

# Classification with C classes:
expected_loss = -torch.log(torch.tensor(1.0 / num_classes)).item()
print(f"Expected initial loss: {expected_loss:.3f}")

# Language model (vocab size V):
expected_loss = torch.log(torch.tensor(float(vocab_size))).item()
print(f"Expected initial LM loss: {expected_loss:.3f}")
# For char-level (~65 chars): ~4.17
# For GPT-2 (50257 tokens): ~10.82

# Check actual initial loss:
with torch.no_grad():
    _, actual_loss = model(X_batch, Y_batch)
print(f"Actual initial loss: {actual_loss.item():.3f}")
# Should match expected ± a small amount
# If way off: bad initialization
```

### Step 4: Chart everything

```python
import matplotlib.pyplot as plt

train_losses, val_losses = [], []

for step in range(max_steps):
    # ... training ...
    if step % 100 == 0:
        train_losses.append(train_loss)
        val_losses.append(val_loss)

plt.plot(train_losses, label='train')
plt.plot(val_losses, label='val')
plt.legend()
plt.yscale('log')   # Log scale shows rate of improvement
plt.show()

# What you want to see:
# Both curves decrease
# Val tracks train (small gap = not overfitting)
# If val diverges: overfitting → add regularization or more data
# If both plateau: try bigger model, more data, better LR
```

---

## Karpathy's Debugging Heuristics

### "When in doubt, suspect the data"

```
Bug checklist (in order of likelihood):
1. Data loading bug (wrong file, wrong split)
2. Label bug (labels are off by one, misaligned)
3. Loss function bug (wrong reduction, wrong input shape)
4. Gradient bug (not zeroing, in-place op)
5. Architecture bug (dimensions wrong)
6. Optimizer bug (wrong LR, wrong schedule)
```

### Loss interpretation

| Initial loss vs expected | Diagnosis |
|--------------------------|-----------|
| Loss >> expected | Bad initialization; model is very confident and wrong |
| Loss ≈ expected | Good initialization ✅ |
| Loss << expected | Data leakage; model has already seen the answers |
| Loss not decreasing | Wrong LR, broken grad flow, or loss function bug |
| Loss decreasing then spiking | LR too high; gradient explosion |
| Loss decreasing very slowly | LR too low; bad initialization |

### The learning rate finder

```python
# Find LR by increasing it exponentially and watching loss

lrs = torch.logspace(-7, -1, 1000)
train_losses = []

for lr in lrs:
    optimizer = torch.optim.SGD(model.parameters(), lr=lr.item())
    X_b, Y_b = get_batch('train')
    _, loss = model(X_b, Y_b)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    train_losses.append(loss.item())

plt.plot(lrs.log10(), train_losses)
plt.xlabel('log10(lr)')
plt.ylabel('loss')
# Pick LR where loss decreases fastest (steepest slope)
# Just before it starts blowing up
```

---

## Regularization Arsenal

```python
# 1. Dropout (during training only, never inference)
self.dropout = nn.Dropout(p=0.1)
x = self.dropout(x)

# 2. Weight decay (AdamW)
optimizer = torch.optim.AdamW(params, weight_decay=0.1)
# Apply to: weights only (not biases, not layernorm params)

# 3. Data augmentation (task-specific)
# For images: random crops, flips, color jitter
# For text: back-translation, random word dropout

# 4. Early stopping
if val_loss > best_val_loss:
    patience_counter += 1
    if patience_counter > patience:
        print("Early stopping")
        break

# 5. Learning rate schedule (most underrated)
# Warmup then decay is often worth ~5% perplexity
```

---

## Architecture Rules of Thumb

| Choice | Karpathy's Preference | Why |
|--------|----------------------|-----|
| Activation | GELU > ReLU > tanh | GELU is smooth; no dead neurons |
| Normalization | LayerNorm > BatchNorm | Works at inference without batch stats |
| LN placement | Pre-LN (before sublayer) | More stable gradient flow |
| Residual scale | `x + f(x) * scale` (scale < 1) | Helps with very deep nets |
| Embedding init | `N(0, 0.02)` | GPT-2 style; small, well-calibrated |
| Output head init | `N(0, 0.02 / sqrt(2*n_layers))` | Scale down residual contributions |

### The Number to Know: Parameters per Layer

```python
# For a Transformer block with n_embd = d:
# Attention: 3*d*d (Q,K,V) + d*d (proj) = 4d²
# FFN:       d*(4d) + (4d)*d = 8d²
# LayerNorms: 2*2d ≈ negligible
# Total per block: ~12d²

# For GPT-2 small (d=768, 12 blocks):
# 12 * 12 * 768² = 85M  (plus embeddings ≈ 40M → 124M total)
print(12 * 12 * 768**2)   # 84,934,656
```

---

## The "Why Is My Model Not Learning" Checklist

```
[ ] Is the loss decreasing at all in the first 100 steps?
[ ] Does the initial loss match the expected random-chance loss?
[ ] Can the model overfit a single batch of 32 samples?
[ ] Are gradients non-zero? (check param.grad after backward)
[ ] Are gradients not NaN? (torch.isnan(param.grad).any())
[ ] Is the learning rate in the right range? (too low: ~1e-7, too high: ~1e-2)
[ ] Are you zeroing gradients before backward?
[ ] Are you in model.train() mode during training?
[ ] Are you in model.eval() mode during evaluation?
[ ] Is the data correctly preprocessed? (check 10 examples manually)
[ ] Are labels correct? (check 10 predictions manually)
[ ] Is there a data leak between train and val?
```

---

## On Understanding vs Using

> *"Don't use anything you don't understand. If you use nn.MultiheadAttention, you should be able to implement it yourself. If you can't, you're operating blind."*

This is the BPC doctrine. The hierarchy:

```
Level 0: Can use the API
Level 1: Can explain what it does
Level 2: Can implement it from scratch
Level 3: Can debug it when it breaks
Level 4: Can improve it

Levels 0-1: User. Levels 2-4: Practitioner.
Target level 3 for everything in your stack.
```

---

## Karpathy's Must-Read List

| Resource | Why |
|----------|-----|
| Yes you should understand backprop | The foundational essay |
| "A Recipe for Training Neural Networks" | The debugging guide |
| nanoGPT README | Clearest GPT explanation |
| Attention Is All You Need | Read the original; it's surprisingly readable |
| Chinchilla paper | Understand scaling |
| DPO paper | Modern alignment, cleanly explained |
| Lilian Weng's blog | "lilianweng.github.io" — deepest technical writing |
| Distill.pub | Visual, intuitive explanations of hard concepts |

---

## Exercises (BPC — Do These)

```
[ ] Apply the "recipe" to a new dataset from scratch
[ ] Find a bug in your model using the initial-loss check
[ ] Implement gradient norm monitoring; detect an explosion
[ ] Run the LR finder; confirm it matches your intuition
[ ] Train a model until it overfits; then regularize it back
[ ] Write your own training loop diagnostic (loss curves, grad norms, lr)
[ ] Read "A Recipe for Training Neural Networks" by Karpathy (blog post)
[ ] Implement everything in these BPC notes; each one, from scratch
```
