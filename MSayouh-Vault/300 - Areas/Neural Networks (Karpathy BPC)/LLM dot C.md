---
tags: [karpathy, bpc, llm-c, cuda, systems, performance]
---

# LLM.c — Training in Pure C/CUDA

> *"We can train GPT-2 in pure C/CUDA, with no Python, no PyTorch. ~1000 lines of C. This is possible because the actual computation is not that complex — it's matrix multiplications all the way down."*
> — Karpathy

---

## Why LLM.c Exists

The BPC philosophy at maximum depth. PyTorch abstracts away:
- Memory management
- CUDA kernel selection
- Numerical precision choices
- Every allocation and copy

LLM.c removes all abstractions. You see exactly what's happening.

**Not for production.** For understanding.

---

## The Architecture Stack

```
Python / PyTorch  ← Most developers live here
       ↓
CUDA (C++) kernels ← PyTorch calls these
       ↓
PTX (GPU assembly) ← Compiled from CUDA
       ↓
GPU hardware        ← Turing/Ampere/Hopper dies

LLM.c works at the CUDA level.
```

---

## Memory Layout (Critical for CUDA Performance)

### Row-major vs Column-major

```c
// C/CUDA: row-major (row elements are contiguous in memory)
// Matrix A[rows][cols]:
//   A[0][0], A[0][1], A[0][2], ..., A[0][cols-1],
//   A[1][0], A[1][1], ...

// Implication for matmul:
// A @ B where A is (M,K) and B is (K,N):
// - A rows are contiguous (good for reading A)
// - B columns are NOT contiguous (cache miss for each element)
// → Transposing B before multiply = major speedup (cache coherence)
```

### Memory access pattern matters

```c
// BAD: strided access (cache misses every time)
for (int i = 0; i < N; i++) {
    output[i] = input[i * stride];   // Jump by stride each time
}

// GOOD: contiguous access (cache-friendly)
for (int i = 0; i < N; i++) {
    output[i] = input[i];   // Sequential — maximizes cache utilization
}

// GPU: 32 threads in a warp access consecutive memory = one transaction
// Strided access = 32 separate transactions = 32x slower
```

---

## The Forward Pass in C (Attention)

```c
void attention_forward(float* out, float* preatt, float* att,
                       const float* inp,
                       int B, int T, int C, int NH) {
    // inp: (B, T, 3C) — Q, K, V concatenated
    // out: (B, T, C)
    int C3 = C * 3;
    int hs = C / NH;                    // Head size
    float scale = 1.0f / sqrtf(hs);

    for (int b = 0; b < B; b++) {
        for (int t = 0; t < T; t++) {
            for (int h = 0; h < NH; h++) {
                // Pointers into Q, K, V for this (b, t, h)
                const float* query_t = inp + b * T * C3 + t * C3 + h * hs;
                float* preatt_bth = preatt + b * NH * T * T + h * T * T + t * T;
                float* att_bth    = att    + b * NH * T * T + h * T * T + t * T;

                // (1) Q @ K^T for all positions t' ≤ t (causal)
                float maxval = -10000.0f;
                for (int t2 = 0; t2 <= t; t2++) {
                    const float* key_t2 = inp + b * T * C3 + t2 * C3 + h * hs + C;
                    float val = 0.0f;
                    for (int i = 0; i < hs; i++) {
                        val += query_t[i] * key_t2[i];
                    }
                    val *= scale;
                    if (val > maxval) maxval = val;
                    preatt_bth[t2] = val;
                }

                // (2) Softmax with numerical stability (subtract max)
                float expsum = 0.0f;
                for (int t2 = 0; t2 <= t; t2++) {
                    float expv = expf(preatt_bth[t2] - maxval);
                    expsum += expv;
                    att_bth[t2] = expv;
                }
                float expsum_inv = (expsum == 0.0f) ? 0.0f : 1.0f / expsum;
                for (int t2 = 0; t2 < T; t2++) {
                    att_bth[t2] = (t2 <= t) ? att_bth[t2] * expsum_inv : 0.0f;
                }

                // (3) att @ V
                float* out_bth = out + b * T * C + t * C + h * hs;
                for (int i = 0; i < hs; i++) out_bth[i] = 0.0f;
                for (int t2 = 0; t2 <= t; t2++) {
                    const float* value_t2 = inp + b * T * C3 + t2 * C3 + h * hs + 2*C;
                    float att_val = att_bth[t2];
                    for (int i = 0; i < hs; i++) {
                        out_bth[i] += att_val * value_t2[i];
                    }
                }
            }
        }
    }
}
```

**This is what PyTorch calls under the hood** (in an optimized CUDA version). Reading this makes PyTorch feel less magical.

---

## The Backward Pass in C

