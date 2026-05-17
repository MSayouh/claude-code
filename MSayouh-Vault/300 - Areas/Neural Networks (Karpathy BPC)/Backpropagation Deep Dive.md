---
tags: [karpathy, bpc, backprop, neural-nets, math]
---

# Backpropagation Deep Dive

> *"Backpropagation is just the chain rule of calculus, applied recursively. There's nothing magical about it. But you have to really understand the chain rule."*
> — Karpathy

---

## The Chain Rule — The Only Thing You Need

If `L = f(g(x))`, then:

```
dL/dx = dL/dg · dg/dx
```

That's it. Backprop is this, applied to every operation in a computation graph.

**Multi-variable chain rule** (more useful):

If `L = f(u, v)` where `u = g(x)` and `v = h(x)`, then:

```
dL/dx = (∂L/∂u)(du/dx) + (∂L/∂v)(dv/dx)
```

Gradients **sum** over all paths from `x` to `L`.

---

## The Computation Graph Mental Model

```
Forward:  x → [op1] → a → [op2] → b → [op3] → L
Backward: x ← [op1] ← a ← [op2] ← b ← [op3] ← L
```

Each `→` in the forward pass stores a `←` rule for the backward pass.

**Karpathy's key insight:** The backward pass is just the forward pass run in reverse, applying the local gradient rule at each node.

---

## Local Gradients of Common Operations

Memorize these. They're the atoms of backprop.

### Addition: `z = a + b`
```
∂z/∂a = 1
∂z/∂b = 1

# Backward:
a.grad += 1.0 * z.grad    # Gradient flows unchanged
b.grad += 1.0 * z.grad
```
Addition is a **gradient distributor** — it copies the gradient to both inputs.

### Multiplication: `z = a * b`
```
∂z/∂a = b
∂z/∂b = a

# Backward:
a.grad += b.data * z.grad  # Each input's gradient is the OTHER input's value
b.grad += a.data * z.grad
```
Multiplication is a **gradient switcher** — each input gets the other's value times the upstream gradient.

### Max (ReLU): `z = max(0, x)`
```
∂z/∂x = 1 if x > 0 else 0   (subgradient = 0 at x=0)

# Backward:
x.grad += (x.data > 0) * z.grad   # Gate: gradient flows or it doesn't
```
ReLU is a **gradient gate** — either the full gradient passes or nothing does.

### Exponential: `z = exp(x)`
```
∂z/∂x = exp(x) = z    # The output itself!

# Backward:
x.grad += z.data * z.grad   # Beautiful self-referential gradient
```

### Log: `z = log(x)`
```
∂z/∂x = 1/x

# Backward:
x.grad += (1.0 / x.data) * z.grad
```

### Power: `z = x^n`
```
∂z/∂x = n * x^(n-1)

# Backward:
x.grad += n * (x.data ** (n-1)) * z.grad
```

### Tanh: `z = tanh(x)`
```
∂z/∂x = 1 - tanh²(x) = 1 - z²

# Backward:
x.grad += (1 - z.data**2) * z.grad
```

---

## Sigmoid and Its Gorgeous Gradient

```
σ(x) = 1 / (1 + exp(-x))

σ'(x) = σ(x) · (1 - σ(x))
```

The output times one minus the output. This is why sigmoid was loved before tanh:

```python
def sigmoid(self):
    x = self.data
    s = 1.0 / (1.0 + math.exp(-x))
    out = Value(s, (self,), 'sigmoid')

    def _backward():
        self.grad += s * (1 - s) * out.grad  # Beautiful

    out._backward = _backward
    return out
```

**Key insight:** You can group sub-expressions and derive a cleaner backward for the whole group. You don't have to differentiate every single atomic operation. Just make sure the math is right.

---

## Backprop Through a Full Neuron

Forward: `output = tanh(w₁x₁ + w₂x₂ + ... + wₙxₙ + b)`

```
                       +-------+     +------+
x₁,w₁ → [*] → w₁x₁ ─┤       ├─→──→| tanh |─→ output
x₂,w₂ → [*] → w₂x₂ ─┤  sum  |     +------+
         ...          ┤       |
b      ─────────────→─┤       |
                       +-------+
```

Backward (following local gradient rules):

1. `d(tanh)/d(pre_act) = 1 - tanh²(pre_act)` → multiply by upstream grad
2. `d(sum)/d(w_i*x_i) = 1` → gradient passes unchanged
3. `d(w_i*x_i)/d(w_i) = x_i` → each weight gets x_i * upstream
4. `d(w_i*x_i)/d(x_i) = w_i` → each input gets w_i * upstream

