# RepoWise-Benchmark

**A Repository-Level Code Question Answering Benchmark**

This repository contains the benchmark dataset, evaluation scripts, and results for the paper:

> **RepoWise: A Hybrid RAG-Based Conversational System for Software Repository Analysis**
> Mehmet Oğuz Kocadere, Yusuf Emir Cömert, Sudenaz Yazıcı, Şamil Giray Karaçay, İbrahim Baran Yıldız, Tuğba Gürgen Erdoğan
> Hacettepe University, 2026

---

## 📊 Benchmark Overview

| Property | Value |
|----------|-------|
| Total questions | 60 |
| Repositories | `psf/requests`, `pallets/flask` |
| Categories | 5 (Metadata, Semantic, Structural, Historical, Hybrid) |
| Format | JSON + CSV |

### Category Distribution

| Category | N | Description | Novel |
|----------|---|-------------|-------|
| METADATA | 10 | File counts, contributor rankings, commit statistics | ✓ |
| SEMANTIC | 17 | Implementation behavior, class/function explanations | |
| STRUCTURAL | 13 | Dependencies, inheritance, file definitions | |
| HISTORICAL | 12 | Commit evolution, contributor attribution | ✓ |
| HYBRID | 8 | Require both graph and vector retrieval | ✓ |

---

## 📁 Repository Structure

```
RepoWise-Benchmark/
├── dataset/
│   ├── questions.json      # Full benchmark (60 questions with hints & criteria)
│   └── questions.csv       # Same dataset in CSV format
├── evaluation/
│   ├── repowise_evaluator.py   # Full LLM-as-Judge evaluation script
│   └── ablation_targeted.py    # Component ablation (Vector-only vs Graph-only)
└── results/
    └── evaluation_results.json # RepoWise v3.0 results (47/60 = 78.3%)
```

---

## 🚀 Quick Start

### 1. Load the dataset

```python
import json

with open('dataset/questions.json') as f:
    data = json.load(f)

questions = data['questions']
print(f"Loaded {len(questions)} questions")

# Each question has:
# - id: e.g. "META-001"
# - repo: "psf/requests" or "pallets/flask"
# - category: METADATA / SEMANTIC / STRUCTURAL / HISTORICAL / HYBRID
# - question: natural language question
# - expected_routing: GRAPH / VECTOR / HYBRID
# - difficulty: EASY / MEDIUM / HARD
# - ground_truth_hint: minimum correct answer content
# - evaluation_criteria: specific elements required for Correct label
```

### 2. Run evaluation against RepoWise

```bash
# Clone and set up RepoWise backend first
# https://github.com/mehmetoguzdev/RepoWise

cd RepoWise-Benchmark/evaluation
pip install openai requests python-dotenv

# Set your API keys in .env
echo "OPENAI_API_KEY=your_key" > .env
echo "REPOWISE_URL=http://localhost:8000" >> .env

python repowise_evaluator.py
```

### 3. Run component ablation

```bash
python ablation_targeted.py
```

---

## 📈 Results (RepoWise v3.0)

| Category | N | Correct | Partial | Incorrect | Accuracy |
|----------|---|---------|---------|-----------|----------|
| METADATA | 10 | 10 | 0 | 0 | **100.0%** |
| SEMANTIC | 17 | 16 | 1 | 0 | **94.1%** |
| STRUCTURAL | 13 | 8 | 4 | 1 | 61.5% |
| HISTORICAL | 12 | 8 | 3 | 1 | 66.7% |
| HYBRID | 8 | 5 | 3 | 0 | 62.5% |
| **Total** | **60** | **47** | **12** | **1** | **78.3%** |

### Component Ablation

| Configuration | Accuracy |
|---------------|----------|
| Vector-only (ChromaDB) | ~33% |
| Graph-only (Neo4j) | ~42% |
| **Hybrid (RepoWise)** | **78.3%** |

---

## 🔍 Evaluation Methodology

We use an **LLM-as-Judge** approach with `gpt-4o` as evaluator:
- **3-way labels**: Correct / Partial / Incorrect
- **5-round majority voting** to reduce stochastic variance
- Each round uses a distinct framing prefix to bypass prompt caching
- Judge instructions prevent over-penalization of extra correct information

---

## 📋 Question Format

```json
{
  "id": "META-001",
  "repo": "psf/requests",
  "category": "METADATA",
  "question": "How many files are in the requests repository?",
  "expected_routing": "GRAPH",
  "difficulty": "EASY",
  "ground_truth_hint": "Should return a specific file count from the repository",
  "evaluation_criteria": "Answer must include a specific number; vague answers are INCORRECT"
}
```

---

## 📚 Citation

If you use this benchmark in your research, please cite:

```bibtex
@inproceedings{kocadere2026repowise,
  author    = {Kocadere, Mehmet Oguz and Comert, Yusuf Emir and Yazici, Sudenaz
               and Karacay, Samil Giray and Yildiz, Ibrahim Baran and Erdogan, Tugba Gurgen},
  title     = {RepoWise: A Hybrid RAG-Based Conversational System for Software Repository Analysis},
  booktitle = {ICHORA Congress},
  year      = {2026},
  address   = {Ankara, Turkey}
}
```

---

## 📧 Contact

Mehmet Oğuz Kocadere — canmehmetoguz@gmail.com
Department of Computer Engineering, Hacettepe University
