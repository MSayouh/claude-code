---
tags: [karpathy, bpc, llm, pretraining, sft, rlhf, training]
---

# Training Modern LLMs

> *"GPT is not talking to you. It is dreaming internet text. When you chat with it, you have coaxed it into a role-play situation where it pretends to be an assistant."*
> — Karpathy

---

## The Three Stages of LLM Training

```
Stage 1: Pretraining
  Internet text → Base LLM
  (learns world knowledge + language)
  Cost: $millions, months

Stage 2: Supervised Fine-Tuning (SFT)
  Human-written (prompt, response) pairs → Instruction-following LLM
  Cost: thousands of dollars, days

Stage 3: RLHF (Reinforcement Learning from Human Feedback)
  Human preferences → Helpful, Harmless, Honest LLM
  Cost: thousands, days
```

---

## Stage 1: Pretraining

### The Objective

**Next-token prediction.** Given all previous tokens, predict the next one.

```python
# Loss: cross-entropy over all positions simultaneously
logits, loss = model(input_tokens, target_tokens)
# target = input shifted by 1 position
# input:  [t1, t2, t3, t4]
# target: [t2, t3, t4, t5]
# Each position predicts the next token → T predictions per sample
```

This is **self-supervised** — no labels needed. The entire internet is training data.

### Data Preprocessing Pipeline

```
Raw text (CommonCrawl, Wikipedia, GitHub, books, ...)
  ↓ Deduplication (near-duplicate removal with MinHash/SimHash)
  ↓ Quality filtering (perplexity filter, heuristics, classifier)
  ↓ Tokenization (BPE)
  ↓ Pack into fixed-length sequences (block_size = 2048/4096/...)
  ↓ Shard into binary files
  ↓ DataLoader (memory-mapped for TB-scale datasets)
```

### Scaling Laws (Chinchilla)

**Hoffman et al. 2022 ("Chinchilla")** showed:

```
Optimal training: N_tokens ≈ 20 × N_params

Examples:
  7B parameter model  → train on ~140B tokens
  70B parameter model → train on ~1.4T tokens
  GPT-3 (175B) was undertrained by Chinchilla standards
```

**The compute-optimal frontier:**
- More params = better model, but costs more to run
- More data = better model, cheaper to run
- Chinchilla: choose data-heavy side (more tokens, fewer params) for same compute budget

### Optimizer Configuration (AdamW at Scale)

```python
# Stable GPT-scale training recipe:
optimizer = torch.optim.AdamW(
    params,
    lr=3e-4,           # Peak LR (warmed up to, then decayed from)
    betas=(0.9, 0.95), # GPT-3 style (β2=0.95 instead of 0.999)
    eps=1e-8,
    weight_decay=0.1
)

# Cosine learning rate schedule:
# Warmup for 375M tokens (GPT-3 scale)
# Cosine decay to lr_min = 0.1 × lr_peak
# This matters: ~5% perplexity improvement over constant LR

# Gradient clipping (prevents explosion):
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

---

## Stage 2: Supervised Fine-Tuning (SFT)

**Transform the base model into an assistant.**

### Data Format

```python
# Conversation format (ChatML style — used by GPT-4 family):
example = """<|im_start|>system
You are a helpful assistant.<|im_end|>
<|im_start|>user
What is 2 + 2?<|im_end|>
<|im_start|>assistant
4<|im_end|>"""

# Training: predict only the ASSISTANT tokens (mask user/system tokens)
# Loss computed only on assistant completions, not on prompts
```

### Key Insight About SFT

SFT doesn't add new knowledge — it changes the **format** of outputs.

> "If you think about it, the base model has seen all the data — all the question-answer pairs on the internet. What SFT teaches is: when presented with a question in this format, respond in this format. The knowledge was already there."
> — Karpathy

**Implication:** A small high-quality SFT dataset (thousands of examples) can be enough. Quality >> quantity.

### Training Configuration for SFT

```python
# SFT-specific choices:
lr = 1e-5 to 5e-5    # Much lower than pretraining (don't corrupt base weights)
epochs = 1-3          # Overfit = bad; few passes over data
batch_size = smaller  # Conversations vary in length; careful with padding
```

---

## Stage 3: RLHF

**Align the model with human preferences.**

### The Problem SFT Doesn't Solve

SFT teaches format. But humans don't just want format — they want:
- Correct answers (not just confident ones)
- Honest admissions of uncertainty
- Helpful tone
- Safety (avoiding harm)

These are hard to demonstrate in SFT data but easy to evaluate comparatively ("which response is better?").

### The RLHF Pipeline

```
Step 1: Collect comparison data
  - Sample model outputs for prompts
  - Humans rank: which response is better? (A vs B)

