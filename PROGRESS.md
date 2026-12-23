# Zero-to-LLM Progress Tracker (Track B: News & Finance Intelligence)

## Current Status
- **Active Stage:** Stage 1 — Foundations of Learning & Optimization
- **Active Lab:** Lab 1.1 — Linear Regression & Gradient Descent from Scratch
- **Started:** 2026-12-24
- **Last Completed Gate:** None yet

---

## Curriculum Checklist

### Stage 1: Foundations of Learning & Optimization (Weeks 1–3)
- [ ] **Lab 1.1:** Linear regression + gradient descent + learning-rate divergence
- [ ] **Lab 1.2:** Numerically stable Softmax (`log-sum-exp`) + cross-entropy + finite-diff check
- [ ] **Lab 1.3:** Deliberate validation-leakage experiment on feature scaling
- [ ] **Project 1:** News topic / financial-log classifier CLI + top-10 error inspection
- [ ] **Gate 1 Passed:** Blank-file derivation & code for Softmax + cross-entropy forward/backward

### Stage 2: Deep Learning Mechanics & Representations (Weeks 4–6)
- [ ] **Lab 2.1:** Scratch ~100-line autograd engine + 2-layer MLP
- [ ] **Lab 2.2:** 10-layer PyTorch MLP gradient collapse & residual/LayerNorm recovery
- [ ] **Lab 2.3:** Character-level MLP language model
- [ ] **Project 2:** Financial-article similarity & sentiment tracker (`Recall@5` on 30 queries)
- [ ] **Gate 2 Passed:** Diagnose & fix a broken PyTorch loop from shapes, grad norms, and loss

### Stage 3: Transformer & LLM Internals from Scratch (Weeks 7–10)
- [ ] **Lab 3.1:** Minimal BPE tokenizer on financial prose, tickers, and numbers
- [ ] **Lab 3.2:** Multi-head causal self-attention + zero future-leakage unit test
- [ ] **Lab 3.3:** KV cache + tokens/sec benchmark (on vs. off)
- [ ] **Project 3:** 10M–30M financial-text Mini-GPT + live top-5 probability & perplexity CLI
- [ ] **Gate 3 Passed:** Hand-calculate param count, tensor shapes, and KV-cache MB from config

### Stage 4: Real-World LLM Application Engineering & Evals (Weeks 11–13)
- [ ] **Lab 4.1:** Raw tool-calling loop with strict JSON Schema validation
- [ ] **Lab 4.2:** Hybrid RAG (BM25 + dense vectors + reranker) precision benchmark
- [ ] **Lab 4.3:** 30-case golden financial eval suite with automated graders
- [ ] **Project 4:** Daily News & Finance briefing + structured extraction agent
- [ ] **Gate 4 Passed:** Isolate root cause in a failing trace & lift evals without regressions

### Stage 5: Post-Training, Fine-Tuning & Inference Systems (Weeks 14–16)
- [ ] **Lab 5.1:** Custom ~25-line PyTorch LoRA layer + trainable param comparison
- [ ] **Lab 5.2:** 4-bit local quantization benchmark (RAM, tokens/sec, quality)
- [ ] **Lab 5.3:** Small SFT or DPO run tracking validation loss & output drift
- [ ] **Project 5:** QLoRA 1.5B–3B financial JSON extractor vs. frontier API benchmark
- [ ] **Gate 5 Passed:** Quantified build recommendation (ML vs. RAG vs. LoRA) on unseen task

---

## Lab Log (3-Line Summaries)

<!-- Copy this block after each completed lab -->
### Lab 1.1 — Linear Regression & Gradient Descent (YYYY-MM-DD)
- **What worked:**
- **What broke:**
- **Key takeaway:**

---

## Bug & Surprise Log

| Date | Lab | What Broke | Root Cause & Fix |
| :--- | :--- | :--- | :--- |
| | | | |