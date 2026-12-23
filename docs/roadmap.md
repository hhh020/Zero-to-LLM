# Track B Curriculum: News & Finance Intelligence (Zero to LLM)

Every stage pairs 2–4 day micro-loop mini-labs (Intuition -> Math -> Scratch Code -> Break & Measure) with one real-life milestone project and an Independence Gate.

## Stage 1: Foundations of Learning & Optimization (Weeks 1–3 · Python + NumPy)
- **Concepts:** Loss landscapes, MLE <-> Cross-Entropy, partial derivatives & chain rule, L2 regularization, leakage-free splits, precision/recall/F1.
- **Labs:**
  - `1.1` Linear regression + gradient descent from scratch; intentionally diverge learning rate.
  - `1.2` Numerically stable Softmax (`log-sum-exp`) + cross-entropy + finite-difference gradient check.
  - `1.3` Deliberate validation-leakage experiment on feature scaling.
- **Project:** News topic / personal financial-log classifier CLI (TF-IDF + scratch softmax vs. `scikit-learn`) + top-10 error inspection.
- **Independence Gate:** Derive and code forward + backward pass of softmax + cross-entropy from a blank file.

## Stage 2: Deep Learning Mechanics & Representations (Weeks 4–6 · Scratch Autograd -> PyTorch)
- **Concepts:** Matrix calculus & Jacobian shapes, reverse-mode autograd, ReLU/GELU, vanishing gradients, residual connections, LayerNorm, AdamW, semantic embeddings.
- **Labs:**
  - `2.1` ~100-line autograd engine + 2-layer MLP on non-linear data.
  - `2.2` 10-layer PyTorch MLP showing gradient collapse without residuals/LayerNorm, then recovery.
  - `2.3` Character-level MLP language model connecting embeddings and next-token loss.
- **Project:** Local financial-article similarity & sentiment tracker with cosine-similarity search evaluated on `Recall@5` over 30 real queries.
- **Independence Gate:** Diagnose and fix a deliberately broken PyTorch training loop using tensor shapes, gradient norms, and loss curves.

## Stage 3: Transformer & LLM Internals from Scratch (Weeks 7–10 · PyTorch + Cloud GPU)
- **Concepts:** BPE tokenization, scaled dot-product attention, causal masking, multi-head projections, RoPE, Pre-Norm/RMSNorm, SwiGLU, KV caching, perplexity, temperature/top-k/top-p decoding.
- **Labs:**
  - `3.1` Minimal BPE tokenizer from scratch inspecting prose, tickers, and numbers.
  - `3.2` Multi-head causal self-attention + unit test proving zero future-token leakage.
  - `3.3` KV cache implementation + tokens/sec benchmark (on vs. off).
- **Project:** 10M–30M decoder-only Mini-GPT trained on curated financial/economic text with a live CLI top-5 token probability & perplexity inspector.
- **Independence Gate:** Hand-calculate parameter count, block tensor shapes, and KV-cache memory in MB from a model config and verify in code.

## Stage 4: Real-World LLM Application Engineering & Evals (Weeks 11–13 · APIs + Evals)
- **Concepts:** Hybrid retrieval (BM25 + dense vectors), chunking/context budgeting, calibrated evals & LLM-as-a-judge biases, tool-calling state machines, TTFT/TPOT latency.
- **Labs:**
  - `4.1` Raw tool-calling loop with strict JSON Schema validation (no heavy agent wrapper).
  - `4.2` Hybrid RAG pipeline (BM25 + vector + reranker) with before/after precision benchmarks.
  - `4.3` 30-case golden financial eval suite with automated graders.
- **Project:** Daily automated News & Finance briefing + structured data extraction agent with citations, cost/latency logs, and regression evals.
- **Independence Gate:** Isolate root cause in a failing agent trace and raise eval scores without regressions.

## Stage 5: Post-Training, Fine-Tuning & Inference Systems (Weeks 14–16 · LoRA/DPO + Serving)
- **Concepts:** Low-rank adaptation (LoRA), SFT prompt loss masking, DPO & KL divergence intuition, INT4/INT8 quantization trade-offs, prefill (compute-bound) vs. decode (memory-bandwidth-bound).
- **Labs:**
  - `5.1` Custom ~25-line PyTorch LoRA layer comparing trainable parameter counts.
  - `5.2` Quantize a 1.5B–7B open model to 4-bit locally; benchmark RAM, tokens/sec, and quality.
  - `5.3` Small SFT or DPO fine-tuning run tracking validation loss and drift.
- **Project:** Fine-tune a 1.5B–3B model with QLoRA for strict financial news JSON extraction and benchmark speed, cost, and accuracy against a frontier API prompt.
- **Independence Gate:** Make a quantified engineering recommendation (classical ML vs. RAG/prompting vs. LoRA) for a new unseen problem.