Step 2: Train Reward Model (RM)
  - Bradley-Terry model: P(A > B) = σ(r(A) - r(B))
  - Input: (prompt, response)
  - Output: scalar reward score
  - Loss: -log σ(r_chosen - r_rejected)

Step 3: RL Fine-tuning (PPO)
  - Policy = LLM we're training
  - Reward = RM score - KL penalty
  - KL penalty prevents the model from drifting too far from SFT
  - PPO updates the policy to maximize expected reward
```

### Reward Model Training

```python
# Reward model: same architecture as LLM, linear head on top
class RewardModel(nn.Module):
    def __init__(self, base_model):
        super().__init__()
        self.base = base_model
        self.reward_head = nn.Linear(n_embd, 1, bias=False)

    def forward(self, input_ids):
        hidden = self.base(input_ids)          # (B, T, n_embd)
        last_token = hidden[:, -1, :]          # Use last token's representation
        reward = self.reward_head(last_token)  # (B, 1)
        return reward.squeeze(-1)              # (B,)

# Training loss (Bradley-Terry pairwise):
reward_chosen = reward_model(chosen_ids)
reward_rejected = reward_model(rejected_ids)
loss = -F.logsigmoid(reward_chosen - reward_rejected).mean()
```

### PPO Objective

```
L_PPO = E[min(r_t(θ) Â_t, clip(r_t(θ), 1-ε, 1+ε) Â_t)] - β * KL(π_θ || π_ref)

Where:
  r_t(θ) = π_θ(a_t|s_t) / π_old(a_t|s_t)  — probability ratio
  Â_t = advantage estimate
  ε = 0.2  — clipping threshold
  β = KL penalty coefficient
  π_ref = SFT model  — reference (prevents collapse)
```

The KL penalty is critical: it keeps the RLHF model close to the SFT model, preventing reward hacking.

### DPO: The Simpler Alternative

**Direct Preference Optimization** (Rafailov et al. 2023) skips the separate RM:

```python
# DPO: directly optimize LLM on preference pairs
# Proves mathematically equivalent to RLHF under certain conditions
# Much simpler to implement

# DPO Loss:
log_ratio_chosen  = logprob(chosen, model)  - logprob(chosen, ref_model)
log_ratio_rejected = logprob(rejected, model) - logprob(rejected, ref_model)
loss = -F.logsigmoid(β * (log_ratio_chosen - log_ratio_rejected)).mean()
# β ≈ 0.1 — temperature
```

DPO is now widely preferred over PPO for its simplicity and stability.

---

## The Token Budget Problem

```
Training cost  ∝ N_params × N_tokens
Inference cost ∝ N_params × N_tokens_generated × N_requests

Key tension:
  Larger model → better quality → higher inference cost
  More training → better quality → fixed inference cost

Mixture of Experts (MoE) addresses this:
  Large model in total params
  But only fraction (e.g. 1/8) of params active per token
  → high capacity, lower inference cost per token
```

---

## LLM.c — Training in Pure C/CUDA

Karpathy's `llm.c` project:

```c
// Forward pass of self-attention, in C:
void attention_forward(float* out, float* inp, float* qkv,
                       int B, int T, int C, int NH) {
    // Each token computes Q, K, V
    // Q @ K^T → scale → softmax → @ V
    // No PyTorch, no Python, just math and memory
}
```

**Why build this?**
1. Understand what PyTorch does under the hood
2. Eliminate Python overhead for training
3. Learn CUDA — the substrate of all modern AI
4. "Reading the kernel" — where real expertise lives

The BPC philosophy at its most extreme: **Build until there's nothing left to not understand.**

---

## Karpathy's LLM Mental Model

```
A language model is:
  - A compressed representation of the internet
  - Outputs a distribution over next tokens
  - "Dreams" text that statistically resembles its training data

An assistant is:
  - A language model conditioned to continue assistant-style text
  - SFT teaches it: "in this format, be helpful"
  - RLHF teaches it: "this is better than that"

The base model has all the knowledge.
SFT teaches the format.
RLHF teaches the values.
```

---

## Exercises (BPC — Do These)

```
[ ] Implement a toy reward model and DPO training loop
[ ] Write the data preprocessing pipeline: download, filter, tokenize, shard
[ ] Load GPT-2 weights + fine-tune on custom Q&A dataset
[ ] Implement the Chinchilla compute-optimal calculation for a given FLOP budget
[ ] Read the Chinchilla paper ("Training Compute-Optimal LLMs")
[ ] Read the RLHF paper ("Learning to summarize from human feedback")
[ ] Read DPO paper ("Direct Preference Optimization")
[ ] Clone karpathy/llm.c and compile it; train a small model
```