**The weight update:** `w_i -= lr * x_i * (1 - tanh²(pre_act)) * upstream_grad`

This is what gradient descent is doing to your weights.

---

## The Backprop Ninja: Efficient Compound Gradients

Karpathy's "backprop ninja" insight: group operations and derive the combined gradient analytically. Example — softmax + cross entropy:

```python
# Naive approach: differentiate each operation separately
# → numerically unstable, many intermediate nodes

# Ninja approach: derive the combined gradient analytically
# softmax + cross entropy loss → dL/d(logits) = softmax(logits) - one_hot(y)
# This is clean, stable, and efficient

# In PyTorch:
loss = F.cross_entropy(logits, targets)
# PyTorch internally uses the fused, stable gradient
```

**The pattern:** When you see a composition of operations that appears frequently (softmax+CE, sigmoid+BCE, etc.), derive their combined gradient analytically. It's almost always cleaner and more stable.

---

## Common Backprop Bugs

### Bug 1: Not zeroing gradients
```python
# WRONG — gradients accumulate across steps
loss.backward()
optimizer.step()

# RIGHT
optimizer.zero_grad()  # or: for p in params: p.grad = None
loss.backward()
optimizer.step()
```

### Bug 2: In-place operations on tensors that need gradients
```python
# WRONG — breaks the computation graph
x += 1

# RIGHT
x = x + 1
```

### Bug 3: Detaching when you shouldn't
```python
# WRONG — stops gradient flow
loss = (pred.detach() - target) ** 2

# RIGHT
loss = (pred - target) ** 2
```

### Bug 4: Wrong reduction
```python
# Sum vs Mean matters for gradient scale
loss = ((pred - target) ** 2).sum()    # Gradients scale with batch size
loss = ((pred - target) ** 2).mean()   # Stable across batch sizes (prefer this)
```

---

## Numerical Gradient Checking — Your Safety Net

```python
def gradient_check(model, X, y, eps=1e-5, threshold=1e-3):
    """Verify analytic gradients match numerical estimates."""
    # Forward + backward
    loss = model.loss(X, y)
    loss.backward()

    errors = []
    for name, param in model.named_parameters():
        if param.grad is None:
            continue
        param_data = param.data.clone()

        for idx in range(param.numel()):
            # f(x + h)
            param.data.flat[idx] = param_data.flat[idx] + eps
            loss_plus = model.loss(X, y).item()

            # f(x - h)
            param.data.flat[idx] = param_data.flat[idx] - eps
            loss_minus = model.loss(X, y).item()

            # Restore
            param.data.flat[idx] = param_data.flat[idx]

            numerical_grad = (loss_plus - loss_minus) / (2 * eps)
            analytic_grad = param.grad.flat[idx].item()

            rel_error = abs(numerical_grad - analytic_grad) / (
                max(abs(numerical_grad), abs(analytic_grad)) + 1e-8
            )
            errors.append((name, idx, rel_error))

    max_error = max(e[2] for e in errors)
    status = "✅ PASS" if max_error < threshold else "❌ FAIL"
    print(f"{status} — max relative error: {max_error:.2e}")
    return errors
```

**Run this on every new backward implementation. No exceptions.**

---

## Vanishing and Exploding Gradients

### Why they happen:
- Each layer multiplies the gradient by its local Jacobian
- With depth, small multiplications → gradient → 0 (vanishing)
- Large multiplications → gradient → ∞ (exploding)

### Historical solutions:
```
Problem          → Solution
─────────────────────────────────────────
Sigmoid saturation → ReLU activations
Deep nets untrainable → Residual connections (skip connections)
Gradient explosion → Gradient clipping
Covariate shift → Batch normalization
```

### The residual connection trick:
```python
# Without residual: gradient must flow through F(x)
x = F(x)

# With residual: gradient has a "highway" that always flows
x = x + F(x)    # ∂(x + F(x))/∂x = 1 + ∂F(x)/∂x
                 # Even if ∂F/∂x → 0, gradient is at least 1
```

---

## Exercises (BPC — Do These)

```
[ ] Implement backprop for sigmoid, exp, log, pow manually
[ ] Derive the gradient of softmax analytically (it's a Jacobian)
[ ] Derive the combined gradient of softmax + cross-entropy
[ ] Implement numerical gradient checking from scratch
[ ] Write backprop for a 2-layer network by hand (no autograd)
[ ] Experiment: what happens to gradients in a 10-layer sigmoid net?
[ ] Implement gradient clipping; test it on an exploding gradient example
[ ] Read: Olah's "Calculus on Computational Graphs" (must-read)
```
