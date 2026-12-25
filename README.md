# 🔎 Query-Aware Dynamic Retrieval Optimization Engine

A Python OOP project that analyzes incoming queries, selects a retrieval strategy, dynamically configures retrieval parameters, ranks a local document corpus, and evaluates retrieval quality.

## ✨ Features
- 🧭 Query intent and complexity analysis
- ⚙️ Dynamic retrieval strategy selection
- 🔀 Keyword and hybrid retrieval modes
- 🎛️ Adaptive top-K and score thresholds
- 📚 Local document retrieval and ranking
- 📊 Precision@K, Recall@K, and Mean Reciprocal Rank
- 🧾 JSON audit logging
- 🐍 Modular Python OOP implementation
- 🔌 Offline demo; no API key required

## 🏗️ Architecture

| Component | Responsibility |
|---|---|
| `QueryAnalyzer` | Extracts tokens, intent, and complexity |
| `RetrievalPolicy` | Selects strategy and retrieval parameters |
| `TextScorer` | Calculates keyword and token-overlap scores |
| `Retriever` | Scores and ranks documents |
| `RetrievalEvaluator` | Calculates retrieval metrics |
| `QueryAwareRetrievalEngine` | Orchestrates the workflow |

## 📁 Project Structure

```text
query-aware-dynamic-retrieval-optimization-engine/
├── query_aware_dynamic_retrieval_optimization_engine.ipynb
├── README.md
└── requirements.txt
```

## ⚙️ Requirements
- Python 3.10+
- Jupyter Notebook or JupyterLab

## 🚀 Getting Started

```bash
git clone https://github.com/<your-username>/query-aware-dynamic-retrieval-optimization-engine.git
cd query-aware-dynamic-retrieval-optimization-engine
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install and launch:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `query_aware_dynamic_retrieval_optimization_engine.ipynb` and run all cells.

## 🔄 Workflow
1. Analyze and normalize the user query.
2. Identify intent and complexity.
3. Select a retrieval strategy.
4. Configure top-K, threshold, and scoring weights.
5. Retrieve and rank documents.
6. Evaluate results using relevance labels.
7. Export decisions and metrics to JSON.

## 📊 Evaluation Metrics
- **Precision@K:** relevant documents among the top-K results.
- **Recall@K:** labelled relevant documents found in the top-K.
- **MRR:** reciprocal rank of the first relevant result.

## 🔮 Future Enhancements
- Sentence-transformer embeddings and vector database integration
- BM25 keyword retrieval
- LLM-based intent classification and query expansion
- Metadata filtering and access-control enforcement
- Cross-encoder reranking
- Query telemetry and learned retrieval-policy optimization
- FastAPI or Streamlit interface

## ⚠️ Limitations
This prototype uses a small synthetic corpus and token overlap rather than true embedding-based semantic search. Freshness routing is not connected to a timestamp-aware index, and evaluation depends on manually supplied relevance labels. Production use requires stronger evaluation, monitoring, security, and scalable indexes.

## 📜 License
Add a license of your choice before publishing.
