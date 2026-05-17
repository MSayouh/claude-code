---
tags: [karpathy, bpc, autograd, neural-nets, foundations]
---

# Micrograd — Autograd From Scratch

> *"We are going to build a tiny Autograd engine. And then on top of it, we will build a small neural network library."*
> — Karpathy, Zero to Hero Ep. 1

---

## The Big Picture

Before using PyTorch, understand what it does under the hood. PyTorch is:
1. A tensor library with a **computation graph**
2. An **automatic differentiation** engine (autograd)
3. A neural network library built on top

micrograd reproduces (1) and (2) for scalar values only. That's enough to understand everything.

---

## The Value Object

The fundamental unit: a `Value` that wraps a number and knows:
- Its data (`self.data`)
- Its gradient (`self.grad`)
- How it was produced (`self._backward`, `self._prev`)

```python
class Value:
    def __init__(self, data, _children=(), _op='', label=''):
        self.data = data
        self.grad = 0.0              # dL/d(self), starts at 0
        self._backward = lambda: None
        self._prev = set(_children)
        self._op = _op               # For visualization only
        self.label = label

    def __repr__(self):
        return f"Value(data={self.data:.4f}, grad={self.grad:.4f})"
```

---

## Forward Pass — Building the Graph

```python
def __add__(self, other):
    other = other if isinstance(other, Value) else Value(other)
    out = Value(self.data + other.data, (self, other), '+')

    def _backward():
        # d(out)/d(self) = 1 → self.grad += 1.0 * out.grad
        # d(out)/d(other) = 1 → other.grad += 1.0 * out.grad
        self.grad += 1.0 * out.grad
        other.grad += 1.0 * out.grad

    out._backward = _backward
    return out

def __mul__(self, other):
    other = other if isinstance(other, Value) else Value(other)
    out = Value(self.data * other.data, (self, other), '*')

    def _backward():
        # d(a*b)/da = b → self.grad += other.data * out.grad
        self.grad += other.data * out.grad
        other.grad += self.data * out.grad

    out._backward = _backward
    return out

def tanh(self):
    x = self.data
    t = (math.exp(2*x) - 1) / (math.exp(2*x) + 1)
    out = Value(t, (self,), 'tanh')

    def _backward():
        # d(tanh(x))/dx = 1 - tanh²(x)
        self.grad += (1 - t**2) * out.grad

    out._backward = _backward
    return out
```

**Key insight:** Each operation creates a new `Value` node and stores how to compute the gradient of its inputs given the gradient of its output. The `_backward` closure captures the forward values it needs.

---

## Backward Pass — Backpropagation

```python
def backward(self):
    # 1. Topological sort: children before parents in reverse order
    topo = []
    visited = set()
    def build_topo(v):
        if v not in visited:
            visited.add(v)
            for child in v._prev:
                build_topo(child)
            topo.append(v)
    build_topo(self)

    # 2. Seed the output gradient (dL/dL = 1)
    self.grad = 1.0

    # 3. Propagate gradients backward through the graph
    for node in reversed(topo):
        node._backward()
```

**The topological sort ensures we always process a node after all its dependents.**
This is non-negotiable: you can't accumulate `out.grad` into `self.grad` until `out.grad` is fully computed.

---

## A Complete Forward + Backward Example

```python
# Manually verify before trusting the engine
a = Value(2.0, label='a')
b = Value(-3.0, label='b')
c = Value(10.0, label='c')
e = a * b; e.label = 'e'      # e = a*b = -6
d = e + c; d.label = 'd'      # d = e+c = 4
f = Value(-2.0, label='f')
L = d * f; L.label = 'L'      # L = d*f = -8

L.backward()

# Manual check:
# dL/dL = 1
# dL/dd = f.data = -2
# dL/df = d.data = 4
# dL/de = dL/dd * dd/de = -2 * 1 = -2
# dL/dc = dL/dd * dd/dc = -2 * 1 = -2
# dL/da = dL/de * de/da = -2 * b.data = -2 * -3 = 6
# dL/db = dL/de * de/db = -2 * a.data = -2 * 2 = -4

print(a.grad)  # 6.0  ✓
print(b.grad)  # -4.0 ✓
print(c.grad)  # -2.0 ✓
```

---

## Why += for Gradients?

```python
# If a Value is used multiple times in the graph:
a = Value(3.0)
b = a + a      # Both inputs to + are the same node

# Gradient is ACCUMULATED (+=), not assigned (=)
# dL/da = dL/db * 1 + dL/db * 1  (chain rule, two paths)
```

