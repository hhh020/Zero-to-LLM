# Zero-to-LLM: News & Finance Intelligence

A ground-up engineering and mathematics journey from foundational machine learning to building, evaluating, and fine-tuning Large Language Models—applied to real-world news and financial intelligence tasks.

Every concept is built from scratch before touching high-level abstractions, pairing rigorous math derivations with working code and measurable evaluations.

## Methodology

* **3-Day Micro-Loop:** Every mechanism follows *Intuition → Targeted Math → Scratch Code → Break & Measure*.
* **Scratch-First Engineering:** Core algorithms (gradient descent, softmax, autograd, BPE, causal self-attention, KV caching, LoRA) are implemented cleanly from first principles before benchmarking against standard libraries.
* **Independence Gates:** Each stage ends with a real-world milestone project and a blank-file verification test before moving forward.

## Curriculum & Milestone Projects

Full syllabus details live in [`docs/roadmap.md`](docs/roadmap.md) and live lab logs in [`PROGRESS.md`](PROGRESS.md).

| Stage | Core Focus | Real-Life Project | Status |
| :--- | :--- | :--- | :--- |
| **1. ML Foundations** | Loss landscapes, MLE/cross-entropy, splits, metrics | News topic & financial-log classifier CLI | In Progress |
| **2. Deep Learning** | Scratch autograd, matrix calculus, LayerNorm, embeddings | Local financial-article semantic search & sentiment tracker | Planned |
| **3. Transformer Internals** | BPE, causal self-attention, RoPE, KV caching, decoding | 10M–30M financial-text Mini-GPT + live perplexity inspector | Planned |
| **4. LLM Applications** | Hybrid RAG (BM25 + vectors), raw tool loops, evals | Automated daily news briefing & extraction agent | Planned |
| **5. Post-Training & Systems** | LoRA/QLoRA, DPO intuition, INT4 quantization, serving | Fine-tuned 1.5B–3B financial JSON extractor vs. API benchmark | Planned |

## Repository Structure

```text
zero-to-llm-finance/
├── AGENTS.md           # Mentor contract & repository conventions
├── PROGRESS.md         # Live stage tracker, lab summaries, and bug log
├── environment.yml     # Mamba environment specification
├── pyproject.toml      # pytest and ruff configuration
├── docs/roadmap.md     # Full 5-stage curriculum
├── data/
│   ├── eval/           # Tracked golden evaluation sets
│   └── raw/            # Gitignored raw datasets & downloads
├── shared/             # Reusable utilities promoted across stages
└── stages/             # One directory per stage (lessons/, math_notes/, labs/, project/, evals/)
```

## Quick Setup

Requires [Mamba](https://mamba.readthedocs.io/) (Python 3.12):

```bash
# 1. Create and activate the environment
mamba env create -f environment.yml
mamba activate zero-to-llm-finance

# 2. Run tests and linter
pytest
ruff check .
```

When advancing to later stages, uncomment the corresponding dependencies in `environment.yml` and update with:

```bash
mamba env update -f environment.yml --prune
```