```c
void attention_backward(float* dinp, float* dpreatt, float* datt,
                        const float* dout, const float* inp,
                        const float* att,
                        int B, int T, int C, int NH) {
    int C3 = C * 3;
    int hs = C / NH;
    float scale = 1.0f / sqrtf(hs);

    for (int b = 0; b < B; b++) {
        for (int t = 0; t < T; t++) {
            for (int h = 0; h < NH; h++) {
                const float* att_bth  = att  + b * NH*T*T + h*T*T + t*T;
                float* datt_bth       = datt + b * NH*T*T + h*T*T + t*T;
                float* dpreatt_bth    = dpreatt + b * NH*T*T + h*T*T + t*T;
                const float* dout_bth = dout + b*T*C + t*C + h*hs;

                // Backward through: out = att @ V
                for (int t2 = 0; t2 <= t; t2++) {
                    const float* value_t2 = inp + b*T*C3 + t2*C3 + h*hs + 2*C;
                    float* dvalue_t2      = dinp + b*T*C3 + t2*C3 + h*hs + 2*C;
                    for (int i = 0; i < hs; i++) {
                        datt_bth[t2] += dout_bth[i] * value_t2[i];   // d_att
                        dvalue_t2[i] += att_bth[t2] * dout_bth[i];   // d_value
                    }
                }

                // Backward through: softmax
                for (int t2 = 0; t2 <= t; t2++) {
                    for (int t3 = 0; t3 <= t; t3++) {
                        float local_deriv = att_bth[t2] * ((t2 == t3) - att_bth[t3]);
                        dpreatt_bth[t3] += local_deriv * datt_bth[t2];
                    }
                }

                // Backward through: Q @ K^T * scale
                const float* query_t = inp + b*T*C3 + t*C3 + h*hs;
                float* dquery_t      = dinp + b*T*C3 + t*C3 + h*hs;
                for (int t2 = 0; t2 <= t; t2++) {
                    const float* key_t2 = inp + b*T*C3 + t2*C3 + h*hs + C;
                    float* dkey_t2      = dinp + b*T*C3 + t2*C3 + h*hs + C;
                    for (int i = 0; i < hs; i++) {
                        dquery_t[i] += scale * dpreatt_bth[t2] * key_t2[i];
                        dkey_t2[i]  += scale * dpreatt_bth[t2] * query_t[i];
                    }
                }
            }
        }
    }
}
```

---

## CUDA Kernels: Why They're Fast

```c
// CPU version: sequential loop
void matmul_cpu(float* out, const float* A, const float* B, int M, int K, int N) {
    for (int m = 0; m < M; m++)
        for (int n = 0; n < N; n++) {
            float sum = 0.0f;
            for (int k = 0; k < K; k++)
                sum += A[m*K + k] * B[k*N + n];
            out[m*N + n] = sum;
        }
}   // O(M*K*N) — sequential

// GPU version: each thread computes one output element — in parallel
__global__ void matmul_kernel(float* out, const float* A, const float* B,
                               int M, int K, int N) {
    int m = blockIdx.y * blockDim.y + threadIdx.y;
    int n = blockIdx.x * blockDim.x + threadIdx.x;
    if (m < M && n < N) {
        float sum = 0.0f;
        for (int k = 0; k < K; k++)
            sum += A[m*K + k] * B[k*N + n];
        out[m*N + n] = sum;
    }
}

// Launch: M*N threads simultaneously
dim3 threads(32, 32);
dim3 blocks((N+31)/32, (M+31)/32);
matmul_kernel<<<blocks, threads>>>(out, A, B, M, K, N);
```

Modern GPUs (H100): ~3,000 TFLOPS (FP16). 3 × 10¹⁵ multiply-add operations per second. This is why training is fast.

---

## Numerical Precision

```c
// FP32: 7 significant digits, ±3.4 × 10³⁸
// FP16: 3-4 significant digits, ±65,504 (overflows easily!)
// BF16: 2-3 significant digits, ±3.4 × 10³⁸ (same range as FP32)

// Modern training: BF16 for most operations (range of FP32, speed of FP16)
// Critical operations (softmax, loss): FP32

// Mixed precision training:
// Forward pass:  BF16
// Backward pass: BF16
// Parameter update: FP32 (accumulate gradient in full precision)
// Optimizer state: FP32
```

---

## What LLM.c Teaches That PyTorch Doesn't

| Concept | PyTorch | LLM.c |
|---------|---------|--------|
| Memory layout | Hidden | Explicit pointer arithmetic |
| FLOP counting | Not visible | You count them manually |
| Cache behavior | Abstracted | Visible in loop ordering |
| Backward implementation | Automatic | You write every gradient |
| Numerical precision | Automatic cast | You choose every cast |
| Kernel fusion | PyTorch decides | You decide |

---

## The Path from Here

```
LLM.c → understand CUDA basics → write simple kernels
       → read FlashAttention paper (how they tile for memory efficiency)
       → read cuBLAS documentation (what actually runs your matmuls)
       → contribute to LLM.c (good first issues in the repo)
```

---

## Exercises (BPC — Do These)

```
[ ] Clone karpathy/llm.c; compile and run it
[ ] Read train_gpt2.c top to bottom — understand every function
[ ] Implement a simple CUDA kernel (vector addition, element-wise multiply)
[ ] Count FLOPs in the attention forward pass manually
[ ] Profile: where does time go in training? (CUDA profiler)
[ ] Read: "CUDA C++ Best Practices Guide" (NVIDIA docs)
[ ] Read: FlashAttention paper — the tiling insight
[ ] Implement attention_forward and attention_backward from this note
```
