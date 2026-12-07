### Manikanta Jonnalagadda

AI Systems, Applied ML & Quantitative Infrastructure Engineer (B.Tech AI & Data Science, 2027)  
Focused on low-latency ML serving, hybrid retrieval evaluation, financial risk scoring, and point-in-time market microstructure engines.

**Links:** [Portfolio](https://businessmansince2005.github.io/manikanta-jonnalagadda-portfolio/) · [LinkedIn](https://www.linkedin.com/in/manikanta-jonnalagadda-4a7a302b9) · [Email](mailto:jmkchowdaryjonnalagadda@gmail.com)

---

### Flagship Systems & Benchmarks

| System | Domain | Stack | Measured Results | Links |
| :--- | :--- | :--- | :--- | :--- |
| **SentinelScore** | Real-Time Transaction Fraud & Risk Scoring | LightGBM, Redis Lua Sorted Sets, FastAPI, PostgreSQL, TreeSHAP | **0.7564** out-of-time PR-AUC (`0.8762` ROC-AUC), **41.3%** expected loss reduction (`$15,625` saved/10k tx), **4.24 ms** P50 HTTP latency | [Code](https://github.com/businessmansince2005/sentinelscore) · [Live Console](https://businessmansince2005.github.io/sentinelscore/) |
| **CiteVault** | Single-DB Hybrid RAG & CI Eval Engine | PostgreSQL (`pgvector` HNSW + `tsvector` GIN), Reciprocal Rank Fusion, FastAPI | **0.9667** Recall@5 across 120 gold queries, **90.0%** unanswerable refusal accuracy, **38.8 ms** P50 / **79.2 ms** P95 latency | [Code](https://github.com/businessmansince2005/citevault) · [Live Console](https://businessmansince2005.github.io/citevault/) |
| **AegisGate** | Multi-Tenant AI & Tool-Call Gateway | FastAPI, Redis Lua Token Buckets, Verhoeff/Luhn PII Redaction, Semantic Cache | **224.4 req/s** end-to-end throughput, **78/300** semantic cache hits, atomic RPM/TPM/USD budget & JSON-Schema enforcement | [Code](https://github.com/businessmansince2005/aegisgate) · [Live Console](https://businessmansince2005.github.io/aegisgate/) |
| **OrderFlow-Atlas** | L2 Microstructure & Causal Regime Execution | Limit Order Book (OBI, Stoikov Micro-Price, OFI, VPIN), 4-Stage Causal Risk Gate | **50,386 ticks/sec** (`16.16 µs` P50 / `35.20 µs` P99), **63.6%** friction-adjusted drawdown reduction under 50 ms latency | [Code](https://github.com/businessmansince2005/orderflow-atlas) · [Live Terminal](https://businessmansince2005.github.io/orderflow-atlas/) |

---

### Additional Systems & Research Engineering

| Project | Focus | Stack | Key Engineering & Telemetry | Links |
| :--- | :--- | :--- | :--- | :--- |
| **JMK-ATLAS** | Causal Regime-Aware Decision Engine | Python, NumPy, Pandas, Oracle Cloud Infrastructure (OCI), Linux | Combines causal rolling regime detection with 4 risk filters (toxicity, survival, drift, consensus) under strict point-in-time evaluation on OCI | [Code](https://github.com/businessmansince2005/JMK-ATLAS-) |
| **llm-inference-bench** | ARM64 LLM Serving & Tail-Latency Profiler | Python, Ollama, Linux (`aarch64`), GitHub Pages | Profiles prefill (`TTFT`: `955–4,785 ms`) and decode (`TPOT`) scaling from `7.79 tok/s` (Batch 1) to `60.75 tok/s` (Batch 8) within `2,485–2,555 MB` RSS on OCI Ampere | [Code](https://github.com/businessmansince2005/llm-inference-bench) · [Dashboard](https://businessmansince2005.github.io/llm-inference-bench/) |
| **OrderFlow Live** | Real-Time L2 Order Book & VPIN Terminal | JavaScript, WebSockets, Market Microstructure, GitHub Pages | Browser-native L1/L5/L20 OBI, Stoikov micro-price edge, VPIN toxicity regimes, and 3-tier Binance/Kraken/replay connector | [Code](https://github.com/businessmansince2005/orderflow-live) · [Live App](https://businessmansince2005.github.io/orderflow-live/) |
| **CEWSIS PRO 2.0** | Time-Frequency RF Signal Intelligence | PyTorch, TensorFlow, STFT/FFT, FastAPI, Docker, Vercel | STFT/FFT time-frequency feature extraction with PyTorch CNN/LSTM/Autoencoder inference decoupled behind FastAPI | [Code](https://github.com/businessmansince2005/CEWSIS-PRO-2.0) · [Live App](https://cewsispro20.vercel.app) |

---

### Core Technical Stack

- **Languages & Backend:** Python 3.11+ (`asyncio`, FastAPI, Pydantic v2), SQL, C, Java, JavaScript
- **ML & Quantitative Modeling:** LightGBM, PyTorch, scikit-learn, NumPy, Pandas, TreeSHAP, Point-in-Time Feature Engineering, Cost-Matrix Calibration, PSI Drift Monitoring
- **Data, Caching & Infrastructure:** PostgreSQL (`pgvector`, `tsvector`), Redis (Lua atomic scripting, sorted sets), Docker, Linux (`aarch64`/`x86_64`), GitHub Actions