This is **multi-variable chain rule**. If a node feeds into multiple operations, its total gradient is the sum of contributions from each path. Always `+=`, never `=`.

---

## Numerical Gradient Check

**Always verify your backward implementation:**

```python
def numerical_gradient(f, x, h=1e-5):
    """Estimate df/dx numerically."""
    return (f(x + h) - f(x - h)) / (2 * h)

# For Value engine: wiggle each input and see if loss changes
# as expected by your computed gradients
h = 1e-5
a = Value(2.0)
b = Value(3.0)

# Forward pass
L = (a * b).tanh()
L.backward()

# Numerical check on a
a_pos = Value(2.0 + h)
a_neg = Value(2.0 - h)
numerical = ((a_pos * Value(3.0)).tanh().data - 
             (a_neg * Value(3.0)).tanh().data) / (2 * h)

print(f"Analytical: {a.grad:.6f}")
print(f"Numerical:  {numerical:.6f}")
# Should match to ~5 decimal places
```

If they don't match, your backward is wrong. **Trust the numerical check.**

---

## Neural Network on Top

```python
import random

class Neuron:
    def __init__(self, nin):
        # Random init in [-1, 1]
        self.w = [Value(random.uniform(-1, 1)) for _ in range(nin)]
        self.b = Value(random.uniform(-1, 1))

    def __call__(self, x):
        # w · x + b
        act = sum((wi * xi for wi, xi in zip(self.w, x)), self.b)
        return act.tanh()

    def parameters(self):
        return self.w + [self.b]

class Layer:
    def __init__(self, nin, nout):
        self.neurons = [Neuron(nin) for _ in range(nout)]

    def __call__(self, x):
        return [n(x) for n in self.neurons]

    def parameters(self):
        return [p for n in self.neurons for p in n.parameters()]

class MLP:
    def __init__(self, nin, nouts):
        sz = [nin] + nouts
        self.layers = [Layer(sz[i], sz[i+1]) for i in range(len(nouts))]

    def __call__(self, x):
        for layer in self.layers:
            x = layer(x)
        return x[0] if len(x) == 1 else x

    def parameters(self):
        return [p for layer in self.layers for p in layer.parameters()]
```

---

## Training Loop

```python
model = MLP(3, [4, 4, 1])  # 3 inputs → [4, 4, 1]

xs = [
    [2.0, 3.0, -1.0],
    [3.0, -1.0, 0.5],
    [0.5, 1.0, 1.0],
    [1.0, 1.0, -1.0],
]
ys = [1.0, -1.0, -1.0, 1.0]  # Targets

for step in range(100):
    # Forward pass
    ypred = [model(x) for x in xs]
    loss = sum([(yout - ygt)**2 for ygt, yout in zip(ys, ypred)])

    # Backward pass
    for p in model.parameters():
        p.grad = 0.0             # ZERO GRADIENTS before backward
    loss.backward()

    # Gradient descent
    lr = 0.05
    for p in model.parameters():
        p.data -= lr * p.grad   # Nudge in the direction that reduces loss

    print(f"step {step}: loss = {loss.data:.6f}")
```

**The gradient zeroing step is critical.** Gradients accumulate (`+=`), so if you don't zero them before each backward pass, they compound incorrectly.

---

## Exercises (BPC — Do These)

```
[ ] Implement __sub__, __pow__, __truediv__, __neg__ for Value
[ ] Implement relu() activation
[ ] Implement exp() — what is its derivative?
[ ] Add support for in-place operations (why is this tricky?)
[ ] Implement a numerical gradient checker as a utility function
[ ] Train MLP on a 2D classification problem (XOR, moon dataset)
[ ] Profile: how slow is scalar autograd vs PyTorch tensors?
[ ] Read micrograd source: karpathy/micrograd (~150 lines total)
```

---

## The Bridge to PyTorch

```python
# micrograd Value → PyTorch Tensor
import torch

x = torch.tensor([2.0], requires_grad=True)
y = torch.tensor([3.0], requires_grad=True)

# Same operations, same semantics
z = x * y + x.tanh()
z.backward()

print(x.grad)  # Computed by PyTorch's C++/CUDA autograd engine
               # Same result as our Python Value engine, but 1000x faster
```

Everything you learned in micrograd scales exactly to PyTorch tensors. The only difference is tensors operate on arrays and run on GPU.
