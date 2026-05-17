---
tags: [karpathy, bpc, tokenization, bpe, llm]
---

# Tokenization — minBPE From Scratch

> *"Tokenization is the source of a lot of the weird quirks of LLMs. If you don't understand tokenization, you can't understand why LLMs behave the way they do."*
> — Karpathy

---

## The Big Picture

LLMs don't see characters. They don't see words. They see **tokens** — chunks of text from a fixed vocabulary of ~50,000 items.

```
"Hello world!" → [15496, 995, 0]   # GPT-2 tokenization (tiktoken)
"hello" → [31373]                   # One token
"hello " → [23748]                  # Different token! Space matters.
" Hello" → [18435]                  # Different again!
```

Understanding this explains:
- Why LLMs struggle with spelling ("strawberry" → how many r's?)
- Why arithmetic is hard (numbers split unpredictably)
- Why context windows are counted in tokens, not characters
- Why Python is cheaper to tokenize than English (typically)

---

## Byte Pair Encoding (BPE) — The Algorithm

BPE builds a vocabulary by iteratively merging the most frequent pair of tokens.

### The Algorithm

```python
def get_stats(ids):
    """Count frequency of each consecutive pair."""
    counts = {}
    for pair in zip(ids, ids[1:]):
        counts[pair] = counts.get(pair, 0) + 1
    return counts

def merge(ids, pair, idx):
    """Replace all occurrences of pair with idx."""
    newids = []
    i = 0
    while i < len(ids):
        if i < len(ids) - 1 and ids[i] == pair[0] and ids[i+1] == pair[1]:
            newids.append(idx)
            i += 2
        else:
            newids.append(ids[i])
            i += 1
    return newids

# Example training
text = "aaabdaaabac"
ids = list(text.encode("utf-8"))   # Start with raw bytes: 0-255

vocab_size = 276   # We want 276 tokens (256 bytes + 20 merges)
num_merges = vocab_size - 256

merges = {}   # (pair) → new_token_id

for i in range(num_merges):
    stats = get_stats(ids)
    pair = max(stats, key=stats.get)   # Most frequent pair
    idx = 256 + i                       # New token ID
    print(f"merge {i+1}/{num_merges}: {pair} -> {idx} (occurred {stats[pair]} times)")
    ids = merge(ids, pair, idx)
    merges[pair] = idx

print(f"Tokens before: {len(list(text.encode('utf-8')))}")
print(f"Tokens after:  {len(ids)}")
print(f"Compression ratio: {len(list(text.encode('utf-8')))/len(ids):.2f}x")
```

### Encoding with Learned Merges

```python
def encode(text, merges):
    """Convert text to token IDs using learned merges."""
    ids = list(text.encode("utf-8"))   # Start with raw bytes

    while len(ids) >= 2:
        # Find the pair with the lowest merge rank
        stats = get_stats(ids)
        pair = min(stats, key=lambda p: merges.get(p, float("inf")))
        if pair not in merges:
            break   # No more merges to apply
        idx = merges[pair]
        ids = merge(ids, pair, idx)

    return ids

def decode(ids, vocab):
    """Convert token IDs back to text."""
    tokens = b"".join(vocab[idx] for idx in ids)
    return tokens.decode("utf-8", errors="replace")

# Build vocabulary
vocab = {idx: bytes([idx]) for idx in range(256)}   # Base bytes
for (p0, p1), idx in merges.items():
    vocab[idx] = vocab[p0] + vocab[p1]              # Merge byte sequences
```

---

## tiktoken — GPT's Tokenizer

```python
import tiktoken

# GPT-2 tokenizer
enc = tiktoken.get_encoding("gpt2")
enc2 = tiktoken.encoding_for_model("gpt-4")   # cl100k_base

# Encode
tokens = enc.encode("Hello world!")
print(tokens)         # [15496, 995, 0]
print(len(tokens))    # 3

# Decode
text = enc.decode(tokens)
print(text)           # "Hello world!"

# Vocabulary size
print(enc.n_vocab)    # 50257 for gpt2, 100277 for cl100k

# Special tokens
print(enc.special_tokens_set)
```

---

## Why Tokenization Causes LLM Weirdness

### Spelling failure
```python
enc.encode("strawberry")
# [710, 1900, 22180]   — 3 tokens
# 's', 'traw', 'berry' — the model never sees individual letters!
# Counting letters requires cross-token attention → hard
```

### Arithmetic failure
```python
enc.encode("99 + 1 =")   # These numbers might be split across tokens
enc.encode("1000000")     # = [1000, 000] — two tokens
enc.encode("999999")      # = [999, 999] — two tokens, different split
# Addition requires digit-level reasoning across token boundaries → unreliable
```

### Language inequality
```python
# English: ~1 token per word (compressed)
# Other languages: often 2-5 tokens per word (less compressed)
# Result: same "context window" = fewer words in non-English languages
# This is why LLMs are better at English — it's not just training data

len(enc.encode("Hello, how are you?"))   # 6 tokens
# vs. equivalent in another language might be 12+ tokens
```

### The reversed string problem
```python
enc.encode("hello")    # [31373] — one token
# Model can't reverse "hello" because it never sees h, e, l, l, o separately
# It only sees the token 31373 → can't introspect its characters
```

### The " " (space) problem
```python
enc.encode("dog")    # [9703]
enc.encode(" dog")   # [3290]  — space is PART of the token
# GPT tokenizers merge the leading space with the word
# This means "dog" and " dog" are different tokens — different representations
```

---

## SentencePiece vs BPE vs tiktoken

| Property | SentencePiece | GPT BPE (tiktoken) |
|----------|--------------|-------------------|
| Trains on | Unicode codepoints | Raw bytes |
| Handles unknown chars | ✅ (UNK or byte fallback) | ✅ (always works — byte level) |
| Reversible | Depends | ✅ (lossless) |
| Used by | LLaMA, T5, BERT variants | GPT-2/3/4, Claude |
| Vocab size | 32k–64k typical | 50k–100k typical |

**Byte-level BPE** (used by GPT) is strictly better for coverage:
- Never produces `<UNK>` tokens
- Can tokenize any string (falls back to raw bytes)
- Losslessly reversible

---

## Implementing minBPE (Karpathy's repo)

```python
class BasicTokenizer:
    """Minimal BPE tokenizer — karpathy/minbpe style."""

    def __init__(self):
        self.merges = {}   # (int, int) → int
        self.vocab = {}    # int → bytes

    def train(self, text, vocab_size, verbose=False):
        assert vocab_size >= 256
        num_merges = vocab_size - 256

        ids = list(text.encode("utf-8"))
        self.vocab = {i: bytes([i]) for i in range(256)}

        for i in range(num_merges):
            stats = get_stats(ids)
            pair = max(stats, key=stats.get)
            idx = 256 + i
            ids = merge(ids, pair, idx)
            self.merges[pair] = idx
            self.vocab[idx] = self.vocab[pair[0]] + self.vocab[pair[1]]
            if verbose:
                print(f"merge {i+1}/{num_merges}: {pair} -> {idx}")

    def encode(self, text):
        ids = list(text.encode("utf-8"))
        while len(ids) >= 2:
            stats = get_stats(ids)
            pair = min(stats, key=lambda p: self.merges.get(p, float("inf")))
            if pair not in self.merges:
                break
            ids = merge(ids, pair, self.merges[pair])
        return ids

    def decode(self, ids):
        tokens = b"".join(self.vocab[i] for i in ids)
        return tokens.decode("utf-8", errors="replace")
```

---

## The Ideal Tokenizer (Karpathy's Wish List)

> From Karpathy's "Let's build the GPT tokenizer" video:

The ideal tokenizer would:
1. **Never split numbers** — group digits together for arithmetic
2. **Be language-equal** — same compression ratio across languages
3. **Not conflate spaces with words** — `" dog"` ≠ `"dog"` at char level
4. **Handle code perfectly** — Python indentation shouldn't become expensive
5. **Be lossless and reversible** — always decode to original text

None of the current tokenizers fully satisfy all of these. This is an active research area.

---

## Exercises (BPC — Do These)

```
[ ] Implement BPE from scratch on a small corpus; verify encode/decode roundtrip
[ ] Use tiktoken to tokenize various strings; understand the splits
[ ] Implement the BasicTokenizer class above; train on Wikipedia snippet
[ ] Compare tokenization across languages (English vs Arabic vs Chinese)
[ ] Implement RegexTokenizer (split on regex patterns before BPE)
[ ] Build vocabulary visualizer: what does each token look like?
[ ] Read karpathy/minbpe — clean, well-commented implementation
[ ] Watch: "Let's build the GPT tokenizer" — Karpathy's YouTube video
```
